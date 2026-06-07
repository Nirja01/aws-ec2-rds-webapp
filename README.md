# 🖥️ AWS EC2 + RDS Multi-Tier Web App

## Project Overview
Deployed a multi-tier web application infrastructure on AWS using 
EC2 and RDS MySQL database connected via a custom VPC.

## What I Built
- Launched EC2 virtual server (t3.micro) on AWS
- Created RDS MySQL database (db.t4g.micro) on free tier
- Built custom VPC (nirja-vpc) with public and private subnets
- Connected EC2 and RDS within the same VPC
- Configured security groups for secure communication
- Set up Internet Gateway and Route Tables

## Architecture
Internet
↓
EC2 Server (nirja-web-server)
↓
RDS MySQL Database (nirja-database)
↓
Custom VPC (nirja-vpc)

## Technologies Used
- AWS EC2
- AWS RDS (MySQL)
- AWS VPC
- AWS Security Groups
- AWS Internet Gateway

## What I Learned
- Multi-tier architecture design
- VPC networking and subnets
- Database deployment on cloud
- EC2 and RDS integration
- Cloud security best practices

## Author
Nirja Bhattarai | CompTIA Cloud+ Candidate
