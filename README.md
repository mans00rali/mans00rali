<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/terminal-dark.svg" />
  <img src="./assets/terminal-light.svg" alt="Mansoor Syed: IT Infrastructure Analyst" width="100%" />
</picture>

## `$ whoami`

I build infrastructure systems and operational tools that solve real problems for teams managing scale. I work across enterprise IT operations, cloud infrastructure, and applied machine learning—most recently shipping tools for Kubernetes cost allocation, LLM caching, model security scanning, and guardrail evaluation. I care about systems that are measurable, maintainable, and built on sound technical foundations.

## `$ ls ~/systems`

| System | What it does | Result | Stack |
|--------|------------|--------|-------|
| `picklescope` | Static scanner for ML model files without deserialization | Inspects pickle, PyTorch, Keras, safetensors, GGUF, ONNX formats | `Python`, `pytest` |
| `costlens` | Kubernetes cost allocation and VPA-style rightsizing | Backtested recommendations with exact integer-money accounting | `Python`, `Prometheus`, `typer` |
| `falsehit` | LLM chat caching gateway with tenant isolation | Measured cost savings via calibrated similarity thresholds | `FastAPI`, `Python`, `numpy` |
| `migpack` | NVIDIA MIG layout planner for Kubernetes inference | Minimizes GPU use and reconfiguration across replica assignments | `Python`, `scipy`, `Kubernetes` |
| `injectbench` | Prompt-injection evaluation harness | Reports attack success rate by taxonomy with confidence intervals | `Python`, `pytest`, `Ollama` |
| `fantrap` | Guarded text-to-SQL pipeline for finance teams | Catches unsafe or misleading SQL before execution | `Python`, `DuckDB`, `sqlglot` |

<details><summary>deep dive: picklescope</summary>

`picklescope` performs static analysis on ML model files across six formats without ever deserializing them—a critical safety requirement when handling untrusted models. It inspects pickle bytecode, PyTorch ZIP archives, Keras HDF5 structures, safetensors headers, GGUF metadata, and ONNX protobuf definitions. Output formats include text, JSON, and SARIF for integration with security tooling. The scanner catches embedded code execution patterns and suspicious operations that traditional deserialization-based tools miss.

</details>

## `$ git log --career`

**IT Infrastructure Analyst** @ DXC Technology
*June 2026 – Present*

- Provisioned and configured virtual server environments on `VMware vSphere` while maintaining **99.99% service availability** across enterprise infrastructure
- Configured and monitored Ubuntu Linux servers hosting Apache Tomcat, MongoDB, OpenCV, and JDK components supporting a national facial recognition pilot
- Supported a high-volume facial recognition platform processing approximately **3,000 snapshots per second** after three months
- Tested RESTful API integrations between GPS electronic tagging platforms and the ECU 911 national security system, validating interoperability across network infrastructure and application interfaces
- Administered Windows Server and Active Directory environments, managing user accounts, security groups, Group Policy configurations, and domain-level access controls

**Systems Administrator / Infrastructure Support Engineer** @ Hexaware Technologies
*January 2021 – August 2024*

- Supported enterprise IT infrastructure across Windows Server and Linux environments, performing system administration, server configuration, and troubleshooting to sustain reliable operations
- Administered Active Directory and Group Policy, handling user provisioning, password management, security group membership, and access permissions for controlled resource access
- Investigated system connectivity issues and infrastructure behavior to identify causes of service interruptions across supported environments
- Customized GLPI help desk software using `PHP`, `CSS`, and `MySQL` on CentOS Linux
- Supported a GLPI help desk environment handling approximately **1,350 tickets annually** across **100 users**, maintaining organized records and structured IT support processes

## `$ cat achievements.txt`

**Education**

- Master of Science in Information Technology (AI Concentration), Arizona State University, *Aug 2024 – May 2026*
- Bachelor of Technology in Computer Science, GITAM University Hyderabad, *Aug 2020 – May 2024*

## `$ ping`

[`email`](mailto:mansoorsyed.dev@gmail.com) · [`github`](https://github.com/mans00rali)

## `$ Projects

- [injectbench](https://github.com/mans00rali/injectbench) — Prompt-injection evaluation harness that reports attack success rate by attack taxonomy with confidence intervals and measures which guardrail actually reduces…
- [migpack](https://github.com/mans00rali/migpack) — A Python CLI for platform engineers that plans NVIDIA MIG layouts and replica assignments for Kubernetes inference fleets while minimizing GPU use and…
- [falsehit](https://github.com/mans00rali/falsehit) — A FastAPI gateway for LLM teams that caches OpenAI-compatible chat calls with calibrated similarity thresholds, tenant isolation, and measured cost savings.
- [asofrag](https://github.com/mans00rali/asofrag) — A Python RAG tool for HR teams that answers handbook questions using the policy clauses in force on a specified date and validates citations.
- [picklescope](https://github.com/mans00rali/picklescope) — Static scanner for ML model files that inspects pickle, PyTorch, Keras, safetensors, GGUF, and ONNX without ever deserializing them, with text, JSON, and SARIF…
- [quantfrontier](https://github.com/mans00rali/quantfrontier) — A quantisation quality/latency frontier measured on downstream tasks and output divergence rather than perplexity, using real integer quantisation on a small…
- [fantrap](https://github.com/mans00rali/fantrap) — A guarded text-to-SQL pipeline helps finance teams query an accounts-receivable warehouse while catching unsafe or misleading SQL before execution.
- [costlens](https://github.com/mans00rali/costlens) — Offline Kubernetes cost allocation and VPA-style rightsizing from Prometheus exports, with exact integer-money accounting and backtested recommendations.
- [routeset](https://github.com/mans00rali/routeset) — A complaint-routing tool for bank operations teams that uses conformal prediction to return plausible queues and auto-routes only unambiguous cases.
- [manifestfix](https://github.com/mans00rali/manifestfix) — A Python tool for freight forwarders that extracts manifest data with an LLM, validates it, and repairs rule violations before review.
