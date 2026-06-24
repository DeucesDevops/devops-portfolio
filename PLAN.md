# DevOps Portfolio Master Plan

Owner: Bernard Boateng  
GitHub: `DeucesDevops`  
Purpose: Build a serious GitHub portfolio that demonstrates DevOps, DevSecOps, platform engineering, serverless architecture, MLOps, and disaster recovery through connected real-world projects.

## Guiding Principle

Each project should be strong enough to stand alone, but the full portfolio should read like one professional engineering journey.

The final narrative:

> I built a production-style e-commerce platform, secured it, automated deployment, created a developer platform around it, added serverless workflows, added ML predictions, and designed disaster recovery.

## Recommended Build Order

1. Enterprise Cloud-Native DevSecOps Platform
2. Internal Developer Platform with Backstage
3. Serverless Event-Driven Order Processing
4. MLOps Customer Churn Prediction Platform
5. Multi-Cloud Disaster Recovery Platform

## Repository Strategy

Use one umbrella portfolio repository plus five separate project repositories.

The umbrella repo explains the full journey and links to each project. Each project repo contains its own application code, infrastructure, CI/CD, documentation, screenshots, and lessons learned.

## Project 1: Enterprise Cloud-Native DevSecOps Platform

Repository: `enterprise-devsecops-eks-platform`

Business app: mini e-commerce platform.

Services:

- Frontend
- User service
- Product service
- Order service
- Mock payment service
- Notification service

Skills demonstrated:

- Microservices architecture
- Docker and Docker Compose
- CI with GitHub Actions
- Security scanning with Trivy, Checkov, Dependabot, and later SonarQube
- Infrastructure as Code with Terraform
- Kubernetes deployment on Amazon EKS
- Helm packaging
- GitOps with Argo CD
- Monitoring with Prometheus, Grafana, Loki, and Alertmanager

Phases:

### Phase 1: Local Application Foundation

Deliverables:

- Service folder structure
- Local Docker Compose
- Health endpoints for every service
- Basic service-to-service flow
- Local README with run instructions
- First GitHub Actions workflow

Acceptance criteria:

- A developer can clone the repo and understand the architecture.
- All services expose `/health`.
- Docker Compose can build the local system.
- CI validates the repository on pull requests.

### Phase 2: Container and CI/CD Maturity

Deliverables:

- Production-ready Dockerfiles
- Image tagging strategy
- GitHub Actions pipeline for test, build, and scan
- Dependency scanning
- Container vulnerability scanning
- Markdown release checklist

Acceptance criteria:

- Every service has a reproducible container image.
- CI fails on broken tests or high-risk security findings.
- The README explains how image promotion works.

### Phase 3: AWS Infrastructure with Terraform

Deliverables:

- VPC
- EKS cluster
- RDS PostgreSQL
- ECR repositories
- IAM roles and policies
- ALB ingress dependencies
- Terraform remote-state notes

Acceptance criteria:

- Terraform plan is documented.
- Infrastructure modules are reusable.
- Secrets are not committed.

### Phase 4: Kubernetes and Helm

Deliverables:

- Kubernetes manifests or Helm chart
- Service deployments
- ConfigMaps
- Secrets strategy
- Ingress
- Horizontal Pod Autoscaler

Acceptance criteria:

- Services run in Kubernetes.
- Kubernetes manifests are environment-aware.
- The deployment approach is documented.

### Phase 5: GitOps

Deliverables:

- Argo CD app definitions
- Environment directories
- Deployment promotion process
- Rollback documentation

Acceptance criteria:

- Argo CD can reconcile the desired state.
- Deployment changes are made through Git.

### Phase 6: Observability and Incident Readiness

Deliverables:

- Prometheus metrics
- Grafana dashboards
- Loki logs
- Alertmanager alert examples
- Runbooks

Acceptance criteria:

- Basic service health and latency can be observed.
- A failure scenario is documented and recoverable.

## Project 2: Internal Developer Platform

Repository: `internal-developer-platform-backstage`

Business app: Backstage developer portal for the e-commerce platform.

Core capabilities:

- Service catalog
- Golden path templates
- GitHub integration
- Documentation portal
- Links to Argo CD, Grafana, logs, and runbooks

Templates:

- Node.js API template
- Spring Boot API template
- Python FastAPI template
- React frontend template
- Terraform S3 template
- Terraform RDS template

Acceptance criteria:

- A developer can create a new service from a template.
- The generated service includes Dockerfile, CI, Helm chart, and README.
- Project 1 services are registered in the Backstage catalog.

## Project 3: Serverless Event-Driven Platform

Repository: `serverless-event-driven-orders`

Business app: serverless order-processing system.

Flow:

Customer creates order -> API Gateway -> Lambda -> DynamoDB -> EventBridge -> SQS -> Step Functions -> SNS notification.

Acceptance criteria:

- `/orders` accepts an order request.
- Events are published and processed asynchronously.
- Failed jobs go to a dead-letter queue.
- CloudWatch alarms and dashboards exist.

## Project 4: MLOps Platform

Repository: `mlops-churn-prediction-platform`

Business app: customer churn prediction platform.

Core components:

- Public churn dataset
- S3 data storage
- Scikit-learn training
- MLflow experiment tracking
- MLflow Model Registry
- FastAPI prediction service
- Docker
- EKS deployment
- Airflow retraining pipeline
- Drift reporting

Acceptance criteria:

- A model can be trained and registered.
- The prediction API serves the registered model.
- Monitoring and retraining are documented.

## Project 5: Multi-Cloud Disaster Recovery Platform

Repository: `multi-cloud-disaster-recovery-platform`

Business app: simple customer/order management app.

Primary:

- AWS ECS or EKS
- PostgreSQL

Standby:

- Azure Container Apps
- Azure Database for PostgreSQL

Acceptance criteria:

- Backup and restore are demonstrated.
- DNS failover runbook exists.
- RTO and RPO are documented.
- Recovery proof is captured with screenshots/logs.

## Documentation Standard

Each project must include:

- `README.md`
- `PROJECT_PLAN.md`
- `ARCHITECTURE.md`
- `TASKS.md`
- `docs/`
- `diagrams/`
- `screenshots/`
- `.github/workflows/`

Each README should explain:

- What the project does
- Why it exists
- Architecture
- Tools used
- How to run locally
- How to deploy
- What was learned
- Screenshots or diagrams

## Definition of Done

A phase is done only when:

- Code exists.
- Documentation exists.
- Commands are provided.
- The tradeoffs are explained.
- Screenshots or command output are captured where relevant.
- The next phase is clearly defined.

