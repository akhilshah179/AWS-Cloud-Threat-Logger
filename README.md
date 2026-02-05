# AWS Cloud Threat Logger

A cloud security tool that detects, logs, and analyzes potential threats in AWS environments using real-time monitoring and alerting.

---

## 🚀 Overview

AWS Cloud Threat Logger is designed to enhance cloud security by monitoring AWS account activity and identifying suspicious or potentially malicious actions.  
It processes AWS CloudTrail logs to provide visibility into API-level events and helps security teams respond to threats proactively.

The project follows a **serverless architecture**, making it scalable, cost-efficient, and easy to deploy.

---

## 🧠 Key Features

- 📥 Ingests AWS CloudTrail logs from S3  
- 🔍 Analyzes AWS API activity for suspicious behavior  
- 📝 Logs detected threats for investigation  
- ⚡ Serverless processing using AWS Lambda  
- ☁️ Improves AWS security visibility  

---

## 🏗️ Architecture Overview

1. AWS CloudTrail captures API activity  
2. Logs are stored in an S3 bucket  
3. AWS Lambda function is triggered  
4. Events are analyzed for potential threats  
5. Suspicious activity is logged and reported  

---

## 🛠️ Prerequisites

- AWS Account  
- AWS CloudTrail enabled  
- S3 bucket for log storage  
- AWS Lambda  
- IAM roles with required permissions  
- Python 3.x  
- AWS CLI configured  

---

## ⚙️ Setup Instructions

1. **Enable CloudTrail**
   - Configure CloudTrail to log API activity to an S3 bucket

2. **Configure Lambda**
   - Update S3 bucket name and CloudTrail log paths in the Lambda code

3. **Deploy Lambda Function**
   - Upload `lambda_function.py` to AWS Lambda
   - Set S3 as the trigger source

4. **Test the System**
   - Generate AWS API events
   - Verify that suspicious activity is detected and logged

---

## 📁 Project Structure

