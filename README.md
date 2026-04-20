# AWS EC2 Static Website Hosting with IAM Access Control

## Deployed Link

[Live Website - Nilanshu Kumar Singh](http://100.26.138.223/)

---

## Project Overview

This project demonstrates how to deploy a static website on an Amazon EC2 instance and apply IAM-based access control for EC2 visibility and management.

---

## Screenshots

### 1. EC2 Instance (Main Account)

![EC2 Instance](EC2_Instance1.png)

### 2. Website Output (Elastic IP)

![Website](Deployed_Website2.png)

### 3. IAM User1 (No Access)

![User1](ec2-instance_user1.png)

### 4. IAM User2 (Access)

![User2](ec2-instance_user2.png)

### 5. Elastic IP

![Elastic IP](elastic-ip.png)

---

## IAM Users

### User1

- No permissions assigned
- Cannot access EC2

### User2

- Attached policy: AmazonEC2FullAccess
- Can access EC2 instances

---

## Challenges Faced

- Website was not opening initially due to missing HTTP (port 80) inbound access in the security group.
- Confusion in IAM user permissions.
- Region mismatch issue caused the instance to be hidden for user2.
- Resolved by configuring the correct security group rule and selecting the correct AWS region.

---

## Conclusion

Successfully deployed a static website on AWS EC2 and implemented IAM access control using two IAM users with different permission levels.
