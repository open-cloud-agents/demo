# 🛠️ Platform Setup & Environment Guidelines

This document provides step-by-step setup instructions for running the **Open Cloud Agents Demo Sandbox** across various operating systems, developer IDEs, container runtimes, and LLM backends.

---

## 📋 Prerequisites Overview

The demo sandbox runs locally without requiring live cloud provider credentials. To execute all guided scenarios (KinD Kubernetes outage drill and multi-cloud Terraform reviews), your environment requires:

| Tool | Minimum Version | Purpose | Required For |
|---|---|---|---|
| **Docker Engine** | 20.10+ | Containerized local clusters & simulation | Scenario 1 (KinD), LocalStack |
| **KinD** | v0.20+ | Multi-node local Kubernetes cluster | Scenario 1 (`billing-service-outage`) |
| **kubectl** | v1.28+ | Cluster inspection & patch application | Scenario 1 (`billing-service-outage`) |
| **Terraform / OpenTofu** | v1.5+ | IaC configuration parsing & inspection | Scenarios 2, 3, 4 (AWS, GCP, Azure) |
| **Python** | 3.9+ | CLI runtime & test validation | `ocagents` CLI & automated validation |
| **ocagents CLI** | v2.2.1+ | Specialist multi-agent orchestrator | Agent reviews, preflight & triage |

---

## 💻 1. Operating System Setup

### A. macOS (Apple Silicon & Intel)

#### 1. Package Manager (Homebrew)
The fastest setup method on macOS:
```bash
# 1. Install toolchains
brew install kind kubectl terraform

# 2. Install Open Cloud Agents CLI
brew tap open-cloud-agents/tap
brew install ocagents

# 3. Verify installation
ocagents version
```

#### 2. Container Runtime Options
* **Docker Desktop:** Allocate at least **4 GB RAM** and **2 CPUs** in Docker Desktop Settings > Resources.
* **OrbStack (Fast & Lightweight):** `brew install orbstack` (Drop-in Docker Desktop replacement).
* **Colima (Open Source):**
  ```bash
  brew install colima
  colima start --cpu 2 --memory 4
  ```

---

### B. Linux (Ubuntu / Debian / Fedora / Arch)

#### 1. Install Prerequisites
**Ubuntu / Debian:**
```bash
# 1. Update and install base dependencies
sudo apt-get update && sudo apt-get install -y curl git ca-certificates

# 2. Install kubectl
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.31/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.31/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update && sudo apt-get install -y kubectl

# 3. Install KinD
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.24.0/kind-linux-amd64
[ $(uname -m) = aarch64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.24.0/kind-linux-arm64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
```

#### 2. Install `ocagents` CLI
```bash
curl -fsSL https://open-cloud-agents.github.io/ocagents/install.sh | bash
```

#### 3. Linux Kernel Inotify & Cgroup Settings
KinD requires sufficient inotify watches when running multi-node clusters:
```bash
# Increase inotify limits for KinD cluster nodes:
sudo sysctl fs.inotify.max_user_watches=524288
sudo sysctl fs.inotify.max_user_instances=512

# Persist across reboots:
echo "fs.inotify.max_user_watches=524288" | sudo tee -a /etc/sysctl.d/99-kind.conf
echo "fs.inotify.max_user_instances=512" | sudo tee -a /etc/sysctl.d/99-kind.conf
sudo sysctl --system
```

---

### C. Windows (WSL2 / PowerShell)

#### 1. Recommended: Windows Subsystem for Linux (WSL2)
For optimal container networking and terminal ergonomics, run the demo inside WSL2:
```powershell
# In Windows PowerShell (Admin):
wsl --install -d Ubuntu
```
1. Open Ubuntu in WSL2.
2. In Docker Desktop Settings > General, enable **"Use the WSL 2 based engine"**.
3. Under Resources > WSL Integration, enable integration with your Ubuntu distribution.
4. Follow the Linux setup instructions above inside your Ubuntu shell.

#### 2. Native Windows PowerShell
If running directly on Windows PowerShell:
```powershell
# 1. Enable long paths (prevents Windows MAX_PATH 260-char errors on deep vendor catalogs)
git config --global core.longpaths true

# 2. Install ocagents CLI
irm https://open-cloud-agents.github.io/ocagents/install.ps1 | iex

# 3. Install toolchains via winget or choco
winget install Kubernetes.kubectl
winget install Kubernetes.kind
winget install Hashicorp.Terraform
```

---

## 🤖 2. IDE & AI Assistant Setup

The demo scenarios can be evaluated using your preferred AI coding assistant by synchronizing the specialist agent instructions and skills into the repository workspace.

### A. Claude Code CLI (`.claude/`)
```bash
# 1. Synchronize agents and specialist skills for Claude Code
ocagents sync -A --format claude --target . --sync-skills

# 2. Run an audit on a demo scenario:
claude "Read .claude/agents/devsecops-reviewer.md and audit scenarios/iac-aws-pricing-api/pr-feature-https-listener for security risks."
```

> [!TIP]
> **Enterprise AWS Bedrock Routing in Claude Code:**  
> To route Claude Code through Amazon Bedrock rather than public endpoints:
> ```bash
> export CLAUDE_CODE_USE_BEDROCK=1
> export AWS_REGION="us-east-1"
> claude
> ```

---

### B. Cursor (`.cursor/rules/*.mdc`)
```bash
# 1. Export specialist agents into Cursor Rules and agent personas:
ocagents sync -A --format cursor --target .

# 2. In Cursor Composer / Chat (Cmd + I or Cmd + L):
# Reference the rule and point it to the target scenario:
@devsecops-reviewer.mdc Review the Terraform changes in scenarios/iac-azure-enterprise-hub-spoke/pr-developer-hotfix. Check for state destruction traps.
```

---

### C. GitHub Copilot & VS Code (`.github/agents/`)
```bash
# 1. Synchronize agents into .github/agents/:
ocagents sync -A --format github --target .

# 2. In GitHub Copilot Chat:
@workspace Using #file:devsecops-reviewer.md, audit the GCP configuration in scenarios/iac-gcp-secure-enclave/pr-developer-fast-track for public IP exposure.
```

---

### D. Gemini / Antigravity IDE (`.gemini/`)
```bash
# 1. Synchronize agents into .gemini/agents/ and .gemini/skills/:
ocagents sync -A --format gemini --target .
```

---

### E. Cline, Roo Code, OpenCode, Aider (Raw Markdown)
```bash
# Synchronize root agents/ and skills/ directories directly into the workspace:
ocagents sync -A --format raw --target .
```

---

## 🧠 3. Model & Inference Engine (BYO-LLM)

Open Cloud Agents supports offline local runtimes and managed cloud models:

### A. 100% Offline / Local-First (Ollama)
Execute multi-agent reviews with zero API keys and zero internet access:
```bash
# 1. Install and start Ollama
ollama run llama3

# 2. Run agent task via local Ollama daemon
ocagents run --provider ollama --model llama3 --task "Audit scenarios/iac-aws-pricing-api/pr-feature-https-listener"
```

### B. AWS Bedrock (Enterprise Enclave)
```bash
# Route tasks through Claude 3.5 Sonnet or Amazon Nova on Bedrock
export AWS_REGION="us-east-1"
export AWS_PROFILE="my-enterprise-profile"
ocagents run --provider anthropic --model claude-3-5-sonnet-20241022 --task "Triage billing outage in scenarios/billing-service-outage"
```

### C. Google Gemini
```bash
export GEMINI_API_KEY="your-gemini-key"
ocagents run --provider gemini --model gemini-1.5-pro --task "Audit scenarios/iac-gcp-secure-enclave/pr-developer-fast-track"
```

### D. Anthropic Claude (Direct API)
```bash
export ANTHROPIC_API_KEY="your-anthropic-key"
ocagents run --provider anthropic --model claude-3-5-sonnet-20241022 --task "Audit scenarios/iac-aws-pricing-api"
```

### E. OpenAI
```bash
export OPENAI_API_KEY="your-openai-key"
ocagents run --provider openai --model gpt-4o --task "Audit scenarios/iac-azure-enterprise-hub-spoke"
```

### F. Hermetic Simulation Mode (Zero Configuration)
If you don't have API keys or a local LLM daemon configured, use the built-in deterministic simulation runner:
```bash
ocagents run --provider simulated --task "Audit scenarios/iac-aws-pricing-api/pr-feature-https-listener"
```

---

## ⚡ 4. Quick Verification & Sanity Check

Run this 30-second pre-flight check to verify that your workstation is ready for the demo:

```bash
# 1. Verify Docker daemon is reachable
docker info >/dev/null 2>&1 && echo "✔ Docker is running" || echo "✖ Docker is not running"

# 2. Verify KinD and kubectl
kind version && kubectl version --client

# 3. Verify ocagents CLI
ocagents version

# 4. Run the interactive live-fire drill menu
./run-demo.sh
```

---

## ❓ Troubleshooting & Common Issues

| Symptom | Root Cause | Fix |
|---|---|---|
| `docker: Cannot connect to the Docker daemon` | Docker is stopped or socket permissions are missing | Start Docker Desktop or run `sudo systemctl start docker` (Linux). |
| KinD nodes fail with `too many open files` | Low inotify user watch limit on Linux | Run `sudo sysctl fs.inotify.max_user_watches=524288 && sudo sysctl fs.inotify.max_user_instances=512`. |
| KinD pods fail to schedule with node `MemoryPressure` | Insufficient RAM allocated to Docker VM | Increase Docker Desktop memory allocation to $\ge$ 4 GB. |
| `Filename too long` during `git clone` on Windows | Windows 260-character path limit (`MAX_PATH`) | Run `git config --global core.longpaths true` in PowerShell (Admin). |
| `ocagents: command not found` | `~/.open-cloud-agents/bin` or brew path not in `PATH` | Run `source ~/.bashrc` (or `.zshrc`) or reinstall via `brew install ocagents`. |
