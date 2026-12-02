# Platform Engineering Course Outline

| Module | Name | Weeks |
| ------ | ---- | ----- |
| 1 | Cloud Computing Foundations | 1-2 |
| 2 | Cloud Architecture and IaC | 3-6 |
| 3 | Agentic Workflows | 7-10 |
| 4 | DevSecOps and AI Ops | 11-14 |
| 5 | Orchestration and Platform Engineering | 15-18 |
| 6 | Site Reliability Engineering | 19-22 |
| 7 | Capstone | 23-24 |

## Module 1 - Cloud Computing Foundations (2 weeks)

### Week 1

Sets up the foundations: why organisations move to the cloud, working on the Linux command line, and the networking concepts (IP, CIDR, DNS, HTTP, TLS, SSH) every cloud engineer relies on.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 1.1 | Introduction to Cloud Computing | Explains why organisations move from on-premise to cloud, covering virtualisation, service and deployment models (IaaS, PaaS, SaaS), the shared responsibility model and AWS Regions and Availability Zones. |
| 1.2 | Linux Essentials | Builds working confidence on the Linux command line, covering the file system, permissions, users, package managers, processes and managing services with systemctl. |
| 1.3 | Networking Essentials | Covers the networking every cloud engineer needs: IP addressing and CIDR subnets, ports, TCP vs UDP, DNS, and the HTTP, TLS and SSH protocols, tested with cURL and dig. |

### Week 2

Moves into AWS: securing accounts with IAM and least privilege, designing a VPC with public and private subnets, and launching an EC2 web server into it.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 1.4 | Cloud Security and Identity | Introduces security basics through the CIA triad, encryption and hashing, then applies least privilege with AWS IAM users, groups, roles, policies and MFA. |
| 1.5 | Cloud Networking with VPC | Designs a VPC with public and private subnets, route tables, internet and NAT gateways, and controls traffic with security groups and NACLs. |
| 1.6 | Compute in the Cloud | Launches and connects to EC2 instances (AMIs, instance types, key pairs, user data and EBS) and deploys a web server into the VPC built in the previous lesson. |

## Module 2 - Cloud Architecture and IaC (4 weeks)

### Week 3

Starts designing for resilience with the Well-Architected Framework, then introduces Terraform and remote state so all later infrastructure is built as code.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.1 | Well-Architected Design and Resilience | Applies the six pillars of the AWS Well-Architected Framework and the basics of high availability and disaster recovery (multi-AZ design, availability targets, backups, RTO and RPO) through a group architecture review. |
| 2.2 | Infrastructure as Code with Terraform | Introduces Infrastructure as Code and the Terraform init, plan, apply and destroy workflow by rebuilding the Module 1 VPC and EC2 web server as code in a Git repository. |
| 2.3 | Terraform Variables, Outputs and State | Makes configurations reusable with variables, outputs, locals and data sources, and explains Terraform state, remote S3 backends and state locking for team work. |

### Week 4

Grows the Terraform skills with reusable modules, then builds a highly available web tier with a load balancer and auto scaling, and writes IAM roles and policies as code.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.4 | Terraform Modules | Packages infrastructure into reusable custom modules, uses community modules from the Terraform Registry, and applies tagging, formatting and validation conventions. |
| 2.5 | Load Balancing and Auto Scaling | Builds a highly available web tier in Terraform with an Application Load Balancer, target groups and health checks, an Auto Scaling group across AZs, and HTTPS through Route 53 and ACM. |
| 2.6 | IAM as Code | Puts the IAM basics from Module 1 into practice by writing least-privilege roles, policies and instance profiles in Terraform so workloads can reach AWS services without access keys. |

### Week 5

Adds the data layer: S3, EBS and EFS storage with CloudFront, managed RDS and DynamoDB databases, and keeping secrets out of code with Secrets Manager and Parameter Store.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.7 | Storage and Content Delivery | Compares S3, EBS and EFS, then uses Terraform to host a private S3 static site behind CloudFront with origin access control, versioning and lifecycle rules. |
| 2.8 | Managed Databases | Chooses between relational and NoSQL databases and provisions RDS (multi-AZ, read replicas, backups, encryption) and DynamoDB with Terraform. |
| 2.9 | Secrets and Configuration | Keeps credentials out of code by storing and rotating secrets in AWS Secrets Manager and Parameter Store, reading them at runtime, and handling sensitive values safely in Terraform. |

### Week 6

Goes serverless with Lambda, API Gateway and event-driven services (SQS, SNS, EventBridge), and closes the module with a cost and architecture review.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 2.10 | Serverless Computing with Lambda | Introduces serverless and AWS Lambda (runtimes, triggers, permissions, packaging and VPC access), deploying functions with Terraform and triggering them from S3 events. |
| 2.11 | Serverless APIs and Event-Driven Architecture | Builds a REST API with API Gateway, Lambda and DynamoDB, then decouples services with SQS, SNS and EventBridge. |
| 2.12 | Cloud Cost and Architecture Review | Covers AWS pricing models, Cost Explorer, budgets and cost-aware tagging, then has teams review and cost a Terraform-built architecture against the Well-Architected pillars. |

## Module 3 - Agentic Workflows (4 weeks)

### Week 7

Introduces generative AI for engineers: how large language models work, how to give them clear instructions and context, and how to call them from code.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.1 | Introduction to Generative AI and LLMs | Explains how large language models work (tokens, context windows, model choice, cost and limits such as hallucination) and where AI fits in a platform engineer's day-to-day work. |
| 3.2 | Prompt and Context Engineering | Writes effective system prompts, few-shot examples and structured outputs, and supplies the right context (docs, code, logs) to get reliable answers. |
| 3.3 | Working with LLM APIs | Calls a model API from Python through Amazon Bedrock, returns structured JSON, introduces tool calling, and keeps API keys in Secrets Manager. |

### Week 8

Puts AI coding agents to work on infrastructure, guided by repo instructions and skills, and connects them to real tools through the Model Context Protocol.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.4 | AI-Assisted Infrastructure Coding | Uses an AI coding agent to write, explain and refactor Terraform, then checks its work with plan, validation and code review rather than trusting it blindly. |
| 3.5 | Agent Instructions and Skills | Shapes agent behaviour with AGENTS.md files, repo conventions, reusable skills and spec-driven development so results are consistent across a team. |
| 3.6 | Model Context Protocol | Connects agents to tools and data (cloud docs, GitHub, the Terraform Registry) through MCP servers, and builds a small custom MCP server. |

### Week 9

Builds agents from scratch: the agent loop and tools, retrieval over team documentation, and multi-step workflows with human approval.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.7 | Building AI Agents | Builds an agent in Python with an agent SDK, covering the agent loop, tool definitions, memory and planning, to automate a simple operations task. |
| 3.8 | Retrieval-Augmented Generation | Explains embeddings, chunking and vector stores, and builds a question-answering bot over runbooks and docs with Bedrock Knowledge Bases. |
| 3.9 | Agentic Workflow Patterns | Compares fixed workflows with autonomous agents and applies chaining, routing, parallel and multi-agent patterns, with human-in-the-loop approval steps. |

### Week 10

Makes agents safe to run: guardrails against prompt injection and over-reach, evaluation and tracing, then deploys an agent on AWS as a team project.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 3.10 | Agent Security and Guardrails | Defends against prompt injection and data leaks with least-privilege tool access, sandboxing, Bedrock Guardrails and human approval for destructive actions. |
| 3.11 | Evaluating and Operating Agents | Measures agent quality with evaluation sets and LLM-as-judge checks, traces tool calls, and manages cost, latency and model upgrades. |
| 3.12 | Agentic Workflow Project | Teams build an agent that automates a platform task (such as reviewing Terraform plans or answering runbook questions) and deploy it on Lambda and API Gateway with Terraform. |

## Module 4 - DevSecOps and AI Ops (4 weeks)

### Week 11

Introduces DevOps and DevSecOps culture, then automates testing and delivery with GitHub Actions, deploying Terraform to AWS through OIDC instead of stored keys.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 4.1 | Introduction to DevOps and DevSecOps | Traces the path from the SDLC and Agile to DevOps and DevSecOps, covering shift-left security, trunk-based development, branch protection and the DORA metrics. |
| 4.2 | Continuous Integration with GitHub Actions | Builds GitHub Actions workflows (triggers, jobs, runners, matrices, caching and artifacts) that lint, test and validate code and Terraform on every pull request. |
| 4.3 | Continuous Delivery to AWS | Deploys Terraform from GitHub Actions using OIDC roles instead of access keys, with plan on pull request, apply on merge, GitHub Environments, approval gates and reusable workflows. |

### Week 12

Packages applications as containers, then secures the software supply chain by scanning code, dependencies, secrets, Terraform and images inside the pipeline.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 4.4 | Containers with Docker | Builds and runs container images with Dockerfiles, multi-stage builds and Docker Compose, and builds and pushes them to Amazon ECR from GitHub Actions. |
| 4.5 | Code, Dependency and Secret Scanning | Adds static analysis with CodeQL, dependency scanning with Snyk and Dependabot, and secret scanning to the pipeline, and decides which findings should fail a build. |
| 4.6 | Infrastructure and Container Security | Scans Terraform for misconfigurations with Checkov and container images with Trivy and ECR scanning, then generates SBOMs and signs images to secure the supply chain. |

### Week 13

Protects running workloads on AWS: guardrails as policy as code, web application firewalls, and detecting and responding to threats across the account.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 4.7 | Policy as Code and Compliance | Enforces organisational rules by testing Terraform plans with OPA and Conftest in the pipeline, and checks deployed resources for compliance with AWS Config rules. |
| 4.8 | Protecting Applications with AWS WAF | Shields an ALB or CloudFront distribution with AWS WAF managed rules, rate limiting and custom rules, written in Terraform, with an overview of AWS Shield for DDoS. |
| 4.9 | Threat Detection and Security Posture | Maps AWS security services to prevention, detection and governance, then enables GuardDuty, Inspector and Security Hub and routes their findings through EventBridge. |

### Week 14

Brings AI into delivery and operations, using AI to review changes and triage security findings, then closes the module with a team DevSecOps project.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 4.10 | AI in the Delivery Pipeline | Runs AI agents inside GitHub Actions to review pull requests, summarise Terraform plans and explain scan findings, with guardrails so AI suggests but humans approve. |
| 4.11 | Introduction to AIOps | Explains AIOps (noise reduction, event correlation, anomaly detection) and builds an automated responder that triages Security Hub findings and failed pipeline runs with Bedrock and remediates low-risk issues through EventBridge and Lambda. |
| 4.12 | DevSecOps Project | Teams take an earlier project, such as their Module 3 agent, through a secure pipeline: tests, scans, a signed image in ECR and an OIDC deploy to Lambda with Terraform behind approval gates. |

## Module 5 - Orchestration and Platform Engineering (4 weeks)

### Week 15

Runs the containers built in Module 4 on ECS Fargate, then introduces the Kubernetes model and workloads the rest of the module builds on.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 5.1 | Container Orchestration with ECS | Runs containers on ECS Fargate with Terraform (clusters, task definitions, services behind an ALB) and injects secrets from Secrets Manager and Parameter Store. |
| 5.2 | Kubernetes Fundamentals | Introduces Kubernetes architecture, pods, ReplicaSets, deployments and namespaces, working with kubectl on a local kind cluster. |
| 5.3 | Kubernetes Workloads and Troubleshooting | Runs Jobs, CronJobs, DaemonSets and StatefulSets, keeps pods healthy with liveness and readiness probes and rolling updates, and debugs failing pods with kubectl logs, describe and exec. |

### Week 16

Moves Kubernetes onto AWS with EKS, exposes services to the internet, and manages configuration, secrets and storage.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 5.4 | Amazon EKS with Terraform | Provisions an EKS cluster with managed node groups in Terraform and gives pods AWS access through EKS Pod Identity instead of stored keys. |
| 5.5 | Kubernetes Networking and Ingress | Exposes workloads with Services and Ingress through the AWS Load Balancer Controller, with ExternalDNS records and TLS from cert-manager. |
| 5.6 | Configuration, Secrets and Storage | Manages ConfigMaps and Secrets, syncs secrets from AWS with External Secrets Operator, and persists data with PersistentVolumeClaims on EBS. |

### Week 17

Packages workloads with Helm and Kustomize, deploys them the GitOps way with Argo CD, and prepares clusters for many teams.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 5.7 | Packaging with Helm and Kustomize | Installs, upgrades and rolls back Helm releases, writes a custom chart, and layers environment overrides with Kustomize. |
| 5.8 | GitOps with Argo CD | Contrasts push and pull deployments and uses Argo CD to sync applications from Git, with sync policies, rollbacks and Helm sources. |
| 5.9 | Scaling and Multi-Tenancy | Sets resource requests and limits, scales pods with the Horizontal Pod Autoscaler and nodes with Karpenter, and isolates teams with namespaces, RBAC, quotas and network policies. |

### Week 18

Turns the module's tools into a platform: platform-as-a-product thinking, a developer portal with golden paths, and self-service infrastructure with guardrails.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 5.10 | Introduction to Platform Engineering | Explains platform engineering and internal developer platforms, platform as a product, golden paths, team topologies and measuring developer experience. |
| 5.11 | Building a Developer Portal | Sets up Backstage with a software catalog and a template that scaffolds a new service with its repo, Terraform and Helm chart. |
| 5.12 | Self-Service Infrastructure and Guardrails | Lets developers request cloud resources through Kubernetes with Crossplane, and enforces platform rules with Kyverno admission policies. |

## Module 6 - Site Reliability Engineering (4 weeks)

### Week 19

Introduces SRE principles and the language of reliability (SLIs, SLOs and error budgets), then the three pillars of observability and AWS-native monitoring.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 6.1 | Introduction to Site Reliability Engineering | Covers SRE principles, toil, SLIs, SLOs, SLAs and error budgets, and has teams define SLOs for a service they built earlier. |
| 6.2 | Observability Fundamentals | Explains metrics, logs and traces, the four golden signals and the RED and USE methods, and what makes a system observable. |
| 6.3 | Monitoring AWS with CloudWatch and CloudTrail | Builds CloudWatch metrics, log groups, alarms and dashboards in Terraform, and audits account activity with CloudTrail. |

### Week 20

Builds a Kubernetes observability stack: Prometheus and Grafana for metrics, Loki for logs and OpenTelemetry for traces.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 6.4 | Metrics with Prometheus and Grafana | Installs Prometheus and Grafana on EKS with Helm, scrapes workloads with ServiceMonitors, writes PromQL queries and builds dashboards. |
| 6.5 | Centralised Logging with Loki | Explains logging challenges in Kubernetes and collects, labels and queries container logs with Grafana Loki. |
| 6.6 | Distributed Tracing with OpenTelemetry | Instruments a service with OpenTelemetry, runs a collector, and follows requests across services in Grafana Tempo. |

### Week 21

Responds to failure: alerting on what users feel, running incidents and postmortems, and testing resilience on purpose with chaos experiments.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 6.7 | SLO-Based Alerting | Writes burn-rate alerts from SLOs, routes them with Alertmanager, and reduces alert fatigue by alerting on symptoms rather than causes. |
| 6.8 | Incident Management and Postmortems | Runs incidents with on-call rotations, incident roles, runbooks and status updates, then writes blameless postmortems. |
| 6.9 | Chaos Engineering | Designs chaos experiments, injects failures with AWS Fault Injection Service, and runs a game day against a team's own service. |

### Week 22

Prepares systems for real load and real disasters, then closes the module with a production readiness review that leads into the capstone.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 6.10 | Load Testing and Capacity Planning | Load-tests a service with k6, finds its bottlenecks, checks that autoscaling holds, and plans capacity against SLOs and cost. |
| 6.11 | Backup and Disaster Recovery | Backs up clusters and data with Velero and AWS Backup, compares multi-region recovery strategies, and runs a restore drill against RTO and RPO targets. |
| 6.12 | Production Readiness and Capstone Preparation | Reviews a system against a production readiness checklist (Day 0/1/2 operations, architecture decision records, tool choices) and scopes the capstone project. |

## Module 7 - Capstone (2 weeks)

### Week 23

Teams build their capstone projects with instructor consultations, and hear from an industry guest speaker.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 7.1 | Project Consultation | |
| 7.2 | Project Consultation | |
| 7.3 | Guest Speaker | |

### Week 24

Teams finish their capstone projects with final consultations, then present them.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 7.4 | Project Consultation | |
| 7.5 | Project Consultation | |
| 7.6 | Project Presentation | |
