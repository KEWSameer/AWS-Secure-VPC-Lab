# Lab Notes — Secure VPC Network Architecture (Project 3)

> My original step-by-step notes from building this lab, kept as build evidence. Account IDs, instance/ENI/resource IDs, and public IPs have been redacted; private lab IPs are kept because they are part of the design.

---

Lets start the 3rd lab- Secure VPC Network Architecture 

in this lab , i am going to create a vpc, then 4 subnets (2 public subnets and 2 private subnets) across 2 AZ's, then i will configure internet gateway to connect the public network to the internet. Then i will configure route table to separate public and private traffic. Then i will configure NAT gateway to allow private resources to access the internet without accepting unsolicited inbound internet connections. then Configure Security Groups and NACLs to apply network access restrictions. after that, Deploy EC2 instances to test network isolation and connectivity. then i will enable VPC flow logs to monitor traffic and then testing. 

1. creating a VPC:

i am from the admin account (Sameer). go to vpc, then create VPC. then choose VPC only, name it (I am naming that Secure-VPC-Lab3) , Then in IPv4 CIDR block, choose IPv4 CIDR manual input. in IPv4 CIDR, i am inputting 10.0.0.0/16. then choose No IPv6 CIDR block, in tenancy, choose default. keep VPC encryption control None and create the VPC. Now there is 2 VPC showing. Cause from the previous labs, the VPC was created. Now, i am deleting the old VPC and old subnets that were created for other tasks. Done, there is only 1 VPC that i created a little while ago. 

2. its time for creating subnets

in the VPC tab's left side bar, go to subnets. lets create the subnets. press create subnet. then choose your vpc, 
then enter name Iam naming Public-subnet-A. i am entering us-east-1a in Availability Zone(AZ), in IPv4 subnet CIDR block, i am entering 10.0.1.0/24 . It will provide is 251 useable IPv4 address. Now, click on create subnet.

lets create 3 more. 

Name         -  Public-Subnet-B     Private-Subnet-A     Private-Subnet-B
AZ           -  us-east-1b          us-east-1a           us-east-1b
IPv4 subnet  -  10.0.2.0/24         10.0.11.0/24         10.0.12.0/24

create 3 at once. like click on create subnet. enter one subnet's details, before create subnet button, there is add new subnet. click there, and inter the end one. then again on the bottom, click add new subnet and enter the 3rd one's details. That's how  you create many subnets in one go. 

3. Now, lets create and configure the internet gateway

in the vpc dashboard, you will see internet gateway under route tables. click on that. then click on create internet gateway. Give it a name like Secure-VPC-Lab3-IGW then create it. Now we have to attach this to our vpc. click on the action button on top right and then choose attach to a vpc. Or you should see a green pop up to attach to a vpc. you can also click on that. then select your vpc from the dropdown and attach your VPC. Our vpc part is completed. 

4. Configuring route table

since we have 2 type of subnets- public and private, you need to configure 2 route table. 
Now, go to route tables from the left side bar. 

there we can see already a route table exits. inside the table, the existing route's destination is 10.0.0.0/16 and the target is local. This allows communication within your VPC. This is important. Now create another rule on this one. Click on edit routes. 
then add route.
On the destination, choose 0.0.0.0/0 , in target choose Internet Gateway. under that, choose the secure-vpc-lab3-igw. Then save changes. Now you should see 2 routes on this table. 
so, what we just added? 0.0.0.0/0 means all connection from internet and it will go to our internet gateway 

Ops, the main is saying yes. i edited the VPC's main route table rather than a dedicated public route table. First need to fix that. i clicked on the edit routes. and removed the route i just added, then save changes. 
Then going back to the route tables. There i created a route table named Public-RT-Lab3 , inside that, i created the 0.0.0.0/0 to my IGW. 
Then i added the subnet. i clicked on subnet associations, clicked edit subnet associations, selected the 2 public one. then save associations. Public route is done, now, let create another table to add the private subnets. 

Now, create another route table and name it Private-RT-Lab3 
Then click on it and then subnet associations > edit subnet associations, choose the private subnet A and B , then save associations. 
 
Now, in the route table, you should have total 3 table. you just created 2 table, Public and private. and in public table, you added - Public-Subnet-A, public-Subnet-B, Local + Internet Gateway route and in private table, you added - Private-Subnet-A, Private-Subnet-B, Local route only. 

5. Now, configure NAT gateway

go to NAT gateways, then create NAT gateway. Then enter details. I am providing Name = NAT-Gateway-Lab3
Availability mode=Zonal
Availability Zone=us-east-1a
Subnet=Public-Subnet-A
Connectivity type=Public
on , Elastic IP allocation, click in the side Allocate Elastic IP. then aws will provide you an IP 
create the NAT gateway and wait a bit to state goes to pending to available. 

Remember, NAT gateway and Elastic IP also cost money. 


Now, go to the route table, then private-RT-Lab3, click on edit route, then add route

add 0.0.0.0/0 and set target to NAT Gateway and then choose your NAT gateway , than Save it. 
Now, this is how it will work


 Internet
  /|\ |
   | \|/
Internet Gateway
  /|\ |
   | \|/
Public-Subnet-A
NAT Gateway lives here
  /|\ |
   | \|/
Private-RT-Lab3
0.0.0.0/0 → NAT Gateway
  /|\ |
   | \|/
Private Subnets A and B

The NAT Gateway allows private instances to initiate outbound IPv4 connections. It does not allow unsolicited inbound internet connections.

Now, lets create a security group:
Security Groups act as virtual firewalls for AWS resources. 
go to  EC2 → Security Groups → Create security group.

Inter security group name - Private-EC2-SG
you can add description like Security group for private EC2 instances
in VPC choose the Secure-VPC-Lab3

Leave Inbound rule empty
We want private EC2 instances to reject unsolicited inbound connections.

Now create Outbound Rule
Tupe - All Traffic > Destination - 0.0.0.0/0 [typo in original notes: "0.0.0.0/24"; actual rule was 0.0.0.0/0 — see screenshot 06 in the repo], then Save it. 
This allows outbound traffic. Our NAT Gateway and subnet routing determine how internet-bound traffic travels.

Now, Create a Public Security Group

Go to the security group again, then create a security group, 
Name it Public-EC2-SG , put a description like Security group for public EC2 instances and choose your VPC 

Again, leave the inbound rules empty and in outbound rule , choose All traffic and destination 0.0.0.0/0

Why create two security groups?

Private-EC2-SG	                 Public-EC2-SG

Private resources	         Public resources
No inbound access initially	 No inbound access initially
Outbound allowed	         Outbound allowed

Now, lets create the Network ACL
Security Groups	                                 Network ACLs
Operate at instance/network interface level	 Operate at subnet level
Stateful	                                 Stateless
Allow rules only	                         Allow and deny rules
Return traffic automatically allowed	         Return traffic needs separate rules


Go to VPC > Network ACL 
then create Network ACL 
choose name to Public-NACL-Lab3 and choose VPC 
then create Network ACL

then go to that NACL, then click on subnet associations, then Edit subnet associations
add the 2 Public subnet, then save it. 
Public NACL is done. now create Private NACL,   
go to create Network ACL again, 
choose name to Private-NACL-Lab3 and choose VPC 
then create Network ACL
then go to that NACL, then click on subnet associations, then Edit subnet associations
add the Private subnets here and save it 

Now, lets configure the Public NACL rule. 

go to VPC → Network ACLs → Select Public-NACL-Lab3 , then in inbound rule, click on edit inbound rules. 
then add new rule. Rule number-100, Type- All traffic, source- 0.0.0.0/0 , Allow
save changes

go to Outbound rules, click edit outbound rules , add a rule same as before. 
rule number 100, All traffic will go 0.0.0.0/0 and allow. 

Now, do the same in Private NACL 
Direction	Rule	    Destination/Source	Action
Inbound	        100	    0.0.0.0/0	        ALLOW
Outbound	100	    0.0.0.0/0	        ALLOW


Why are we allowing all traffic Now?
This is a temporary baseline for our lab. It lets us test routing independently of NACL restrictions.

Now, we will add 2 EC2- a public one, and a private one. then We will use AWS Systems Manager Session Manager for administration instead of opening SSH to the internet.

First, we need to give EC2 permission to communicate with Systems Manager.
go to IAM > role > create role
in trusted entity type- choose AWS service, then in use case- choose EC2, the in use case- choose EC2, then hit next , search a policy named AmazonSSMManagedInstanceCore, tick the box, thn hit next, name it EC2-SSM-Lab3-Role and then scroll down and create role 

Now, we will create EC2
Go to EC2 → Instances → Launch instances.
select amazon Linux, choose amazon Linux 2023 Kernel-6.18 AMI , we will keep Instance type to t3.micro and Proceed without a key pair
in network settings, click edit. add our Secure-VPC-Lab3, in subnet, add Private-Subnet-A, Keep Auto-assign public IP Disabled. [corrected: original notes said "Enabled"; the actual private instance had no public IP — see screenshot 07 in the repo] in Firewall (security groups), choose Select existing Security group. and choose Private-EC2-SG
Now, scroll down and expand the Advance details . Find IAM instance profile. And choose EC2-SSM-Lab3-Role. If everything you did right , the expected config is 
- Private subnet: 10.0.11.0/24
- No public IPv4 address
- Private-EC2-SG attached
- SSM IAM role attached
- Amazon Linux 2023

Now, launch the instance. if any pop up come, select proceed without key pair. 
now, go to EC2 > Instances , click on the instance ID, click on the down arrow beside connect, click on connect with SSM session manager. If you see something like command line, means It running properly.

Now, lets check hostname. 
Type hostname -I and then enter

an IP should come which is belong to 10.0.11.0/24

now, lets check public IP. Type curl -s https://checkip.amazonaws.com and enter

This is our elastic IP. to cross check, open aws in a new tab. search Elastic IP. there you will see the allocated IP 

now run 
curl -I https://aws.amazon.com

it will return http response. 



Now, lets create the public instance. Go to EC2 > instances > Launch an instance 
Name it Public-EC2-Lab3
keep it same for OS image, AMI, Instance type, No key pair as before.
Then in network settings,  click on select existing group and choose Public-EC2-SG
and from advance details, choose EC2-SSM-Lab3-Role
then launce the instance. 
scroll down and select visit all instances. 
the instance state is running, but still wait a few minutes to pass the status check. 
click on instance ID and connect via SSM-Manager as before.

[Added later] The first public instance launched with no public IP (auto-assign public IP was off, the default for non-default subnets), so the SSM agent never registered and the instance was missing from Fleet Manager. I terminated it and relaunched with Auto-assign public IP Enabled, Public-EC2-SG, and the SSM role; then SSM connected normally.


Now, make sure both instances are open in 2 tab- public one and the private one. 
Now, from the public instance try to ping the private ip, type 
ping -c 3 110.0.11.116

Now the "after" test:

go to EC2 → Security Groups → Private-EC2-SG → Inbound rules → Edit inbound rules → Add rule
Type: All ICMP - IPv4, Source: Custom → 10.0.0.0/16, then Save rules

Now go back in public instance SSM session and try to ping again. you can type ping -c 3 10.0.11.116 or use up arrow, then enter. 
Now, the ping is returning properly 

Now, lets move to NACL test.
before that, in your private instance type curl -I https://aws.amazon.com 
it should give you http 200 response. This is our baseline. 

Now, go to VPC → Network ACLs → Private-NACL-Lab3 → Inbound rules → Edit inbound rules
add another rule 
rule number 50 , All traffic, source 0.0.0.0/0 , deny 
why 50? cause small number wins 
Now, it should block all the access from all source. Go back to the Public-EC2-Lab3
try again to ping 
ping -c 3 10.0.11.116

Now, public traffic is not going to the private one. 

Lets move to the private one. it should be freeze by now. why? cause we just removed all traffic from the internet to our private subnet. 
Note that, SG = stateful, instance-level, allow-only. NACL = stateless, subnet-level, allow + deny, rule order matters. A deny NACL can break return traffic even when SGs and routing are correct.

Now, go to VPC → Network ACLs → Private-NACL-Lab3 → Inbound rules → Edit inbound rules and remove the 50's rule we just added and save 
and then wait 1 minute , then re-connect the private ec2
if it shows any error like (<instance-id-redacted> is not connected), wait around 5 minutes and reload the page. 
Now, it opened.
Try this command - curl -I https://aws.amazon.com
it is showing http 200 response again. 

Now, lets go to vpc flow logs 

go t o VPC, then vpss > select Secure-VPC-Lab3. click on VPC ID, then scroll down and select Flow logs. Then create Flow logs. 
Name it Secure-VPC-Lab3-FlowLogs
 filter - all 
Maximum aggregation interval - all
Destination - Send to cloudwatch logs
Destination group - vpc-flow-logs-lab3
service access - choose Create and use a new service role 
then scroll down and create flow log 


after log creation, lets make some traffic to the ec2's 

go to the both ec2's tab, use up arrow. and then enter. private will use curl command and public will use ping command. 

Now, lets go to CloudWatch. from the left side bar, scroll down and choose Log management 
There you will find the vps-flow-log-lab3 
click on that 
scroll down. There , you will find log streams. click on one of them . you will find like 

2 <account-id-redacted> <eni-id-redacted> <public-ip-redacted> 10.0.11.116 123 34068 17 1 76 1798621811 1798621816 ACCEPT OK

those fields are - Version, account, Interface, source IP, Destination IP, Source port, Destination port, Protocol, packets , Bytes, start, end (ACCEPT/REJECT), Status 

Flow Logs record traffic metadata — who talked to whom, ports, bytes, accept/reject — not packet contents

From here, you can monitor everything of your recourses.  


Our lab is done. Here, we've created VPC, subnets, NACL, NAT Gateway, Public and Private EC2 instance and so on. 
Lets clean those up so that we don't get any surprise cost from our beloved AWS. 

1. EC2. go to EC2 > instances running > select both and then click instance state, and click on terminate instances. wait a bit to confirm both are terminated. make a reload to double check 

2. NAT Gateway. Search NAT Gateways , select NAT-Gateway-Lab3, then click on action , then delete Nat Gateway. it will ask you to type delete. Type and confirm. then again, wait until the delete is confirm 

3. Elastic IP. search for Elastic IP. it will take you to VPC > Elastic IP Address , click on action , and release the IP. Reload once to confirm 

Now, our main costly things are deleted. We can keep other stuff running. those won't cost us as we already deleted the EC2, Nat Gateway and Elastic IP. 
But we will also delete everything to cleanup properly. Otherwise, it won't match as the title. 

4. VPC. search for VPC and delete the secure-VPC-Lab3 
5. Subnets. from the left side bar, go to subnets. deleting the VPC should delete those subnets. Just make sure it has been deleted properly 
6. Route table . from the left side bar, go to route table. those should be gone too. refresh the page to double check.  
7. Security groups. Make sure security group from EC2 is also deleted. 
8. CloudWatch log , You can go to CloudWatch > log management and delete the vpc-flow-log-lab3








