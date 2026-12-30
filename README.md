# AWS Secure VPC Lab — Public/Private Subnets, NAT, Security Groups, NACLs & Flow Logs

A hands-on lab where I designed and built a secure VPC network architecture in my own AWS account: public and private subnets across two Availability Zones, an Internet Gateway for public traffic, a NAT Gateway so private resources can reach the internet outbound without accepting unsolicited inbound connections, security groups and network ACLs for layered access control, EC2 instances administered through AWS Systems Manager Session Manager instead of SSH, and VPC Flow Logs for traffic monitoring.

> **Honest framing:** this is a self-directed learning lab in a personal AWS account, not production network administration. The value is in the design choices, the tested allowed/blocked behaviour, and the problems found and fixed along the way.

**Completed:** 30 December 2026 · **Region:** us-east-1 · **Tools:** AWS VPC, EC2, IAM, Systems Manager, CloudWatch Logs

**Summary**
- Built a `10.0.0.0/16` VPC with public/private subnets across two AZs in us-east-1.
- Public subnets route via an Internet Gateway; private subnets reach the internet outbound only via a NAT Gateway.
- Both EC2 instances were administered with SSM Session Manager — no SSH, no key pair, no inbound management ports.
- Tested allowed vs blocked connectivity: NAT egress, security-group ping rules, and a NACL deny that froze the SSM session.
- Enabled VPC Flow Logs, then cleaned up the hourly-billed NAT Gateway and Elastic IP in the same session.


---

## What this project proves

- Designing a VPC CIDR plan with public/private subnet segmentation across two AZs
- Separating public and private routing with dedicated route tables (and catching/fixing a main-route-table mistake)
- Giving private instances outbound-only internet access through a NAT Gateway + Elastic IP
- Layered network security: stateful, instance-level **security groups** vs stateless, subnet-level **network ACLs** with allow/deny rule ordering
- Administering instances with **SSM Session Manager** — no SSH, no key pair, no inbound management ports
- Diagnosing real connectivity failures (missing public IP, missing security-group rule, NACL deny breaking return traffic)
- Monitoring traffic metadata with **VPC Flow Logs** in CloudWatch
- Cost discipline: deleting the hourly-billed NAT Gateway and releasing its Elastic IP in the same session

## Architecture

VPC: **Secure-VPC-Lab3** · `10.0.0.0/16` · us-east-1

| Subnet | CIDR | AZ | Type | Route table | Default route |
|---|---|---|---|---|---|
| Public-Subnet-A | `10.0.1.0/24` | us-east-1a | Public | Public-RT-Lab3 | `0.0.0.0/0` → Internet Gateway |
| Public-Subnet-B | `10.0.2.0/24` | us-east-1b | Public | Public-RT-Lab3 | `0.0.0.0/0` → Internet Gateway |
| Private-Subnet-A | `10.0.11.0/24` | us-east-1a | Private | Private-RT-Lab3 | `0.0.0.0/0` → NAT Gateway |
| Private-Subnet-B | `10.0.12.0/24` | us-east-1b | Private | Private-RT-Lab3 | `0.0.0.0/0` → NAT Gateway |

All route tables also carry the implicit `10.0.0.0/16 → local` route for intra-VPC traffic.

```
                              Internet
                                  |
                          Internet Gateway
                            (Secure-VPC-Lab3-IGW)
                                  |
        +-------------------------+-------------------------+
        |              Public-RT-Lab3                       |
        |        0.0.0.0/0 -> Internet Gateway              |
        |                                                   |
  Public-Subnet-A (10.0.1.0/24)      Public-Subnet-B (10.0.2.0/24)
  us-east-1a                         us-east-1b
        |  NAT Gateway (NAT-Gateway-Lab3 + Elastic IP)
        |  Public-EC2-Lab3 (public IP, SSM)
        |
        |              Private-RT-Lab3
        |        0.0.0.0/0 -> NAT Gateway
        |
  Private-Subnet-A (10.0.11.0/24)    Private-Subnet-B (10.0.12.0/24)
  us-east-1a                         us-east-1b
  Private-EC2-Lab3 (no public IP, SSM only)
```

**Security controls**

| Control | Configuration |
|---|---|
| Public-EC2-SG | No inbound rules initially; outbound all traffic |
| Private-EC2-SG | No inbound rules initially; outbound all traffic; later a temporary All ICMP - IPv4 inbound rule from `10.0.0.0/16` (VPC only) for the ping test |
| Public-NACL-Lab3 | Associated with both public subnets; rule 100 allow all inbound/outbound (baseline) |
| Private-NACL-Lab3 | Associated with both private subnets; rule 100 allow all inbound/outbound (baseline); deny rule 50 added temporarily for the experiment, then removed |
| IAM role EC2-SSM-Lab3-Role | `AmazonSSMManagedInstanceCore`, attached to both instances for Session Manager |
| VPC Flow Logs | `Secure-VPC-Lab3-FlowLogs`, filter **All**, delivered to CloudWatch log group `vpc-flow-logs-lab3` |

## Test results

Rows were tested live in the lab unless marked otherwise. The Expected column shows whether a block was intentional, so expected blocks are not confused with failures.

| Test | Expected | Result |
|---|---|---|
| Private instance SSM Session Manager connection | Allowed | ✅ Connected (after an initial "not connected" hiccup while the agent registered) |
| Private instance `hostname -I` | Private IP only | ✅ Private IP in `10.0.11.0/24` (`10.0.11.116`), no public IP |
| Private instance `curl -s https://checkip.amazonaws.com` | NAT Elastic IP | ✅ Returned the NAT Gateway's Elastic IP — outbound traffic exits via NAT |
| Private instance `curl -I https://aws.amazon.com` | Allowed via NAT | ✅ HTTP 200 response through NAT |
| Public instance SSM (first launch, no public IP) | Should connect | ❌ Failed — agent never registered; instance missing from Fleet Manager (diagnosed and relaunched, see Lessons) |
| Public instance SSM (after relaunch with public IP) | Allowed | ✅ Connected; outbound traffic exits via IGW with its own public IP |
| Ping public → private `10.0.11.116` before ICMP rule | Blocked by security group | ✅ Blocked as expected — 100% packet loss, Private-EC2-SG had no inbound rules |
| Ping public → private after adding All ICMP inbound from `10.0.0.0/16` | Allowed within VPC | ✅ Replies received — intra-VPC routing + SG rule verified |
| Private NACL inbound DENY rule 50 (all traffic, `0.0.0.0/0`) | Blocked by NACL | ✅ Blocked as expected — SSM session froze; curl/ping return traffic broken (stateless NACL deny) |
| Remove NACL rule 50, wait, reconnect | Allowed again | ✅ SSM back; `curl -I https://aws.amazon.com` HTTP 200 again |
| VPC Flow Logs in CloudWatch | ACCEPT records logged | ✅ ACCEPT records found for instance traffic; fields inspected (see Flow Logs evidence below) |
| Reach private instance from the internet | Blocked by design | Not tested live — no public IP and no inbound route |

## How it was built

1. **VPC.** Created `Secure-VPC-Lab3` (VPC only), IPv4 CIDR `10.0.0.0/16`, no IPv6, default tenancy.
2. **Subnets.** Created the four subnets in the table above (251 usable IPv4 addresses per /24 after AWS reservations).
3. **Internet Gateway.** Created `Secure-VPC-Lab3-IGW` and attached it to the VPC.
4. **Route tables.** First edited the VPC **main** route table by mistake (see Lessons), removed that route, then created dedicated `Public-RT-Lab3` (local + `0.0.0.0/0` → IGW, associated with both public subnets) and `Private-RT-Lab3` (local only at first, associated with both private subnets).
5. **NAT Gateway.** Created `NAT-Gateway-Lab3` in Public-Subnet-A (zonal, us-east-1a, public connectivity) with an allocated Elastic IP, waited for Available, then added `0.0.0.0/0` → NAT Gateway to Private-RT-Lab3. Private instances can now initiate outbound IPv4 connections; unsolicited inbound internet connections are not allowed.
6. **Security groups.** Created `Private-EC2-SG` and `Public-EC2-SG` in the VPC with no inbound rules and outbound all traffic — instances reject unsolicited inbound connections by default.
7. **Network ACLs.** Created `Public-NACL-Lab3` and `Private-NACL-Lab3`, associated them with the matching subnets, and set rule 100 allow-all inbound/outbound as a temporary baseline so routing could be tested independently of NACL restrictions.
8. **SSM role.** Created IAM role `EC2-SSM-Lab3-Role` (trusted entity: EC2) with `AmazonSSMManagedInstanceCore`, so instances can be administered with Session Manager instead of opening SSH to the internet.
9. **Private instance.** Launched `Private-EC2-Lab3` (Amazon Linux 2023, t3.micro, no key pair) in Private-Subnet-A, auto-assign public IP **disabled**, Private-EC2-SG, SSM role attached. Expected and verified: private IP in `10.0.11.0/24`, no public IPv4.
10. **Public instance.** Launched `Public-EC2-Lab3` in Public-Subnet-A with Public-EC2-SG and the SSM role. The first launch had no public IP (see Lessons) and was relaunched with a public IP.
11. **Flow Logs.** Enabled VPC Flow Logs (filter All) to CloudWatch Logs, generated traffic from both instances, and inspected ACCEPT records.
12. **Cleanup.** Terminated both instances, deleted the NAT Gateway, released the Elastic IP, deleted the VPC and the CloudWatch log group (see Cleanup).

## Screenshots

Account, instance, and resource identifiers and public IPs are redacted in all screenshots. Private lab IPs are kept because they are part of the design.

**Architecture diagram** (redrawn to match the lab as built) — VPC `10.0.0.0/16`, 2 public + 2 private subnets across us-east-1a/1b, IGW, NAT in Public-Subnet-A, route tables, security groups, and NACLs:

![Architecture diagram](screenshots/01-architecture-diagram.png)

**Four subnets created** (2 public, 2 private, all Available):

![Four subnets](screenshots/02-four-subnets-created.png)

**Internet Gateway attached** to Secure-VPC-Lab3:

![IGW attached](screenshots/03-internet-gateway-attached.png)

**Public route table** — `0.0.0.0/0` to the Internet Gateway plus the local route:

![Public route table](screenshots/04-public-route-table-igw.png)

**Private route table** — adding `0.0.0.0/0` to the NAT Gateway (edit screen, before saving; the NAT egress test below confirms it took effect):

![Private route table](screenshots/05-private-route-table-nat.png)

**Private security group** — no inbound rules, outbound all traffic to `0.0.0.0/0`:

![Private security group](screenshots/06-private-security-group-no-inbound.png)

**Private instance running with no public IPv4** and private IP `10.0.11.116`:

![Private instance](screenshots/07-private-instance-no-public-ip.png)

**Private instance via SSM** — `hostname -I`, `checkip` returning the NAT Elastic IP (redacted), and `curl -I https://aws.amazon.com` returning HTTP/2 200:

![Private SSM curl via NAT](screenshots/08-private-ssm-curl-via-nat.png)

**First public instance had no public IPv4 address**, so the SSM agent could not register:

![Public instance without public IP](screenshots/09-public-instance-no-public-ip.png)

**Ping blocked by the private security group** before the ICMP rule (100% packet loss):

![Ping blocked](screenshots/10-ping-blocked-by-security-group.png)

**Ping succeeds after the ICMP rule** from `10.0.0.0/16` (0% packet loss):

![Ping success](screenshots/11-ping-success-after-icmp-rule.png)

**NACL deny experiment** — inbound rule 50 DENY all traffic, evaluated before the allow-100 baseline (edit screen, before saving; the frozen SSM session confirms it took effect):

![NACL deny rule 50](screenshots/12-nacl-deny-rule-50.png)

**VPC Flow Log streams** in CloudWatch (ENI stream names redacted). ACCEPT records were inspected in the streams as recorded in my lab notes:

![Flow log streams](screenshots/13-vpc-flow-log-streams.png)

Example ACCEPT record inspected in the log stream, as recorded in my lab notes (account ID, ENI ID, and public IP redacted):

```
2 <account-id-redacted> <eni-id-redacted> <public-ip-redacted> 10.0.11.116 123 34068 17 1 76 1798621811 1798621816 ACCEPT OK
```

Fields: version, account, interface, source IP, destination IP, source port, destination port, protocol, packets, bytes, start, end, ACCEPT/REJECT, status. No REJECT record was captured in this lab, so none is shown.

**Cleanup verified — both instances Terminated:**

![Instances terminated](screenshots/14-instances-terminated-cleanup.png)

**Cleanup verified — NAT Gateway Deleted:**

![NAT gateway deleted](screenshots/15-nat-gateway-deleted-cleanup.png)

## Problems found & lessons learned

### 1. I edited the main route table — then fixed it

I added the `0.0.0.0/0` → IGW route to the VPC's **main** route table instead of a dedicated public route table. I caught the mistake, removed the route, and created separate `Public-RT-Lab3` and `Private-RT-Lab3` tables with explicit subnet associations. Lesson: the main route table is the fallback for subnets without explicit association — putting an internet route there can silently make future subnets public. Dedicated route tables with explicit associations are the safe pattern.

### 2. A public subnet does not automatically give a public IP

The first public instance launched in Public-Subnet-A but with auto-assign public IP off (the default for non-default subnets), so it had only a private IP. With no public IP it had no internet path through the IGW, the SSM agent could never register, and the instance was missing from Fleet Manager. Diagnosed from the Networking tab (Public IPv4: `-`) and fixed by relaunching with a public IP. Lesson: **route to IGW and public IP assignment are two separate things** — a "public subnet" needs both.

### 3. Security groups block even intra-VPC traffic

Ping from the public instance to the private instance (`10.0.11.116`) failed with 100% loss even though both were in the same VPC and the local route was correct. Private-EC2-SG had no inbound rules, so ICMP was dropped at the instance. Adding All ICMP - IPv4 inbound from `10.0.0.0/16` (VPC only, never `0.0.0.0/0`) made ping succeed. Lesson: private subnet placement controls internet reachability; the security group controls who can talk to the instance at all — including neighbours inside the VPC. (A first ping to a mistyped address also failed, which was a good reminder to check the exact IP before debugging the network.)

### 4. A NACL deny froze my SSM session

Adding inbound **DENY rule 50** (all traffic, `0.0.0.0/0`) to Private-NACL-Lab3 froze the SSM session and broke curl, even though routing, NAT, and security groups were unchanged. Rule 50 is evaluated before the allow-100 baseline (lowest number wins), and NACLs are **stateless**: return traffic for outbound connections needs explicit allowance, unlike stateful security groups which allow return traffic automatically. Removing rule 50 and waiting for the agent to reconnect restored everything (HTTP 200 again). Lesson: SG = stateful, instance-level, allow-only. NACL = stateless, subnet-level, allow + deny, rule order matters — a deny NACL can break return traffic even when everything else is correct.

### 5. NAT Gateway and Elastic IP cost money — clean up in the same session

The NAT Gateway bills hourly plus its Elastic IP, idle or not, and an unattached Elastic IP also bills. The lab was sequenced to finish testing and delete the NAT Gateway and release the Elastic IP in the same session instead of leaving them running. Lesson: in cloud labs, the cleanup step is part of the design, not an afterthought.

### 6. SSM Session Manager instead of SSH

Both instances were administered through Session Manager with an IAM role — no key pair, no port 22 open, no inbound management access at all, including for the public instance. The tradeoff discovered in this lab: SSM depends on the agent reaching AWS endpoints, so network mistakes (no public IP, NACL deny) also break your management channel. That dependency is worth designing around (see Future improvements).

## Security notes

- Private instance has **no public IP** and no inbound security-group rules by default; it is unreachable from the internet by design and reaches out only through NAT.
- No SSH/key pairs anywhere; administration is IAM-authenticated via Session Manager.
- The temporary ICMP rule was scoped to the VPC CIDR `10.0.0.0/16`, not the internet.
- NACL allow-all rule 100 was a deliberate lab baseline to test routing independently — it is **not** a production NACL design.
- VPC Flow Logs record traffic **metadata** (source/destination, ports, bytes, ACCEPT/REJECT), not packet contents — a network audit trail, similar in spirit to CloudTrail for API calls.
- No account IDs, instance IDs, or public IPs are published in this repo.

## Future improvements

- **VPC interface endpoints for SSM** (`ssm`, `ssmmessages`, `ec2messages`) so private instances can be managed without NAT/internet dependency
- **One NAT Gateway per AZ** for high availability (this lab used a single NAT in us-east-1a; private subnets in us-east-1b depended on it)
- Tighter NACLs (ephemeral return ports, explicit deny rules with intent) and security-group-to-security-group rules instead of CIDR-based rules
- A second private tier (e.g. database subnet with no NAT route at all)
- **Terraform** to define the VPC, subnets, route tables, NAT, SGs, NACLs, and flow logs as code
- Flow Log analysis with CloudWatch Logs Insights / Athena queries (top talkers, REJECT patterns)

## Repository structure

```
aws-secure-vpc-lab/
├── README.md
├── .gitignore
├── screenshots/        # redacted test evidence
└── docs/
    └── lab-notes.md    # my original step-by-step notes
```

## How to reproduce

1. Create VPC `10.0.0.0/16`; create public subnets `10.0.1.0/24` (AZ-a) and `10.0.2.0/24` (AZ-b), private subnets `10.0.11.0/24` (AZ-a) and `10.0.12.0/24` (AZ-b).
2. Create and attach an Internet Gateway. Create a public route table (`0.0.0.0/0` → IGW) for the public subnets and a private route table for the private subnets. Do not put the IGW route in the main route table.
3. Create a NAT Gateway with an Elastic IP in a public subnet; add `0.0.0.0/0` → NAT to the private route table. Note the hourly cost and plan same-session cleanup.
4. Create security groups with no inbound rules and outbound all traffic; create NACLs with a baseline allow rule for the routing tests.
5. Create an EC2 IAM role with `AmazonSSMManagedInstanceCore`. Launch a private instance (no public IP) and a public instance (**auto-assign public IP enabled**), both with the SSM role and no key pair.
6. Connect via Session Manager and run the test table above: checkip/curl from private (NAT Elastic IP) vs public (own public IP), ping before/after the ICMP rule, NACL deny/restore, Flow Logs ACCEPT records.
7. Clean up immediately (next section).

## Cleanup

To avoid ongoing cost and leave no standing access:

- Terminate both EC2 instances
- **Delete the NAT Gateway** and wait until it shows Deleted
- **Release the Elastic IP**
- Delete the VPC Flow Log and its CloudWatch log group
- Delete the VPC (subnets, route tables, security groups, NACLs, and IGW go with it / detach first as prompted)
- Delete the `EC2-SSM-Lab3-Role` IAM role if no longer needed

Cleanup of both EC2 instances (Terminated) and the NAT Gateway (Deleted) is screenshot-verified above. Releasing the Elastic IP and deleting the VPC and CloudWatch log group were completed as recorded in my lab notes.

---

*Part of my AWS cloud security portfolio. Project 1 (secure static website with private S3 + CloudFront + OAC) and Project 2 (IAM Security Lab) are in separate repositories.*
