# AWS Cloud Resume Architecture

A security-first, cost-governed static resume architecture hosted on Amazon Web Services (AWS) at **$0.00/month** on the AWS Free Tier.

## Live Demo & Security Verification
* **Live CloudFront HTTPS URL:** https://d3uz2ujh4xh8gf.cloudfront.net
* **Direct S3 Object URL (Expected `403 AccessDenied`):** https://gomin-cloud-resume-2027.s3.us-east-2.amazonaws.com/index.html

## Architecture Diagram

![AWS Cloud Resume Architecture](./architecture-diagram.png)

## Key Security & FinOps Decisions
* **Account Hardening (IAM):** Secured the AWS Root account with Multi-Factor Authentication (MFA) and performed all daily administration through a non-root IAM Admin user with **zero long-lived Access Keys**.
* **Cost Guardrails (FinOps):** Configured an AWS Budgets Zero-Spend monthly alert ($0.01 threshold) and deliberately kept paid add-ons such as AWS WAF disabled to stay strictly at $0.00.
* **Private Amazon S3 Origin:** Uploaded `index.html` into a private S3 bucket (`gomin-cloud-resume-2027`, `us-east-2`) with **Block all public access: ON** and **S3 Static Website Hosting disabled** (eliminating unencrypted HTTP and public bucket exposure).
* **Global HTTPS Delivery (CloudFront + OAC):** Placed Amazon CloudFront in front of the private bucket using **Origin Access Control (OAC)** paired with a scoped **S3 Bucket Policy** allowing `s3:GetObject` exclusively from this CloudFront distribution ARN.
* **HTTPS Enforcement & Root Resolution:** Configured Viewer Protocol Policy to **Redirect HTTP to HTTPS** and set `index.html` as the **Default Root Object**.

## Real-World Troubleshooting Note
After updating `index.html` in Amazon S3, the live CloudFront URL continued serving the cached version from AWS Edge Locations. Executed a CloudFront Cache Invalidation (`/*`) to purge stale edge caches globally and verified the updated HTML over HTTPS in Incognito.

## Deployment & Verification Proofs

### 1. Account Cost Guardrail (AWS Budgets)
![AWS Zero-Spend Budget Guardrail](./01-iam-billing-guardrail.png)

### 2. Private S3 Bucket & Direct Access Blocked (`AccessDenied`)
![Private S3 Block Public Access](./02-private-s3-bucket.png)
![Direct S3 AccessDenied Verification](./02b-s3-access-denied.png)

### 3. CloudFront Distribution & Origin Access Control (OAC)
![CloudFront Origins and OAC](./03-cloudfront-oac.png)

### 4. Live HTTPS Resume Served via CloudFront
![Live HTTPS Resume](./03b-live-https-resume.png)
