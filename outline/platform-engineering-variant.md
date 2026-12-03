# Platform Engineering Course Outline (Variant)

> Exploratory variant of [`platform-engineering.md`](platform-engineering.md) with longer middle modules (2, 6, 6, 6 and 2 weeks), Site Reliability Engineering taught with containers in Module 4, and Solutions Architecture in Module 5. Not an agreed plan: no decision records back it.

## Overview

| Module | Name | Weeks | Lessons | Coaching |
| ------ | ---- | ----- | ------- | -------- |
| 1 | Cloud Computing Foundations | 2 | 4 | 2 |
| 2 | Building Cloud Infrastructure with AI | 6 | 12 | 6 |
| 3 | DevSecOps, CI/CD and AI Operations | 6 | 12 | 6 |
| 4 | Container Orchestration and Site Reliability Engineering | 6 | 12 | 6 |
| 5 | Solutions Architecture and Capstone | 2 | 4 | 2 |
| | **Total** | **22** | **44** | **22** |

Each week has two taught lessons followed by a coaching session. Coaching sessions are hands-on group work: teams collaborate through Git (branches, pull requests and reviews) and build the module assignment step by step. Teams scope their capstone at the end of Module 4 and build it on the services from that module; Module 5's coaching sessions are the capstone review and presentation.

## Module 1 - Cloud Computing Foundations (2 weeks)

### Week 1

Sets up the foundations: why organisations move to the cloud, and working on the Linux command line with the networking concepts every cloud engineer relies on. Teams set up the shared Git workflow they will use for the rest of the course.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 1.1 | Introduction to Cloud Computing | Explains why organisations move from on-premise to cloud, covering virtualisation, service and deployment models (IaaS, PaaS, SaaS), the shared responsibility model and AWS Regions and Availability Zones. |
| 1.2 | Linux and Networking Essentials | Builds working confidence on the Linux command line (file system, permissions, processes, services with systemctl) and covers IP addressing, CIDR, ports, DNS, HTTP, TLS and SSH, tested with cURL and dig. |
| 1.3 | Coaching: Team Git Workflow | Groups set up a shared team repository and practise branching, pull requests, code review and resolving merge conflicts while working through Linux and networking exercises. |

### Week 2

Moves into AWS: securing accounts with IAM and least privilege, then designing a VPC and launching an EC2 web server into it for the first module assignment.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 1.4 | Cloud Security and Identity | Introduces security basics through the CIA triad, encryption and hashing, then applies least privilege with AWS IAM users, groups, roles, policies and MFA. |
| 1.5 | Cloud Networking and Compute | Designs a VPC with public and private subnets, route tables, gateways, security groups and NACLs, then launches EC2 instances (AMIs, key pairs, user data, EBS) into it. |
| 1.6 | Coaching: Module 1 Assignment | Groups deploy a web server into their own VPC with least-privilege IAM access, and document the architecture and decisions in their team repository. |

## Module 2 - Building Cloud Infrastructure with AI (6 weeks)

### Week 3

Starts designing for resilience and cost, then introduces Infrastructure as Code so all later infrastructure is built, reviewed and versioned as code.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.1 | Cloud Architecture and Resilience | Applies the AWS Well-Architected Framework, high availability and disaster recovery basics (multi-AZ, RTO and RPO) and AWS pricing, budgets and cost-aware tagging. |
| 2.2 | Infrastructure as Code | Introduces Infrastructure as Code with Terraform: providers, resources, data sources, the init, plan, apply and destroy workflow, variables and outputs. |
| 2.3 | Coaching: Infrastructure as Code in Teams | Groups rebuild their Module 1 VPC and web server in Terraform in a shared repository, with plans reviewed on every pull request. |

### Week 4

Makes infrastructure code safe to share and reuse, then builds a highly available web tier with it.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.4 | Infrastructure State and Modules | Manages Terraform state with remote S3 backends and locking, imports existing resources, and writes reusable modules with inputs, outputs and versions from the Terraform Registry. |
| 2.5 | Load Balancing and Auto Scaling | Builds a highly available web tier in Terraform with an Application Load Balancer, an Auto Scaling group across AZs, HTTPS through Route 53 and ACM, and least-privilege IAM roles and instance profiles. |
| 2.6 | Coaching: Module 2 Assignment Kickoff | Groups move to shared remote state, split their infrastructure into modules, and add a load-balanced, auto-scaled web tier. |

### Week 5

Introduces generative AI for engineers, then puts AI coding agents to work writing and refactoring infrastructure code under team conventions.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.7 | Generative AI for Engineers | Explains how large language models work (tokens, context windows, model choice, cost, hallucination), writes effective prompts with the right context, and calls a model from Python through Amazon Bedrock with structured output. |
| 2.8 | AI-Assisted Infrastructure Coding | Uses an AI coding agent guided by AGENTS.md files and reusable skills to write, explain and refactor Terraform, checking its work with plan, validation and code review. |
| 2.9 | Coaching: AI-Assisted Infrastructure | Groups write their team's agent instructions and use an AI coding agent to extend and refactor their modules, reviewing every change by pull request. |

### Week 6

Adds the storage and data layer as code, with credentials kept out of code.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.10 | Storage and Content Delivery | Compares S3, EBS and EFS, secures and versions S3 buckets with lifecycle rules, and serves static content through CloudFront. |
| 2.11 | Databases and Secrets | Provisions RDS with Multi-AZ and backups and DynamoDB with Terraform, and keeps credentials in Secrets Manager with rotation and configuration in Parameter Store. |
| 2.12 | Coaching: Data Layer | Groups use their AI coding agent to add static content delivery, a managed database and stored secrets to their application. |

### Week 7

Goes serverless and event-driven, then connects AI agents to real tools and data through the Model Context Protocol.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.13 | Serverless and Event-Driven Architecture | Deploys AWS Lambda functions with Terraform behind API Gateway, and decouples services with SQS, SNS and EventBridge. |
| 2.14 | Model Context Protocol | Connects agents to tools and data (cloud docs, GitHub, the Terraform Registry) through MCP servers, and builds a small custom MCP server. |
| 2.15 | Coaching: Serverless Tools for Agents | Groups build a serverless API for their application and expose an operations task as a tool an AI agent can call. |

### Week 8

Builds AI agents from scratch and makes them safe to run, then closes the module by deploying a team agent on AWS.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.16 | Building AI Agents | Builds an agent in Python on Amazon Bedrock with an agent SDK (the agent loop, tools, memory), adds retrieval over runbooks with Bedrock Knowledge Bases, and compares workflow patterns with human-in-the-loop steps. |
| 2.17 | Agent Guardrails and Evaluation | Defends against prompt injection and over-reach with least-privilege tools, Bedrock Guardrails and human approval, and checks agent quality with simple evaluation sets and tracing. |
| 2.18 | Coaching: Module 2 Assignment | Groups deploy an agent that automates a platform task (such as reviewing Terraform plans or answering runbook questions) on Lambda with Terraform, and present a cost and architecture review. |

## Module 3 - DevSecOps, CI/CD and AI Operations (6 weeks)

### Week 9

Introduces DevOps and DevSecOps culture, then automates testing of code and infrastructure on every pull request.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.1 | Introduction to DevOps and DevSecOps | Traces the path from the SDLC and Agile to DevOps and DevSecOps, covering shift-left security, trunk-based development, branch protection and the DORA metrics. |
| 3.2 | Continuous Integration | Builds GitHub Actions workflows (triggers, jobs, runners, matrices, caching and artifacts) that lint, test and validate code and Terraform on every pull request. |
| 3.3 | Coaching: Team CI Pipeline | Groups add branch protection rules and a CI workflow to their team repository so every pull request is linted, tested and validated before merge. |

### Week 10

Delivers infrastructure to AWS without stored keys, and packages applications as container images.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.4 | Continuous Delivery | Deploys Terraform from GitHub Actions using OIDC roles instead of access keys, with plan on pull request, apply on merge, environments, approval gates and reusable workflows. |
| 3.5 | Containerisation | Builds and runs container images with Dockerfiles, multi-stage builds and Docker Compose, and pushes them to Amazon ECR from GitHub Actions. |
| 3.6 | Coaching: Module 3 Assignment Kickoff | Groups containerise an application and build a pipeline that pushes its image to ECR and deploys their infrastructure through OIDC with an approval gate. |

### Week 11

Secures the software supply chain by scanning code, dependencies, secrets, infrastructure and images inside the pipeline.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.7 | Code, Dependency and Secret Scanning | Adds static analysis with CodeQL, dependency scanning with Snyk and Dependabot, and secret scanning to the pipeline, and decides which findings should fail a build. |
| 3.8 | Infrastructure and Container Security | Scans Terraform with Checkov and container images with Trivy and ECR scanning, then generates SBOMs and signs images to secure the supply chain. |
| 3.9 | Coaching: Securing the Pipeline | Groups add code, dependency, secret, Terraform and image scanning to their pipeline, fix the findings, and agree which ones block a merge. |

### Week 12

Enforces guardrails as policy as code and protects applications at the edge.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.10 | Policy as Code and Compliance | Enforces organisational rules by testing Terraform plans with OPA and Conftest in the pipeline, and checks deployed resources with AWS Config rules and conformance packs. |
| 3.11 | Web Application Protection | Shields applications with AWS WAF managed and custom rules, rate limiting and bot control in front of CloudFront and load balancers, and covers DDoS protection with AWS Shield. |
| 3.12 | Coaching: Guardrails at the Edge | Groups add policy checks to their pipeline and put a web application firewall in front of their application, testing it against common attacks. |

### Week 13

Detects threats across the account and learns to watch running systems through metrics, logs and alarms.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.13 | Threat Detection and Response | Audits account activity with CloudTrail, enables GuardDuty, Inspector and Security Hub, and routes their findings through EventBridge to the team. |
| 3.14 | Observability and Cloud Monitoring | Explains metrics, logs and traces, the four golden signals and the RED and USE methods, then builds CloudWatch metrics, log queries, alarms and dashboards in Terraform. |
| 3.15 | Coaching: Detection and Monitoring | Groups route security findings to their team and add CloudWatch dashboards and alarms for their application and pipeline. |

### Week 14

Brings AI into delivery and operations, using AI to review changes and triage findings and alarms, then closes the module with the team DevSecOps assignment.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.16 | AI in the Delivery Pipeline | Runs AI agents inside GitHub Actions to review pull requests, summarise Terraform plans and explain scan findings, with guardrails so AI suggests but humans approve. |
| 3.17 | Introduction to AI Operations | Explains AIOps (noise reduction, event correlation, anomaly detection), uses CloudWatch anomaly detection, and builds a responder that triages Security Hub findings, alarms and failed pipeline runs with Bedrock, reading logs and runbooks through MCP and remediating low-risk issues through EventBridge and Lambda. |
| 3.18 | Coaching: Module 3 Assignment | Groups finish and demonstrate a secure, monitored pipeline for their application: tests, scans, a signed image, policy checks, AI review, alarms and an OIDC deploy behind approval gates. |

## Module 4 - Container Orchestration and Site Reliability Engineering (6 weeks)

### Week 15

Introduces the Kubernetes model and the workloads the rest of the module builds on, working on a local cluster.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 4.1 | Kubernetes Fundamentals | Introduces Kubernetes architecture, pods, ReplicaSets, deployments, services and namespaces, working with kubectl on a local kind cluster. |
| 4.2 | Kubernetes Workloads and Troubleshooting | Runs Jobs, CronJobs, DaemonSets and StatefulSets, keeps pods healthy with probes and rolling updates, and debugs failing pods with kubectl logs, describe and exec. |
| 4.3 | Coaching: Application on Kubernetes | Groups write Kubernetes manifests for their containerised application, run it on a local cluster, and practise troubleshooting broken deployments. |

### Week 16

Moves Kubernetes onto AWS with a managed cluster and exposes services to the internet.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 4.4 | Managed Kubernetes | Provisions an Amazon EKS cluster with managed node groups in Terraform and gives pods AWS access through EKS Pod Identity instead of stored keys. |
| 4.5 | Kubernetes Networking and Ingress | Exposes workloads with Services and Ingress through the AWS Load Balancer Controller, with ExternalDNS records and TLS from cert-manager. |
| 4.6 | Coaching: Module 4 Assignment Kickoff | Groups provision a team EKS cluster with Terraform through their pipeline and expose their application over HTTPS. |

### Week 17

Manages configuration, secrets and storage, then packages workloads for repeatable deployment across environments.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 4.7 | Configuration, Secrets and Storage | Manages ConfigMaps and Secrets, syncs secrets from AWS with External Secrets Operator, and persists data with PersistentVolumeClaims on EBS. |
| 4.8 | Application Packaging | Installs, upgrades and rolls back Helm releases, writes a custom chart, and layers environment overrides with Kustomize. |
| 4.9 | Coaching: Packaging the Application | Groups package their application as a Helm chart with external secrets and persistent storage, with separate settings for each environment. |

### Week 18

Deploys workloads the GitOps way and prepares clusters to be shared safely by many teams.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 4.10 | GitOps | Contrasts push and pull deployments and uses Argo CD to sync applications from Git, with sync policies, rollbacks and Helm sources. |
| 4.11 | Scaling and Multi-Tenancy | Sets resource requests and limits, scales pods with the Horizontal Pod Autoscaler and nodes with Karpenter, isolates teams with namespaces, RBAC, quotas and network policies, and enforces cluster rules with Kyverno admission policies. |
| 4.12 | Coaching: GitOps Delivery | Groups move their deployments to Argo CD so every change ships through Git, and set up autoscaling, team isolation and policies on their cluster. |

### Week 19

Introduces SRE and the language of reliability, then measures it with metrics, dashboards and alerts on what users feel.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 4.13 | Introduction to Site Reliability Engineering | Covers SRE principles, toil, SLIs, SLOs, SLAs and error budgets, and has teams define SLOs for a service they built earlier. |
| 4.14 | Metrics, Dashboards and Alerting | Installs Prometheus and Grafana on EKS with Helm, writes PromQL queries and dashboards, and turns SLOs into burn-rate alerts routed with Alertmanager, alerting on symptoms rather than causes. |
| 4.15 | Coaching: SLOs and Alerting | Groups set SLOs for their services and add dashboards and burn-rate alerts, delivered through GitOps. |

### Week 20

Follows requests through logs and traces, runs incidents and postmortems, then closes the module and scopes the capstone.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 4.16 | Logging and Distributed Tracing | Collects and queries container logs with Grafana Loki, and instruments a service with OpenTelemetry to follow requests across services in Grafana Tempo. |
| 4.17 | Incident Management and Postmortems | Runs incidents with on-call rotations, incident roles, runbooks and status updates, then writes blameless postmortems. |
| 4.18 | Coaching: Module 4 Assignment and Capstone Kickoff | Groups demonstrate a reliable service on EKS (GitOps delivery, SLOs, alerts, logs, traces and a runbook), run a mock incident with a postmortem, then scope their capstone project. |

## Module 5 - Solutions Architecture and Capstone (2 weeks)

### Week 21

Steps back from individual tools to design whole systems: turning requirements into architecture, then scaling it across accounts and networks. Teams review their capstone design with instructors.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 5.1 | Solutions Architecture Fundamentals | Explains the solutions architect role, gathers functional and non-functional requirements, weighs cost, security, performance and reliability trade-offs with the Well-Architected pillars, and records choices in C4 diagrams and architecture decision records. |
| 5.2 | Multi-Account and Hybrid Architecture | Designs an AWS Organizations landing zone with Control Tower and service control policies, and connects VPCs and on-premise networks with Transit Gateway, Site-to-Site VPN and Direct Connect. |
| 5.3 | Capstone Project Review and Consultation | Groups present their capstone architecture and decision records to instructors, get feedback on trade-offs, and agree what to finish before the presentation. |

### Week 22

Designs for failure and recovery, checks systems against a production readiness and architecture review, and closes the course with capstone presentations.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 5.4 | Resilience and Disaster Recovery | Compares backup-and-restore, pilot light, warm standby and multi-region active-active strategies, tests them with AWS Fault Injection Service and k6 load tests, and runs a Velero and AWS Backup restore drill against RTO and RPO targets. |
| 5.5 | Production Readiness and Architecture Review | Reviews a system with the AWS Well-Architected Tool and a production readiness checklist (Day 0, 1 and 2 operations), and presents architecture and cost trade-offs to stakeholders. |
| 5.6 | Capstone Project Presentation | Groups present and demonstrate their capstone project, covering architecture, delivery pipeline, reliability, cost and lessons learned. |
