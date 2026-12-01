# Home AI Engineering Lab

[English](README.md) · [日本語](README.ja.md)

A two-host home lab. The Intel NUC is an isolated security-testing sandbox; the Mac mini hosts OpenClaw. The older NUC automation and monitoring stack is not part of the current setup.

## Current setup

| Host | Role | Boundary |
|---|---|---|
| Intel NUC | Isolated sandbox for authorized security validation and defensive testing | The [documented KVM guest](docs/security-analysis-vm.md) has no virtual NIC. The guest is separate from the OpenClaw host. |
| Mac mini | OpenClaw (Kurotchi A) host | The gateway runs locally. This overview does not show or imply any automation between OpenClaw and the NUC sandbox. |

Prometheus, Grafana, n8n, and Uptime Kuma are no longer running as lab services. The previous Docker Compose, GitHub reporting, MCP, and Open WebUI material is reference material, not a list of active services.

## Architecture

```mermaid
flowchart LR
    subgraph LAB["Home lab"]
        direction TB
        NUC["Intel NUC<br/>Isolated security-testing sandbox"]
        MAC["Mac mini<br/>OpenClaw host"]
    end
    classDef sandbox fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef host fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class NUC sandbox
    class MAC host
```

Text version: the NUC is the sandbox; the Mac mini runs OpenClaw. The diagram shows host roles, not a network map.

## Choose a reading path

- **Sandbox boundary:** [Security-analysis VM record (Japanese)](docs/security-analysis-vm.md). Its validation results are specific to the dates recorded there.
- **OpenClaw history:** [Mac mini setup record (Japanese)](docs/mac-mini-kitting-record-2026-11.md) and [OpenClaw installation notes (Japanese)](docs/openclaw-status-2026-11-06.ja.md).
- **Earlier NUC setup:** [Historical architecture](docs/architecture.md) and [documentation index](docs/README.md). The definitions in `stacks/`, `ansible/`, and related runbooks are retained for reference. They are not instructions to re-enable the former stack.
