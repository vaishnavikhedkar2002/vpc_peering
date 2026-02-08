# VPC PEERING

## Project Description

To establish secure private connectivity between two VPCs located in different AWS regions (Mumbai and N. Virginia) using VPC Peering, allowing EC2 instances to communicate using private IP addresses and ping command for testing.

- Secure cross-region connectivity.

- Private communication without using the public internet.

- Multi-region application deployment.

- High availability and disaster recovery design.

## AWS Services Used

- Amazon VPC – To create isolated virtual networks(vpc-a,vpc-B)

- EC2 – To launch virtual servers

- VPC Peering Connection – To connect two VPCs

- Route Tables – To route traffic between VPCs

- Security Groups – For traffic control

- Ping – To test connectivity

## Project Components

Mumbai Region (ap-south-1):-

- VPC-A

- Public Subnet

- Private Subnet

- Internet Gateway

- Route Tables

- EC2 Instances:
  - Proxy
  - App

N. Virginia Region (us-east-1):-

- VPC-B
- Private Subnet
- EC2 Instance:
- DB

## Architecture Overview

![alt text](<vpc img/WhatsApp Image 2026-02-07 at 2.33.34 PM.jpeg>)

## PART 1 — Create VPC-A (Mumbai Region)

### Step 1: Create VPC-A
Region: Mumbai (ap-south-1)

CIDR Block: 10.0.0.0/16

![alt text](<vpc img/Screenshot (8).png>)
### Step 2: Create Two Subnets

Public Subnet : CIDR(10.0.1.0/24)

Private Subnet : CIDR(10.0.2.0/24)

![alt text](<vpc img/Screenshot (9).png>)
### Step 3: Create Internet Gateway
Create an Internet Gateway (IGW)
Attach it to VPC-A
![alt text](<vpc img/Screenshot (10).png>)
### Step 4: Create Route Tables
Public Route Table

Add route:

0.0.0.0/0 → Internet Gateway

Associate with Public Subnet

Private Route Table
Keep default route only
Associate with Private Subnet

![alt text](<vpc img/Screenshot (11).png>)
### Step 5: Launch EC2 Instances (Mumbai Region)
Instance Name:

 - Proxy
(Public Subnet)
 - App(Private subnet)

 ![alt text](<vpc img/Screenshot (16).png>)

 ## PART 2 — Create VPC-B (N. Virginia Region)

 ### Step 6: Create VPC-B
- Region: N. Virginia (us-east-1)
- CIDR Block: 192.168.0.0/16
![alt text](<vpc img/Screenshot (12).png>)
### Step 7: Create Private Subnet

Private Subnet : CIDR
(192.168.1.0/24)

![alt text](<vpc img/Screenshot (13).png>)
### Step 8: Launch EC2 Instance (N. Virginia)
Instance Name : DB
Private subnet

![alt text](<vpc img/Screenshot (17).png>)

## PART 3 — Initial Connectivity Testing (Before Peering)
### STEP 9: SSH into Proxy Instance

```
ssh -i key.pem

ec2-user@<proxy-public-ip>
 ```

 **ping app Server**

 ```ping <app-private-ip>```
 
 Ping successful

 ![alt text](<vpc img/Screenshot (19).png>)
 ![alt text](<vpc img/Screenshot (20).png>)

### STEP 10: SCP from Proxy to App & SSH into App

``` 
scp -i key.pem key.pem ec2-user@<app-private-ip>:/home/ec2-user
ssh -i key.pem ec2-user@<app-private-ip>
```
![alt text](<vpc img/Screenshot (21).png>)
![alt text](<vpc img/Screenshot (22).png>)
### STEP 11: Ping DB from App

```ping <db-private-ip>```

Ping failed — no route & no peering connection.

![alt text](<vpc img/Screenshot (23).png>)

## PART 4 — Create Cross-Region VPC Peering

### STEP 12: Create VPC Peering Connection
Requester: VPC-A (Mumbai)

Accepter: VPC-B (N. Virginia)

Accept request from N. Virginia region

![alt text](<vpc img/Screenshot (24).png>)
VPC Peering successfully established.

![alt text](<vpc img/Screenshot (25).png>)
## PART 5 — Route Table Configuration
### STEP 13: Update Route Table of VPC-A

Target: VPC Peering Connection

![alt text](<vpc img/Screenshot (26).png>)
### Update Route Table of VPC-B

Target: VPC Peering Connection

![alt text](<vpc img/Screenshot (27).png>)
## PART 6 — Modify Security Group 
**Proxy & App Instances:**

Allow ICMP → 10.0.0.0/16

Allow SSH →
10.0.0.0/16


**DB Instance:**

Allow ICMP → 192.168.0.0/16

Allow SSH → 192.168.0.0/16


![alt text](<vpc img/Screenshot (18).png>)
## PART 7 — Final Connectivity Testing

### STEP 14: Ping from Proxy to DB
```
ping <db-private-ip>
```
Ping successful.

![alt text](<vpc img/Screenshot (28).png>)
## Conclusion

This project successfully demonstrates secure cross-region networking using AWS VPC Peering. It enables low-latency, private communication between workloads deployed in different AWS regions, improving security, reliability, and architectural flexibility.

- Multi-region application deployment.

- Disaster recovery architecture.

- High availability systems.

- Secure backend connectivity.