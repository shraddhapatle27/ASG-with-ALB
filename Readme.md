# AUTO SCALING WITH APPLICATION LOAD BALANCER (AWS)
### Introduction
#### 
This project focuses on implementing AWS Auto Scaling Groups integrated with an Application Load Balancer (ALB) to create a scalable, reliable, and cost-efficient cloud architecture. The Application Load Balancer distributes incoming HTTP/HTTPS traffic across multiple EC2 instances, ensuring requests are routed only to healthy targets. Auto Scaling dynamically adjusts the number of instances based on predefined metrics such as traffic load and resource utilization, allowing the application to handle varying user demand efficiently.

Additionally, the project demonstrates path-based routing, where user requests are directed to different applications such as Home, Mobile, and Laptop based on URL paths. Each application is managed by its own Auto Scaling Group, enabling independent scaling and better fault isolation. This architecture improves application performance, ensures high availability across multiple Availability Zones, and optimizes costs by scaling resources up or down according to demand.

### Overview
This project demonstrates how to deploy an Application Load Balancer (ALB) with multiple Auto Scaling Groups (ASG) using Launch Templates.
Traffic is routed to different Auto Scaling Groups (Home, Mobile, Laptop) based on listener rules.

![Architecture](./IMG/architecture.jpeg)

**Home ASG** – Dynamic Scaling:
Automatically increases or decreases EC2 instances based on real-time traffic or CPU usage to handle unpredictable demand.

**Mobile ASG** – Static Scaling:
Runs with a fixed number of EC2 instances since traffic is stable and predictable.

**Laptop ASG** – Scheduled Scaling:
Scales instances up and down at predefined times to match known usage patterns and reduce costs.

## Step-1
**Launch Templates**

![](./IMG/Screenshot%20(3).png)

Launch Templates define how EC2 instances are created.
Create three launch templates:
* Home Launch Template
* Mobile Launch Template
* Laptop Launch Template

### User Data Scripts

#### Home
#!/bin/bash

sudo yum update -y 
sudo yum install -y httpd 
sudo systemctl start httpd
 sudo systemctl enable httpd 
echo "<>This is Home page $(hostname -f)</>" > /var/www/html/index.html
#### Mobile
#!/bin/bash

sudo yum update -y 
sudo yum install -y httpd 
sudo systemctl start httpd sudo systemctl enable httpd
sudo mkdir /var/www/html/mobile 
echo "<>This is mobile page $(hostname -f)</>" > /var/www/html/mobile/index.html
#### Laptop
#!/bin/bash

sudo yum update -y 
sudo yum install -y httpd 
sudo systemctl start httpd 
sudo systemctl enable httpd
sudo mkdir /var/www/html/laptop 
echo "<>This is laptop page $(hostname -f)</>" > /var/www/html/laptop/index.html

## Step-2
**Auto Scaling Groups (ASG)**

![](./IMG/Screenshot%20(2).png)
Create three Auto Scaling Groups (ASG) using the launch templates:

**Home ASG (Dynamic)**

* Minimum capacity: 1

* Desired capacity: 2

* Maximum capacity: 4

Scaling policy: Based on CPU utilization (dynamic scaling)

**Mobile ASG (Static)**

* Minimum capacity: 2

* Desired capacity: 2

* Maximum capacity: 2

Scaling policy: No scaling policies attached (static scaling)

**Laptop ASG (Scheduled)**

* Minimum capacity: 1

* Desired capacity: 1

* Maximum capacity: 3

Scaling policy: Scheduled scaling (based on predefined time schedules)

## Step-3
**Target Groups**

![](./IMG/Screenshot%202026-01-03%20165925.png)
Create three target groups:
* Home Target Group
* Mobile Target Group
* Laptop Target Group

## Step-4
**Attach Auto Scaling Groups to Target Groups**

Attach each Auto Scaling Group to its respective target group:

* Home ASG → Home Target Groups

* Mobile ASG → Mobile Target Groups

* Laptop ASG → Laptop Target Group

Purpose:This allows the Load Balancer to send traffic to EC2 instances created by the ASGs.

## Step-5

**Application Load Balancer**

![](./IMG/Screenshot%202026-01-03%20170036.png)
Create an Application Load Balancer (ALB):

* Internet-facing

* Select the same VPC as ASGs

* Choose public subnets

* Attach a security group

Purpose:The ALB distributes incoming traffic across multiple EC2 instances.

## Step-6
**Listener and Routing Rules**

Create an HTTP listener on port 80 and add rules:

* /home* → Home Target Group

* /mobile* → Mobile Target Group

* /laptop* → Laptop Target Group

Purpose:
Listener rules enable path-based routing to different applications.

## Step-7
**Security Groups and Network Access**

* Update security groups to allow:

* Inbound traffic on port 80 (HTTP)

* Outbound traffic to all destinations

NAT Gateway access if EC2 instances are in private subnets

Purpose:
Security groups control network access and ensure secure communication.
## Step-8
**Test the Application**

1. Copy the DNS name of the Application Load Balancer

2. Open a web browser and test:

* /home
![](./IMG/Screenshot%20(6).png)

* /mobile
![](./IMG/Screenshot%20(5).png)

* /laptop
![](./IMG/Screenshot%20(4).png)

Purpose:
Verifies correct routing and Auto Scaling Group functionality.

## Summary
This project implements an AWS Application Load Balancer with three Auto Scaling Groups—Home, Mobile, and Laptop—using launch templates. The load balancer uses path-based routing to forward traffic to separate target groups, while different scaling strategies are applied: dynamic scaling for Home to handle unpredictable traffic, static scaling for Mobile for stable workloads, and scheduled scaling for Laptop to optimize cost during known usage times. The solution ensures high availability, scalability, and efficient resource utilization.
