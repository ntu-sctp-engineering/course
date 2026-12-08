# Platform Engineering Course Outline

## Overview

| Module | Name | Weeks | Lessons | Coaching |
| ------ | ---- | ----- | ------- | -------- |
| 1 | Cloud Computing Foundations | 2 | 4 | 2 |
| 2 | Building Cloud Infrastructure with AI | 6 | 12 | 6 |
| 3 | DevSecOps, CI/CD and AI Operations | 6 | 12 | 6 |
| 4 | Container Orchestration and Platform Engineering | 6 | 12 | 6 |
| 5 | Solutions Architecture and Capstone Project | 2 | 4 | 2 |
| | **Total** | **22** | **44** | **22** |

Each week has two taught lessons followed by a coaching session. Coaching sessions are hands-on group work: teams collaborate through Git (branches, pull requests and reviews) and build the module assignment step by step. In Module 5 the coaching sessions carry the capstone project review and presentation.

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
| 2.1 | Cloud Architecture and Resilience | Applies the AWS Well-Architected Framework, high availability and disaster recovery basics (multi-AZ, RTO and RPO) and AWS pricing basics and cost-aware tagging. |
| 2.2 | Infrastructure as Code | Introduces Infrastructure as Code with Terraform: the init, plan, apply and destroy workflow, variables, outputs, state, and remote S3 backends with locking for team work. |
| 2.3 | Coaching: Infrastructure as Code in Teams | Groups rebuild their Module 1 VPC and web server in Terraform in a shared repository, with remote state and plans reviewed on every pull request. |

### Week 4

Introduces generative AI for engineers, then puts AI coding agents to work writing and refactoring infrastructure code under team conventions.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.4 | Generative AI for Engineers | Explains how large language models work (tokens, context windows, model choice, cost, hallucination), writes effective prompts with the right context, and calls a model from Python through Amazon Bedrock with structured output. |
| 2.5 | AI-Assisted Infrastructure Coding | Uses an AI coding agent guided by AGENTS.md files and reusable skills to write, explain and refactor Terraform into modules, checking its work with plan, validation and code review. |
| 2.6 | Coaching: Module 2 Assignment Kickoff | Groups write their team's agent instructions and use an AI coding agent to refactor their infrastructure into reusable Terraform modules, reviewing every change by pull request. |

### Week 5

Builds a highly available web tier and its data layer as code, keeping IAM least-privilege and secrets out of code.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.7 | Load Balancing and Auto Scaling | Builds a highly available web tier in Terraform with an Application Load Balancer, an Auto Scaling group across AZs, HTTPS through Route 53 and ACM, and least-privilege IAM roles and instance profiles. |
| 2.8 | Storage and Databases | Compares S3, EBS and EFS, serves static content through CloudFront, provisions RDS and DynamoDB with Terraform, and keeps credentials in Secrets Manager and Parameter Store. |
| 2.9 | Coaching: Highly Available Application | Groups extend their infrastructure with a load-balanced, auto-scaled web tier backed by a managed database and stored secrets. |

### Week 6

Goes serverless and event-driven, then connects AI agents to real tools and data through the Model Context Protocol.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.10 | Serverless and Event-Driven Architecture | Deploys AWS Lambda functions with Terraform behind API Gateway, and decouples services with SQS, SNS and EventBridge. |
| 2.11 | Model Context Protocol | Connects agents to tools and data (cloud docs, GitHub, the Terraform Registry) through MCP servers, and builds a small custom MCP server. |
| 2.12 | Coaching: Serverless Tools for Agents | Groups build a serverless API for their application and expose an operations task as a tool an AI agent can call. |

### Week 7

Builds AI agents from scratch and grounds them in the team's own knowledge with retrieval.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.13 | Building AI Agents | Builds an agent in Python on Amazon Bedrock with an agent SDK (the agent loop, tools, memory), and compares workflow patterns such as chaining, routing and orchestrator-workers with human-in-the-loop steps. |
| 2.14 | Retrieval-Augmented Generation | Grounds agents in team knowledge by chunking and embedding runbooks and docs into a vector store with Bedrock Knowledge Bases, and checks that answers are retrieved and cited correctly. |
| 2.15 | Coaching: Building the Team Agent | Groups build their team agent, giving it tools from their serverless API and retrieval over their own runbooks and architecture notes. |

### Week 8

Makes agents safe to run and keeps cloud and model spend under control, then closes the module by deploying a team agent on AWS.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.16 | Agent Guardrails and Evaluation | Defends against prompt injection and over-reach with least-privilege tools, Bedrock Guardrails and human approval, and checks agent quality with simple evaluation sets and tracing. |
| 2.17 | Cloud Cost Management | Applies FinOps practices: tracking spend with Cost Explorer, budgets and anomaly alerts, rightsizing and savings plans, estimating Terraform changes with Infracost on pull requests, and keeping model token costs in check. |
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

Protects running workloads on AWS: guardrails as policy as code, web application firewalls, and detecting threats across the account.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.10 | Policy as Code and Compliance | Enforces organisational rules by testing Terraform plans with OPA and Conftest in the pipeline, and checks deployed resources with AWS Config rules. |
| 3.11 | Threat Protection and Detection | Shields applications with AWS WAF rules and rate limiting, then enables GuardDuty, Inspector and Security Hub and routes their findings through EventBridge. |
| 3.12 | Coaching: Guardrails and Detection | Groups add policy checks to their pipeline, put a web application firewall in front of their application, and route security findings to their team. |

### Week 13

Learns to see and respond to what is happening in production: observability with AWS-native monitoring and audit, then running incidents and learning from them.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.13 | Observability and Cloud Monitoring | Explains metrics, logs and traces, the four golden signals and the RED and USE methods, then builds CloudWatch alarms, dashboards and Logs Insights queries in Terraform and audits account activity with CloudTrail. |
| 3.14 | Incident Management and Postmortems | Runs incidents with on-call rotations, incident roles, runbooks and status updates, then writes blameless postmortems that feed back into the backlog. |
| 3.15 | Coaching: Monitoring and Incident Response | Groups add dashboards, alarms and log queries for their application and pipeline, write runbooks, then run a mock incident and a blameless postmortem. |

### Week 14

Brings AI into delivery and operations, using AI to review changes and triage alerts and findings, then closes the module with the team DevSecOps assignment.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.16 | AI in the Delivery Pipeline | Runs AI agents inside GitHub Actions to review pull requests, summarise Terraform plans and explain scan findings, with guardrails so AI suggests but humans approve. |
| 3.17 | AI Operations | Explains AIOps (noise reduction, event correlation, anomaly detection), turns on CloudWatch anomaly detection, and builds a Bedrock responder that triages alarms, Security Hub findings and failed pipeline runs, reads logs and runbooks through MCP, and remediates low-risk issues through EventBridge and Lambda with humans approving every action. |
| 3.18 | Coaching: Module 3 Assignment | Groups finish and demonstrate a secure, observable delivery pipeline for their application: tests, scans, a signed image, policy checks, AI review, an OIDC deploy behind approval gates, and monitoring with AI-assisted alert triage. |

## Module 4 - Container Orchestration and Platform Engineering (6 weeks)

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
| 4.11 | Scaling and Multi-Tenancy | Sets resource requests and limits, scales pods with the Horizontal Pod Autoscaler and nodes with Karpenter, and isolates teams with namespaces, RBAC, quotas and network policies. |
| 4.12 | Coaching: GitOps Delivery | Groups move their deployments to Argo CD so every change ships through Git, and set up autoscaling and team isolation on their cluster. |

### Week 19

Makes the cluster observable and reliable: a Kubernetes stack for metrics, logs and traces, then service level objectives and the alerts that protect them.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 4.13 | Kubernetes Observability | Installs Prometheus and Grafana on EKS with Helm, writes PromQL queries and dashboards, collects container logs with Grafana Loki, and instruments a service with OpenTelemetry to follow requests across services in Grafana Tempo. |
| 4.14 | Site Reliability Engineering | Covers SRE principles, toil, SLIs, SLOs, SLAs and error budgets, then writes burn-rate alerts from SLOs routed through Alertmanager, alerting on symptoms users feel rather than causes. |
| 4.15 | Coaching: Observability and SLOs | Groups add metrics, logs, traces and dashboards to their cluster, set SLOs for their application, and alert on error-budget burn. |

### Week 20

Turns the module's tools into a platform: platform-as-a-product thinking, a developer portal with golden paths, and self-service infrastructure with guardrails.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 4.16 | Internal Developer Platforms | Explains platform engineering, platform as a product, golden paths and team topologies, and sets up Backstage with a software catalog and a template that scaffolds a new service. |
| 4.17 | Self-Service Infrastructure and Guardrails | Lets developers request cloud resources through Kubernetes with Crossplane, and enforces platform rules with Kyverno admission policies. |
| 4.18 | Coaching: Module 4 Assignment | Groups finish and demonstrate a small internal platform: a golden-path template that scaffolds a service with dashboards and SLOs built in, and ships it to EKS through GitOps within policy guardrails. |

## Module 5 - Solutions Architecture and Capstone Project (2 weeks)

### Week 21

Steps back to the architect's view: turning requirements into a design and weighing its trade-offs, then designing for failure with resilience testing and disaster recovery. Teams review their capstone with instructors.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 5.1 | Solutions Architecture and Design Trade-offs | Turns business and non-functional requirements into a cloud design, weighs trade-offs across the six Well-Architected pillars (cost against resilience, managed against self-run, serverless against Kubernetes), and records choices as architecture decision records. |
| 5.2 | Resilience and Disaster Recovery | Compares backup and restore, pilot light, warm standby and multi-region active-active against RTO, RPO and cost, backs up clusters and data with Velero and AWS Backup, and tests assumptions with AWS Fault Injection Service chaos experiments and k6 load tests. |
| 5.3 | Capstone Project Review and Consultation | Groups review their capstone architecture and progress with instructors, run a game day against their own services, and agree what to finish before the presentation. |

### Week 22

Scales designs to the whole organisation with multi-account foundations and migration planning, checks systems against a production readiness review, and closes the course with capstone presentations.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 5.4 | Multi-Account Architecture and Migration | Designs multi-account foundations with AWS Organizations, Control Tower and service control policies, and plans moving existing workloads to the cloud with the 7 Rs of migration. |
| 5.5 | Production Readiness | Reviews a system against a production readiness checklist (Day 0, 1 and 2 operations, architecture decision records, tool choices) before it goes live. |
| 5.6 | Capstone Project Presentation | Groups present and demonstrate their capstone project, covering architecture and trade-offs, delivery pipeline, platform, reliability and lessons learned. |
