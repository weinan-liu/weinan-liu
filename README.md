### Hi, I'm Weinan Liu

Platform, Infrastructure, and Test Infrastructure Engineer with **20 years in software engineering**, including **8.5 years at Red Hat** working on **OpenShift / Kubernetes** across multi-cloud and bare-metal environments.

---

### Core Focus

- **Cloud-Native & Infrastructure:** Kubernetes / OpenShift, Linux, Docker, Helm, Terraform (IaC), multi-cloud & hybrid setups (AWS, Azure, GCP, vSphere, Nutanix, bare-metal)
- **CI/CD & Test Infrastructure:** Prow, Jenkins, GitHub Actions, Go, Python, Shell, failure-mode analysis, test framework engineering
- **Observability & Reliability:** Prometheus, Grafana, Alertmanager, Linux & Kubernetes troubleshooting (`OOMKilled`, CoreDNS, networking, container runtimes)
- **AI-Assisted Engineering:** Daily workflow with Claude Code, Codex, and MCP — building deterministic quality gates, human-in-the-loop approval flows, and conflict-free multi-agent automation

---

### Selected Engineering Highlights

- **Multi-Cloud Provisioning Speedup (90% faster):** Re-architected a BYOH node-provisioning workflow into a concurrent-safe Terraform node pool, cutting CI environment setup from around 200 minutes to 20 minutes.
- **Test Framework Modernization (87% less config):** Consolidated 23 static YAML test definitions into 3 parameterized, type-safe Go templates.
- **CI Reliability at Scale:** Maintained Kubernetes-native CI/CD pipelines across 6 platforms and 6 concurrent release branches, sustaining a **94.7% pass rate** via systematic failure-mode analysis.
- **AI & MCP Workflow Automation:** Configured Jira MCP (`mcp-atlassian`) with explicit human approval gates to cut repetitive issue-triage toil; applied single-writer inbox and isolated Git worktree patterns to prevent concurrent write conflicts across multi-agent workflows.

---

### Featured Repositories

| Repository | Stack | What It Solves | CI |
|---|---|---|---|
| [**k8s-secrets-blueprint**](https://github.com/weinan-liu/k8s-secrets-blueprint) | Go · K8s · ESO · SOPS | Pragmatic K8s secrets architecture (Tier 1 SOPS+Age, Tier 2 ESO+IRSA/OIDC, `tmpfs` mounts) + `k8s-secret-audit` Go CI CLI (6 rules) | [![CI](https://github.com/weinan-liu/k8s-secrets-blueprint/actions/workflows/ci.yml/badge.svg)](https://github.com/weinan-liu/k8s-secrets-blueprint/actions/workflows/ci.yml) |
| [**k8s-preflight**](https://github.com/weinan-liu/k8s-preflight) | Go · OpenShift · K8s | Fast CI pre-flight CLI catching OpenShift/MicroShift `restricted-v2` SCC & K8s reliability gaps (`PF001` to `PF008`) before deploy | [![CI](https://github.com/weinan-liu/k8s-preflight/actions/workflows/ci.yml/badge.svg)](https://github.com/weinan-liu/k8s-preflight/actions/workflows/ci.yml) |
| [**ai-devops-guardrails**](https://github.com/weinan-liu/ai-devops-guardrails) | Python · Architecture | Conflict-free multi-agent engineering patterns: single-writer inbox reconciliation, explicit ID ownership & secret-scanning pre-flight validator | Zero-dep CLI |

---

### Currently Building

- Hands-on **Kubernetes / k3s observability & troubleshooting labs** (Prometheus, Grafana, Alertmanager, fault injection & incident runbooks)
- Practical **Go CLI guardrails** for Kubernetes security, OpenShift `restricted-v2` compatibility, and CI reliability gates

---

### Languages & Location

- **Languages:** English (professional), Chinese (native), Japanese (studying, targeting N3)
- **Location:** Relocating to Japan
