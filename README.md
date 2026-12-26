# AWS Three-Tier Architecture Project

## Project Overview
A Three-Tier Web Application deployed on Amazon Web Services (AWS).

This project demonstrates a secure and scalable architecture using Web, Application, and Database tiers.

## AWS Services Used
- Amazon VPC
- Public and Private Subnets
- Internet Gateway and NAT Gateway
- Amazon EC2
- Application Load Balancer (ALB)
- Internal Application Load Balancer
- Amazon RDS (MySQL)
- Security Groups
- AWS Systems Manager
- Amazon Linux 2023

## Architecture

1. Web Tier: Nginx hosted on an EC2 instance.
2. Application Tier: Python Flask application hosted on a private EC2 instance.
3. Database Tier: Amazon RDS MySQL storing feedback records.

## Application Flow

User → Public ALB → Nginx Web Server → Internal ALB → Flask App → Amazon RDS

## Features
- Feedback submission form
- Nginx reverse proxy
- Flask REST endpoint
- MySQL database integration
- Private application and database tiers
- Load balancer health checks

## Technologies
Python, Flask, PyMySQL, Nginx, MySQL, AWS, GitHub.

## Project Documentation
See the project report and architecture diagram for implementation details.

## Author
Prahlad Singh
