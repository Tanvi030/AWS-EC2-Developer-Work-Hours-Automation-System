# AWS EC2 Developer Work Hours Automation System

## 📌 Project Overview
An AWS-based automation system that automatically starts and stops EC2 instances according to individual developers' working schedules. It helps reduce unnecessary instance runtime, manual effort, and resource wastage.

## ❗ Problem Statement
In many organizations, developers use individual EC2 instances for their daily work. However, these instances may remain running even after working hours, leading to unnecessary cloud resource usage and increased AWS costs.

When multiple developers have different working schedules, manually starting and stopping each EC2 instance becomes time-consuming and can lead to human errors.

## 💡 Proposed Solution
Developed an automated AWS solution using Lambda and EventBridge Scheduler that checks each developer's working schedule and automatically starts or stops their EC2 instance based on the current time.

## ☁️ AWS Services Used
- **Amazon EC2** – Hosts developer instances.
- **AWS Lambda** – Executes automation logic using Python and Boto3.
- **Amazon EventBridge Scheduler** – Triggers Lambda every 5 minutes.
- **AWS IAM** – Manages permissions.
- **Amazon CloudWatch** – Monitors executions and stores logs.

## ⚙️ How It Works
1. EventBridge triggers Lambda every 5 minutes.
2. Lambda checks the current time in IST.
3. It compares the time with each developer's working schedule.
4. It checks the EC2 instance state.
5. It starts or stops instances when required.
6. CloudWatch records execution logs.

## ✨ Key Features
- Automated EC2 start/stop management.
- Individual developer working schedules.
- IST timezone-based scheduling.
- Weekend and overnight shift handling.
- Reduced manual intervention.
- CloudWatch execution logging.

## 📍 Project Configuration
- **Region:** AWS Asia Pacific (Mumbai)
- **Region Code:** `ap-south-1`
- **Language:** Python
- **SDK:** Boto3

## 🧪 Project Status
Core automation is implemented and tested. Automatic EC2 start execution has been verified. Automatic stop and weekend scenarios are pending validation.

## 🎯 Learning Outcomes
Hands-on experience with AWS EC2, Lambda, EventBridge Scheduler, IAM, CloudWatch, Python, and Boto3.

---
**Built to automate cloud resource management, minimize manual effort, and reduce unnecessary EC2 runtime.**
