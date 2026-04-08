# serverless-api-project

# ☁️ Serverless API using AWS Lambda & API Gateway

## 📌 Project Overview
This project demonstrates a simple serverless API using AWS Lambda and API Gateway.

The API returns a basic response message and showcases serverless architecture without managing servers.

---

## 🛠️ Technologies Used
- AWS Lambda
- API Gateway
- AWS SAM (Serverless Application Model)
- Python

---

## 📂 Project Structure
serverless-api-project/
├── lambda_function.py
├── requirements.txt
├── template.yaml
└── README.md

---

## ⚙️ Prerequisites
- AWS CLI configured
- AWS SAM CLI installed

---

## 🚀 Deployment Steps

#!/bin/bash
# ==============================
# Serverless AWS Lambda Deployment Script
# ==============================

# 1️⃣ Prerequisites check
echo "Checking prerequisites..."
command -v aws >/dev/null 2>&1 || { echo >&2 "AWS CLI not installed. Exiting."; exit 1; }
command -v serverless >/dev/null 2>&1 || { echo >&2 "Serverless Framework not installed. Exiting."; exit 1; }
command -v python3 >/dev/null 2>&1 || { echo >&2 "Python3 not installed. Exiting."; exit 1; }

echo "Prerequisites OK."

# 2️⃣ Configure AWS profile (if needed)
# aws configure

# 3️⃣ Install Python dependencies
if [ -f "requirements.txt" ]; then
    echo "Installing Python dependencies..."
    pip install -r requirements.txt -t .
fi

# 4️⃣ Build / Package
echo "Building the project..."
serverless package

# 5️⃣ Deploy to AWS
echo "Deploying to AWS..."
serverless deploy

# 6️⃣ Get deployed API endpoint
API_ENDPOINT=$(serverless info | grep ServiceEndpoint | awk '{print $2}')
echo "✅ Deployment complete!"
echo "API Gateway URL: $API_ENDPOINT"

# 7️⃣ Optional: test endpoint
read -p "Do you want to test the endpoint now? (y/n): " TEST
if [ "$TEST" == "y" ] || [ "$TEST" == "Y" ]; then
    echo "Testing endpoint..."
    curl $API_ENDPOINT
fi

# 8️⃣ Cleanup reminder
echo "To remove deployed resources later: serverless remove"


Follow prompts and deploy.

---

## 🌐 API Endpoint
After deployment, you will receive an API Gateway URL.

Example: https://xxxxx.execute-api.region.amazonaws.com/Prod/hello

---

## 🧠 Key Learnings
- Serverless architecture
- API Gateway integration
- Lambda function deployment
- Infrastructure as Code using SAM

---

## 👩‍💻 Author
Nargis Barvin
Cloud Engineer (AWS & Azure)

---

## 🌍 Future Improvements
- Add database (DynamoDB)
- Add authentication (JWT)
- Expand API endpoints