# AWS Infrastructure Monitoring Dashboard

## Project Overview
This project demonstrates how to monitor an AWS EC2 instance using Amazon CloudWatch. I created a CloudWatch dashboard to observe server performance and infrastructure health through monitoring metrics.

## Project Objective
- Launch and monitor an Amazon EC2 instance.
- Explore AWS CloudWatch metrics.
- Create a dashboard to visualize infrastructure performance.
- Understand basic server monitoring and health checks.

## AWS Services and Tools
- Amazon EC2
- Amazon CloudWatch
- AWS Management Console

## Architecture and Workflow
1. Created an EC2 instance using Amazon Linux 2023.
2. Used Amazon CloudWatch to access EC2 monitoring metrics.
3. Explored instance-level performance metrics.
4. Created a CloudWatch dashboard with monitoring graphs.
5. Observed CPU usage, network activity, and instance status checks.

## Metrics Monitored
- CPUUtilization
- NetworkIn
- NetworkOut
- StatusCheckFailed
- StatusCheckFailed_Instance
- StatusCheckFailed_System

## Project Observations
During the selected monitoring period:
- CPU utilization reached approximately 1.24%.
- Network activity was visible in the CloudWatch graphs.
- Instance and system status check metrics showed 0, indicating no reported status check failures during the observed period.

## What I Learned
- How to launch and monitor an EC2 instance.
- How to navigate Amazon CloudWatch metrics.
- How to create a CloudWatch monitoring dashboard.
- How to interpret basic infrastructure performance metrics.
- The importance of monitoring AWS resources and managing cloud costs.

## Cost Awareness
This project used basic EC2 monitoring. Detailed monitoring was not enabled. AWS resource usage and associated charges should be checked and unnecessary resources stopped or removed after practice.

## Screenshots
The following screenshots show the AWS EC2 monitoring dashboard and CloudWatch metrics created during this project.

- CloudWatch dashboard
- EC2 monitoring metrics
- Infrastructure monitoring results

---
**Project Type:** Beginner AWS Hands-on Project  
**Focus:** Cloud Infrastructure Monitoring
