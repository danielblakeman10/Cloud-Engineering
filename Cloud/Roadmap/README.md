# Cloud Engineering Roadmap

> Complete cloud engineering education path — from fundamentals to multi-cloud architecture and advanced infrastructure.

**Author:** Daniel Blakeman  
**Last Updated:** June 27, 2026  
**License:** MIT

---

## Table of Contents

- [Overview](#overview)
- [Phase 1: Cloud Fundamentals (Weeks 1-6)](#phase-1-cloud-fundamentals-weeks-16)
- [Phase 2: Core Services & Architecture (Weeks 7-16)](#phase-2-core-services--architecture-weeks-716)
- [Phase 3: Advanced Cloud & DevOps (Weeks 17-28)](#phase-3-advanced-cloud--devops-weeks-1728)
- [Phase 4: Specializations (Weeks 29-40)](#phase-4-specializations-weeks-2940)
- [Certifications](#certifications)
- [Tools & Platforms](#tools--platforms)
- [Hands-On Labs](#hands-on-labs)

---

## Overview

This roadmap takes you from cloud basics to advanced multi-cloud architecture, covering AWS, Azure, and GCP. Designed for engineers with sysadmin/DevOps experience who want to master cloud infrastructure, automation, and cloud-native development.

**Prerequisites:** Linux administration, networking fundamentals, basic scripting

---

## Phase 1: Cloud Fundamentals (Weeks 1-6)

### Week 1-2: Cloud Concepts & AWS Basics

| Topic | Resources | Goal |
|---|---|---|
| Cloud Models | IaaS, PaaS, SaaS, serverless | Understand service models |
| Deployment Models | Public, private, hybrid, multi-cloud | Design appropriate strategies |
| AWS Account Setup | AWS Free Tier, Console navigation | Create and navigate AWS |
| IAM Fundamentals | IAM users, groups, roles, policies | Identity and access management |
| EC2 & Compute | EC2 instances, AMIs, instance types | Provision compute resources |

### Week 3-4: AWS Core Services

| Topic | Tools | Practice |
|---|---|---|
| Networking (VPC) | VPC, Subnets, Route Tables, IGW | Build a multi-tier VPC |
| Storage | S3, EBS, EFS, Storage Gateway | Design storage strategies |
| Databases | RDS, DynamoDB, Aurora, Redshift | Deploy SQL and NoSQL |
| Networking | VPC Peering, Transit Gateway, Direct Connect | Multi-VPC networking |
| Monitoring | CloudWatch, CloudTrail, SNS, SQS | Alerting and logging |

### Week 5-6: Azure & GCP Fundamentals

| Topic | Platform | Practice |
|---|---|---|
| Azure Overview | Azure Portal, Resource Groups, ARM | Deploy VMs and VNets |
| Azure Core Services | VMs, VNet, Storage Accounts, AKS | Replicate AWS patterns |
| GCP Overview | Cloud Console, Projects, VPC Network | Deploy GCE and VPC |
| GCP Core Services | GCE, Cloud Storage, Cloud SQL | Cross-platform comparison |
| CLI Tools | AWS CLI, az, gcloud | Automate cloud operations |

---

## Phase 2: Core Services & Architecture (Weeks 7-16)

### Week 7-8: Advanced Networking & Security

| Topic | AWS | Azure | GCP |
|---|---|---|---|
| VPC/VNet/Network | VPC, NACLs, Security Groups | VNets, NSGs, UDRs | Cloud VPC, Firewall |
| Load Balancing | ALB, NLB, GWLB | ALB, ILB, AGW | CLB, ILB, CLB |
| DNS | Route 53, Private DNS | Azure DNS, Private DNS | Cloud DNS, Private zones |
| CDN | CloudFront, Global Accelerator | Front Door, CDN | Cloud CDN, Global LB |
| VPN/Express | VPN Gateway, Direct Connect | ExpressRoute, VPN Gateway | Cloud Interconnect |

### Week 9-10: Containerization & Kubernetes

| Topic | Tools | Practice |
|---|---|---|
| Docker Fundamentals | Docker, Docker Compose | Containerize applications |
| Container Orchestration | Kubernetes, k8s, Helm | Deploy multi-container apps |
| AWS EKS | EKS, Fargate, ECS | Managed Kubernetes on AWS |
| Azure AKS | AKS, Container Apps | Managed Kubernetes on Azure |
| GCP GKE | GKE, Cloud Run | Managed Kubernetes on GCP |

### Week 11-12: Infrastructure as Code

| Topic | Tools | Practice |
|---|---|---|
| Terraform | Terraform, providers, modules | Provision cloud resources |
| CloudFormation | AWS CFN, CloudFormation | Native AWS IaC |
| Bicep/ARM | Bicep, ARM templates | Native Azure IaC |
| Pulumi | Pulumi, TypeScript/Python | Code-based IaC |
| Terragrunt | Terragrunt, Atlantis | Multi-env infrastructure |

### Week 13-14: CI/CD & GitOps

| Topic | Tools | Practice |
|---|---|---|
| GitHub Actions | Actions, workflows, runners | Cloud deployment pipelines |
| Jenkins/Jenkins X | Jenkins, pipelines, plugins | On-prem CI/CD |
| ArgoCD | ArgoCD, Kustomize | GitOps for Kubernetes |
| Flux | Flux, Helm charts | GitOps for Kubernetes |
| Atlantis | Atlantis, Terraform Cloud | PR-driven IaC workflows |

### Week 15-16: Serverless & Microservices

| Topic | Tools | Practice |
|---|---|---|
| AWS Serverless | Lambda, API Gateway, Step Functions | Event-driven architectures |
| Azure Serverless | Functions, Logic Apps, Event Grid | Serverless workflows |
| GCP Serverless | Cloud Functions, Cloud Run, Cloud Tasks | Serverless computing |
| Service Mesh | Istio, Linkerd, Consul | Microservices communication |
| API Gateways | API Gateway, Kong, Apigee | API management |

---

## Phase 3: Advanced Cloud & DevOps (Weeks 17-28)

### Week 17-18: Cloud-Native Development

| Topic | Focus | Practice |
|---|---|---|
| 12-Factor App | Design cloud-native applications | Refactor monolith to microservices |
| Event-Driven | Kafka, SQS, Pub/Sub | Event sourcing patterns |
| Message Queues | RabbitMQ, SQS, Event Hubs | Async communication |
| Caching | ElastiCache, Redis, Memcached | Performance optimization |
| Databases | Spanner, CosmosDB, BigQuery | Distributed databases |

### Week 19-20: Observability & Monitoring

| Topic | Tools | Practice |
|---|---|---|
| Metrics | Prometheus, Grafana, CloudWatch | System and app metrics |
| Logging | ELK, Loki, Splunk, CloudWatch Logs | Centralized logging |
| Tracing | Jaeger, X-Ray, OpenTelemetry | Distributed tracing |
| Alerting | PagerDuty, Slack, SNS | Alert management |
| SLOs/SLAs | OpenTelemetry, Grafana | SRE practices |

### Week 21-22: Multi-Cloud & Hybrid

| Topic | Focus | Practice |
|---|---|---|
| Multi-Cloud Strategy | AWS + Azure + GCP | Cross-cloud architecture |
| Hybrid Cloud | On-prem to cloud migration | Hybrid networking |
| Cloud Migration | Lift-and-shift, re-platform, refactor | Migration patterns |
| Cost Optimization | Reserved instances, spot pricing | Cloud cost management |
| Compliance | SOC 2, ISO 27001, HIPAA | Cloud compliance frameworks |

### Week 23-24: Disaster Recovery & High Availability

| Topic | Focus | Practice |
|---|---|---|
| Backup Strategies | AWS Backup, Azure Backup, GCP Backup | Automated backup workflows |
| DR Patterns | Pilot Light, Warm Standby, Active-Active | Multi-region DR |
| Failover Design | Route 53 failover, Global LB | Automatic failover |
| Chaos Engineering | Chaos Monkey, Gremlin, Litmus | Resilience testing |
| Business Continuity | DR planning, RTO/RPO | BC/DR documentation |

### Week 25-28: Advanced Kubernetes & Cloud Infrastructure

| Topic | Tools | Practice |
|---|---|---|
| Advanced K8s | Operators, CRDs, admission controllers | Custom Kubernetes extensions |
| GitOps at Scale | ArgoCD, Flux, Crossplane | Enterprise GitOps |
| Service Mesh | Istio, Linkerd, Consul | Traffic management and security |
| Network Policies | Cilium, Calico, Weave | Kubernetes network security |
| Stateful Apps | StatefulSets, PV/PVC, database operators | Stateful workloads on K8s |

---

## Phase 4: Specializations (Weeks 29-40)

### Choose 2-3 Paths

#### Path A: Multi-Cloud Architecture

| Topic | Focus | Cert Focus |
|---|---|---|
| AWS Expert | VPC, EKS, Lambda, Step Functions | AWS Professional Specialty |
| Azure Expert | AKS, Functions, Service Fabric | AZ-400, DP-300 |
| GCP Expert | GKE, Cloud Functions, Spanner | Professional Cloud Architect |
| Cross-Cloud | Terraform, Crossplane, Backstage | Multi-cloud certifications |
| Cloud Agnostic | Helm, ArgoCD, Cilium | CNCF certifications |

#### Path B: Cloud Security

| Topic | Focus | Cert Focus |
|---|---|---|
| AWS Security | IAM, GuardDuty, Security Hub, KMS | AWS Security Specialty |
| Azure Security | Defender, Key Vault, Policy, Sentinel | SC-200, AZ-500 |
| GCP Security | Security Command Center, IAM | Professional Security Engineer |
| Identity | SSO, SCIM, Okta, PingFederate | CISSP, CCSP |
| DevSecOps | SAST/DAST, OPA, Trivy | DevSecOps Professional |

#### Path C: DevOps & SRE

| Topic | Focus | Cert Focus |
|---|---|---|
| CI/CD | GitHub Actions, Jenkins, GitLab CI | Certified DevOps Engineer |
| Infrastructure as Code | Terraform, Pulumi, Crossplane | Terraform Associate |
| Observability | Prometheus, Grafana, Datadog | CNCF Cloud Native Associate |
| SRE Practices | SLOs, error budgets, blameless postmortems | SRE certifications |
| Platform Engineering | Internal Developer Platforms, Backstage | Platform engineering certs |

#### Path D: Cloud-Native Development

| Topic | Focus | Cert Focus |
|---|---|---|
| Microservices | Spring Boot, Go, Node.js, FastAPI | Microservice architecture |
| Event-Driven | Kafka, NATS, RabbitMQ | Event-driven design |
| Containers | Docker, Buildpacks, Kaniko | Container certifications |
| Serverless | Lambda, Functions, Cloud Run | Serverless architecture |
| API Design | REST, GraphQL, gRPC | API design certifications |

---

## Certifications

### Entry Level (0-2 years)

| Cert | Prerequisites | Cost | Focus |
|---|---|---|---|
| **AWS Cloud Practitioner** | None | $100 | Cloud fundamentals |
| **Azure Fundamentals (AZ-900)** | None | $99 | Azure fundamentals |
| **GCP Cloud Digital Leader** | None | $200 | GCP fundamentals |
| **CompTIA Cloud+** | None | $387 | Multi-cloud fundamentals |
| **HashiCorp Terraform Associate** | None | $70 | Infrastructure as Code |

### Intermediate (2-5 years)

| Cert | Prerequisites | Cost | Focus |
|---|---|---|---|
| **AWS Solutions Architect Associate** | None | $150 | Cloud architecture |
| **Azure Administrator (AZ-104)** | AZ-900 recommended | $165 | Azure administration |
| **GCP Associate Cloud Engineer** | None | $125 | GCP administration |
| **CKA** (Certified Kubernetes Admin) | None | $399 | Kubernetes administration |
| **CCNA/CCNP Cloud** | Network+ or CCNA | $300-1200 | Cloud networking |

### Advanced (5+ years)

| Cert | Prerequisites | Cost | Focus |
|---|---|---|---|
| **AWS Solutions Architect Professional** | SAA recommended | $300 | Advanced architecture |
| **AWS Security Specialty** | SAP recommended | $300 | AWS security architecture |
| **Azure Solutions Architect Expert** | AZ-104 + AZ-204 recommended | $165 | Azure architecture |
| **GCP Professional Cloud Architect** | Experience recommended | $200 | GCP architecture |
| **CKS** (Certified Kubernetes Security) | CKA required | $399 | Kubernetes security |

---

## Tools & Platforms

### Essential Toolkit

| Category | Tools |
|---|---|
| **Cloud Providers** | AWS, Azure, GCP, Oracle Cloud |
| **IaC** | Terraform, Pulumi, Crossplane, cdk |
| **Containers** | Docker, Kubernetes, Helm, Kustomize |
| **CI/CD** | GitHub Actions, Jenkins, GitLab CI, ArgoCD |
| **Monitoring** | Prometheus, Grafana, Datadog, New Relic |
| **Logging** | ELK Stack, Loki, Splunk, CloudWatch |
| **Security** | Trivy, OPA, Snyk, Falco |
| **Networking** | Cilium, Linkerd, Kong, Envoy |
| **Databases** | RDS, Cloud SQL, Aurora, CosmosDB, Spanner |
| **Observability** | OpenTelemetry, Jaeger, X-Ray, Zipkin |

### Practice Platforms

| Platform | Focus | Cost |
|---|---|---|
| **AWS Free Tier** | AWS services practice | Free tier |
| **Azure Free Account** | Azure services practice | $200 credit + free services |
| **GCP Free Tier** | GCP services practice | $300 credit |
| **Qwiklabs** | Guided cloud labs | Free + Paid |
| **A Cloud Guru** | Cloud training platform | Paid |
| **Katacoda** | Interactive cloud labs | Free + Paid |
| **Play with Docker/K8s** | Hands-on container labs | **Free** |

---

## Hands-On Labs

### Home Lab Setup

```
┌─────────────────────────────────────────────┐
│        Cloud Engineering Lab                 │
│                                              │
│  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Dev Work-   │  │  LocalStack          │  │
│  │  station     │  │  (Local AWS)         │  │
│  └──────────────┘  └──────────────────────┘  │
│                                              │
│  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Docker/     │  │  Kind/k3s            │  │
│  │  Podman      │  │  (Local K8s)         │  │
│  └──────────────┘  └──────────────────────┘  │
│                                              │
│  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Terraform   │  │  GitHub Actions      │  │
│  │  (IaC)       │  │  (CI/CD)             │  │
│  └──────────────┘  └──────────────────────┘  │
│                                              │
│  Cloud Free Tiers + LocalStack + k3s         │
└─────────────────────────────────────────────┘
```

### Weekly Practice Schedule

| Day | Activity | Time |
|---|---|---|
| Monday | Read cloud architecture blog/paper | 30 min |
| Tuesday | Build something in cloud (free tier) | 60 min |
| Wednesday | IaC practice (Terraform/Helm) | 45 min |
| Thursday | CI/CD pipeline build/improve | 60 min |
| Friday | Write documentation or blog post | 30 min |
| Weekend | Large project or certification study | 3-4 hrs |

---

## Building Your Portfolio

### What to Build

1. **Multi-Cloud Infrastructure** — Same app deployed across AWS, Azure, GCP
2. **IaC Repos** — Terraform modules for common cloud patterns
3. **Kubernetes Deployments** — Production-grade Helm charts and Kustomize overlays
4. **CI/CD Pipelines** — GitHub Actions workflows for cloud deployments
5. **Observability Dashboards** — Prometheus/Grafana for cloud infrastructure
6. **Blog/Articles** — Architecture decisions, tool comparisons, lessons learned

### Pro Tips

- Build in the cloud free tier — don't just read, actually deploy
- Document architecture decisions — write ADRs for every major design choice
- Participate in open-source cloud projects (Terraform, Kubernetes, ArgoCD)
- Practice cost optimization — it's a real enterprise skill
- Learn all three major clouds — multi-cloud engineers are in high demand
- Your DevSecOps background gives you an edge — lean into security in cloud

---

*Built by Daniel Blakeman — DevSecOps, Platform Engineering, AI Infrastructure.*
