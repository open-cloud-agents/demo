<p align="center">
  <img src="./docs/images/logo.svg" alt="Open Cloud Agents Logo" width="160" />
</p>

# 🚀 Open Cloud Agents: Live-Fire Incident & Multi-Cloud IaC Sandbox

[![KinD CI Matrix](https://github.com/open-cloud-agents/demo/actions/workflows/kind-matrix.yml/badge.svg)](https://github.com/open-cloud-agents/demo/actions/workflows/kind-matrix.yml)
[![Cloud Guardrails](https://github.com/open-cloud-agents/demo/actions/workflows/guardrails.yml/badge.svg)](https://github.com/open-cloud-agents/demo/actions/workflows/guardrails.yml)
[![Open Cloud Agents](https://img.shields.io/badge/Orchestrator-Open%20Cloud%20Agents%20v2.2.1-00e5ff)](https://github.com/open-cloud-agents/ocagents)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

Welcome to the official **interactive demo sandbox** for [Open Cloud Agents](https://github.com/open-cloud-agents/ocagents). 

This repository allows platform engineers, SREs, and cloud architects to experience **autonomous multi-agent incident triage and multi-cloud IaC PR audits** live on Kubernetes (KinD) and Terraform across **AWS, GCP, and Azure** without modifying live production systems.

---

## ⚡ 60-Second Fast Track (Interactive Menu)

You don't need cloud credentials or a remote cluster. All you need is **Docker** and local tools.

```bash
# 1. Clone this demo repository:
git clone https://github.com/open-cloud-agents/demo.git
cd demo

# 2. Run the interactive live-fire incident drill:
./run-demo.sh
```

Choose from the interactive menu:
```text
  [1] ☸️  Kubernetes Outage Drill (KinD): SEV-2 Billing Pods (OOMKilled, 502, CrashLoop)
  [2] 🟧 AWS IaC PR Review: Pricing API Estate (ECS, ALB, RDS, Direct Ingress Bypass)
  [3] 🟦 GCP IaC PR Review: Secure Enclave (Cloud SQL Public IP, Ingress 0.0.0.0/0)
  [4] 🔷 Azure IaC PR Review: Enterprise Hub-Spoke (Storage State Destruction, NSG)
  [5] 🚀 Run Full Multi-Cloud Audit Suite
```

<p align="center">
  <img src="./docs/images/ocagents-sandbox-demo.svg" alt="KinD Ephemeral Sandbox Drill Animation" width="100%" />
</p>

---

## 🛠️ Platform Setup & Quick Installation

Install prerequisites and the `ocagents` CLI on your workstation:

<details open>
<summary><b>🍺 macOS (Apple Silicon & Intel)</b></summary>

```bash
# 1. Install container & Kubernetes toolchains
brew install kind kubectl terraform

# 2. Install Open Cloud Agents CLI
brew tap open-cloud-agents/tap
brew install ocagents

# Ensure Docker Desktop, OrbStack, or Colima is running
```
</details>

<details>
<summary><b>🐧 Linux (Ubuntu / Debian / Fedora)</b></summary>

```bash
# 1. Install kubectl & kind (e.g. on Ubuntu)
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.24.0/kind-linux-amd64 && chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
sudo apt-get update && sudo apt-get install -y docker.io kubectl

# 2. Install ocagents CLI
curl -fsSL https://open-cloud-agents.github.io/ocagents/install.sh | bash

# Ensure user is in the docker group: sudo usermod -aG docker $USER
```
</details>

<details>
<summary><b>🪟 Windows (WSL2 / PowerShell)</b></summary>

```powershell
# Recommended: Run inside WSL2 Ubuntu with Docker Desktop WSL2 engine enabled.
# Or in native PowerShell (Admin):
git config --global core.longpaths true
irm https://open-cloud-agents.github.io/ocagents/install.ps1 | iex
winget install Kubernetes.kind Kubernetes.kubectl Hashicorp.Terraform
```
</details>

> 📖 **Need detailed operating system or container runtime guidance?**
> See the full [**Platform Setup & Environment Guidelines (docs/platform-setup.md)**](./docs/platform-setup.md) for kernel inotify tuning, memory allocation, and proxy setups.

---

## 🔬 Scenario Catalog

### 1. ☸️ Kubernetes SEV-2 Billing Outage Drill ([`scenarios/billing-service-outage/`](scenarios/billing-service-outage/))
* **Platform:** Kubernetes on KinD (Ephemerally provisioned)
* **The Failure:** A multi-service payment outage with HTTP 502 Bad Gateway responses.
* **The Invariants:**
  * `billing-cache`: **State 02** - `OOMKilled (Exit Code 137)` (Heap allocates 30MiB against 16MiB cgroup limit).
  * `billing-worker`: **State 09** - `CreateContainerConfigError` (Missing ConfigMap `billing-worker-config`).
  * `billing-api-service`: **State 17** - `Service has no endpoints` (Mismatched label selector `app: billing-api-v2`).

---

### 2. 🟧 AWS IaC: Pricing API Estate PR Review ([`scenarios/iac-aws-pricing-api/`](scenarios/iac-aws-pricing-api/))
* **Platform:** AWS (ECS Fargate, ALB, RDS PostgreSQL, VPC, Route 53, LocalStack)
* **The PR:** Developer branch `pr-feature-https-listener` intending to add HTTPS listener and redirect HTTP.
* **DevSecOps Reviewer Findings:**
  * 🔴 **CRITICAL (Perimeter Bypass):** Security group rule `api_task_inbound_https` exposes Fargate containers to `0.0.0.0/0:443`, bypassing the ALB.
  * 🔴 **HIGH (Insecure TLS):** `ssl_policy = "ELBSecurityPolicy-2016-08"` permits deprecated TLS 1.0/1.1 protocols.
  * 🔴 **HIGH (Audit Loss):** Deletion of `s3.tf` destroys the access logging bucket while health check logging remains enabled.
* **Local Simulation:** Compatible with LocalStack (`scenarios/iac-aws-pricing-api/localstack/docker-compose.yml`).

---

### 3. 🟦 GCP IaC: Secure Enclave & Private Cloud SQL ([`scenarios/iac-gcp-secure-enclave/`](scenarios/iac-gcp-secure-enclave/))
* **Platform:** Google Cloud Platform (VPC, Cloud NAT, Cloud SQL PostgreSQL, Cloud Storage)
* **The PR:** Developer branch `pr-developer-fast-track` adding remote debugging connectivity.
* **DevSecOps Reviewer Findings:**
  * 🔴 **CRITICAL (Firewall Exposure):** Firewall rule `fw-enclave-allow-public-debug` allows inbound `0.0.0.0/0` on PostgreSQL (5432) and SSH (22).
  * 🔴 **CRITICAL (Cloud SQL Public IP):** `ipv4_enabled = true` with authorized networks `0.0.0.0/0` and weak SSL mode.
  * 🔴 **HIGH (Public Data Exfiltration):** Cloud Storage bucket grants `roles/storage.objectViewer` to `allUsers`.

---

### 4. 🔷 Azure IaC: Enterprise Hub-Spoke & Flexible PostgreSQL ([`scenarios/iac-azure-enterprise-hub-spoke/`](scenarios/iac-azure-enterprise-hub-spoke/))
* **Platform:** Microsoft Azure (Hub VNet, Delegated Subnets, PostgreSQL Flexible Server, Storage)
* **The PR:** Developer branch `pr-developer-hotfix` connecting monitoring tools.
* **DevSecOps Reviewer Findings:**
  * 🔴 **CRITICAL (State Destruction Trap):** Renaming `storage_account_name` from `stpricingprodeu2` to `stpricingprodeu2v2` triggers `forces replacement`, permanently destroying the storage account and all blobs!
  * 🔴 **CRITICAL (NSG Management Bypass):** NSG rule allows `SourceAddressPrefix = "0.0.0.0/0"` to ports `3389` (RDP) and `22` (SSH).
  * 🔴 **HIGH (Public Endpoint Exposure):** `public_network_access_enabled = true` on the Flexible PostgreSQL database.

---

## 🤖 Running Autonomous Agent Triage

You can run agent reviews using the CLI or directly inside your AI coding assistant:

### A. Standalone CLI (`ocagents run`)
```bash
# 1. Run Kubernetes Incident Triage in KinD:
ocagents sandbox --scenario scenarios/billing-service-outage/ --keep-cluster
ocagents run --task "Diagnose and resolve all failing pods and ingress 502s in namespace demo-billing"

# 2. Audit the AWS Terraform PR:
ocagents run --task "Audit Terraform PR in scenarios/iac-aws-pricing-api/pr-feature-https-listener"

# 3. Audit the GCP Terraform PR:
ocagents run --task "Audit Terraform PR in scenarios/iac-gcp-secure-enclave/pr-developer-fast-track"

# 4. Audit the Azure Terraform PR:
ocagents run --task "Audit Terraform PR in scenarios/iac-azure-enterprise-hub-spoke/pr-developer-hotfix"
```

### B. In Claude Code CLI
```bash
# 1. Sync specialist agents for Claude Code:
ocagents sync -A --format claude --target . --sync-skills

# 2. Audit a scenario:
claude "Adopt .claude/agents/devsecops-reviewer.md and audit scenarios/iac-aws-pricing-api/pr-feature-https-listener"

# Tip: To route via AWS Bedrock: export CLAUDE_CODE_USE_BEDROCK=1
```

### C. In Cursor IDE
```bash
# 1. Sync specialist rules into Cursor:
ocagents sync -A --format cursor --target .

# 2. In Cursor Chat / Composer:
# @devsecops-reviewer.mdc Audit scenarios/iac-azure-enterprise-hub-spoke/pr-developer-hotfix for state destruction
```

### D. In GitHub Copilot / VS Code
```bash
# 1. Sync agents into .github/agents/:
ocagents sync -A --format github --target .

# 2. In Copilot Chat:
# @workspace Using #file:devsecops-reviewer.md, audit scenarios/iac-gcp-secure-enclave/pr-developer-fast-track
```

### E. Bring Your Own LLM (BYO-LLM) & Offline Models
```bash
# 100% Offline with Ollama (zero API keys, private):
ocagents run --provider ollama --model llama3 --task "Audit scenarios/iac-aws-pricing-api"

# AWS Bedrock / Enterprise Enclave:
ocagents run --provider anthropic --model claude-3-5-sonnet-20241022 --task "Audit scenarios/iac-aws-pricing-api"

# Hermetic Scripted Simulation Mode (built-in, 0 setup):
ocagents run --provider simulated --task "Audit scenarios/iac-aws-pricing-api"
```

---

## 🛡️ Multi-Version KinD CI Pipeline

This demo repository includes automated GitHub Actions testing across a Kubernetes version matrix:

* **Kubernetes `v1.31.0`**
* **Kubernetes `v1.30.2`**
* **Kubernetes `v1.29.4`**

Check the live status under [`.github/workflows/kind-matrix.yml`](.github/workflows/kind-matrix.yml).

---

## 📚 Ecosystem & References

* **Core Framework:** [open-cloud-agents/ocagents](https://github.com/open-cloud-agents/ocagents)
* **Official Documentation:** [open-cloud-agents.github.io/ocagents](https://open-cloud-agents.github.io/ocagents/)
* **Reusable Actions:** [open-cloud-agents/pipelines](https://github.com/open-cloud-agents/pipelines)
* **Author:** Ibrahim Jimoh ([LinkedIn](https://www.linkedin.com/in/ijimoh))
* **License:** Apache 2.0
