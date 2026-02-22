# 🚀 AWS Cloud Deployment Guide

This project has been architected and containerized to be seamlessly deployed onto Amazon Web Services (AWS) using modern container orchestration practices.

We strongly leverage AWS services for scalability, AI integration, and database hosting.

## 🏗️ AWS Cloud Architecture

Here's the recommended AWS mapping for this project:

1. **Frontend (React/Vite)**: 
   - **Option A**: AWS ECS (Elastic Container Service) using AWS Fargate (via the provided Dockerfile).
   - **Option B (Cheaper)**: Amazon S3 (Static Hosting) + CloudFront distribution.
2. **Backend (Node.js/Express)**: 
   - AWS App Runner or AWS ECS on Fargate. Both run the backend `Dockerfile` natively and route `/api` traffic seamlessly.
3. **Database (MySQL)**: 
   - **Amazon RDS for MySQL** (Free Tier available). This securely manages your tabular analysis data outside of standard containers.
4. **AI Models (Optional/Added)**: 
   - By default, it uses Google Gemini, but you can securely transition your AI inferences to **Amazon Bedrock** (e.g. Anthropic Claude 3) by supplying AWS IAM keys!

---

## 🛠️ Step 1: Push Containers to AWS ECR
You’ll need to store your Docker images securely inside an AWS Elastic Container Registry (ECR).

1. Open the [AWS ECR Console](https://console.aws.amazon.com/ecr).
2. Create two private repositories: `impact-analyzer-frontend` and `impact-analyzer-backend`.
3. Use the supplied push commands in your terminal to build and upload:
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin YOUR_AWS_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com

# Build & Push Backend
cd backend
docker build -t impact-analyzer-backend .
docker tag impact-analyzer-backend:latest YOUR_AWS_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/impact-analyzer-backend:latest
docker push YOUR_AWS_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/impact-analyzer-backend:latest
cd ..

# Build & Push Frontend
docker build -t impact-analyzer-frontend .
docker tag impact-analyzer-frontend:latest YOUR_AWS_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/impact-analyzer-frontend:latest
docker push YOUR_AWS_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/impact-analyzer-frontend:latest
```

## 🛠️ Step 2: Set up Amazon RDS (MySQL)
Your local database won't exist in the cloud. You must spin up an RDS instance.
1. Go to **AWS RDS Console** > **Create database**.
2. Select **MySQL** (Version 8.0+).
3. Choose **Free tier** (if available).
4. Note your Master Username (`admin` or `root`) and Master Password.
5. In the final step, ensure **Public Access** is disabled, but allow inbound traffic on port `3306` from your ECS Security Group.
6. Copy the **Endpoint URL** provided once the database initializes. This becomes your `DB_HOST` `.env` variable.

## 🛠️ Step 3: Deploy Backend on AWS App Runner (Fastest)
App Runner automatically pulls your Docker image and hosts it with an SSL certificate.
1. Go to **AWS App Runner** > **Create an App Runner service**.
2. Source: **Amazon ECR** -> select your `impact-analyzer-backend` image.
3. Configure the **Environment Variables**:
   * `DB_HOST` = `<Your Amazon RDS Endpoint URL>`
   * `DB_USER` = `<Your RDS Username>`
   * `DB_PASSWORD` = `<Your RDS Password>`
   * `DB_NAME` = `impact_analyzer`
   * `GEMINI_API_KEY` = `<Your Key>`
   * `PORT` = `5000`
4. Set the container port to `5000`. Deploy service.

## 🛠️ Step 4: Deploy Frontend
Repeat Step 3 for the Frontend repository inside App Runner using port `80`. 
Alternatively, use AWS Amplify. Connect your Github Repo directly to **AWS Amplify Console**, tell it to build `npm run build`, and map the outbound API routes.

---

### Local Testing with AWS Services! 🔌
Before deploying, you can test everything locally using Docker Compose, wrapping the frontend, backend, and database in simulated cloud networks.

```bash
docker-compose up --build
```
Open `http://localhost`, which will trigger the Nginx AWS-style routing!
