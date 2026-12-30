# ChatConnect: AWS ECS DevOps portfolio lab
A small real-time 1:1 chat app using Node.js, Socket.IO, PostgreSQL, Docker, GitHub Actions, Terraform, ECS Fargate, ECR, ALB, RDS and CloudWatch.

## Important scope and security
This is a **learning project**, not a production-ready WhatsApp clone. It lacks end-to-end encryption, abuse prevention, rate limiting, CSRF controls, account recovery, HTTPS, automated DB migrations, and extensive tests. The lab exposes the ALB over **HTTP** and runs ECS tasks in public subnets to avoid NAT gateway charges. **Do not enter real passwords, sensitive messages, or personal information.** For production use private ECS subnets, TLS/HTTPS with ACM and a domain, secure WebSocket CORS, multi-AZ database, backups, stronger testing, and a reviewed security architecture. Terraform state contains database credentials: secure the state and never commit it.

## 1. Requirements
AWS account with billing alerts, AWS CLI v2, Terraform >=1.6, Docker, Git, GitHub account, Node.js 22 optional. Region ap-south-1 (Mumbai). Commands below use Bash on Linux/WSL/Git Bash.

## 2. Run locally
```bash
cd chatconnect
docker compose up --build -d
docker compose ps
curl http://localhost:3000/health
```
Open http://localhost:3000 in two browser profiles, register two different users, refresh users, exchange messages.
```bash
docker compose logs -f app
docker compose down
```

## 3. GitHub setup
Create an **empty private GitHub repository** named `chatconnect` in the GitHub website, then:
```bash
git init
git add .
git commit -m "Initial ChatConnect application and DevOps pipeline"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/chatconnect.git
# Do NOT push yet: first create AWS infrastructure and set GitHub variable.
```

## 4. AWS login and Terraform
```bash
aws configure
aws sts get-caller-identity
cd terraform
terraform init
terraform fmt -recursive
terraform validate
terraform plan -var="github_owner=YOUR_GITHUB_USERNAME" -var="github_repo=chatconnect" -out=tfplan
```
**Bootstrap issue:** ECS initially points to an image named `bootstrap`, which must exist before ECS service can become healthy. First create ECR only:
```bash
terraform apply -target=aws_ecr_repository.app -var="github_owner=YOUR_GITHUB_USERNAME" -var="github_repo=chatconnect" -auto-approve
```
Build and push the initial image from project root:
```bash
cd ..
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
AWS_REGION=ap-south-1
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"
docker build -t chatconnect:bootstrap ./backend
docker tag chatconnect:bootstrap "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/chatconnect:bootstrap"
docker push "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/chatconnect:bootstrap"
cd terraform
terraform plan -var="github_owner=YOUR_GITHUB_USERNAME" -var="github_repo=chatconnect" -out=tfplan
terraform apply tfplan
terraform output
```
Provisioning RDS and ECS can take several minutes. If the ECS service cannot start, inspect CloudWatch and ECS events.

## 5. Configure GitHub Actions
In GitHub repo: Settings > Secrets and variables > Actions > Variables > New repository variable:
- Name: `AWS_ROLE_ARN`
- Value: output from `terraform output -raw github_role_arn`

Then push:
```bash
cd ..
git push -u origin main
```
GitHub Actions runs tests, builds and pushes image tagged with the commit SHA, registers a new ECS task definition and deploys it. Check Actions tab.

## 6. Test deployment and monitoring
```bash
cd terraform
terraform output -raw alb_url
aws ecs describe-services --cluster chatconnect --services chatconnect --region ap-south-1 --query 'services[0].events[:5]'
aws logs tail /ecs/chatconnect --follow --region ap-south-1
aws cloudwatch describe-alarms --alarm-names chatconnect-alb-5xx --region ap-south-1
```
Open ALB URL, register two test users in separate browsers, exchange messages. Change frontend heading in `backend/public/index.html`, then:
```bash
cd ..
git add .
git commit -m "Update ChatConnect UI"
git push
```
Watch GitHub Actions deploy the new version. Note: WebSocket connections can briefly disconnect during a rolling update; this demo uses Socket.IO's in-memory adapter and one ECS task. Multi-task deployments need a shared Socket.IO adapter (e.g. Redis) and suitable load balancer session behavior.

## 7. Tear down to avoid charges
```bash
cd terraform
terraform destroy -var="github_owner=YOUR_GITHUB_USERNAME" -var="github_repo=chatconnect"
```
If you pushed later image tags, ECR is configured with force_delete. Review the destroy plan carefully. Terraform state is local; back it up securely, never commit it. For team use, configure an encrypted S3 backend and locking before collaborative changes.

## Resume statement (only after completing it)
"Built and deployed a real-time chat application on AWS ECS Fargate using Terraform, Docker, ECR, RDS and ALB; automated image builds and deployments through GitHub Actions OIDC and implemented CloudWatch logging and 5xx monitoring."

## Architecture
Browser -> ALB (HTTP, lab only) -> ECS Fargate Node.js + Socket.IO -> RDS PostgreSQL (private subnets). GitHub Actions -> ECR -> ECS; Terraform -> AWS infrastructure; ECS -> CloudWatch Logs.
