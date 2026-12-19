# Home AI Engineering Lab

**English** · [日本語](README.ja.md)  |  [Architecture](#architecture) · [OpenClaw tests](#openclaw-tests) · [Archive](#archive) · [Documentation index](docs/README.md)

This home lab keeps security testing on an **Intel NUC** and runs **OpenClaw** on a **Mac mini**. The lab notes follow each experiment from setup to the checks that passed and the questions left open.

## Architecture

![Intel NUC with an isolated KVM guest and no guest virtual NIC. Mac mini running OpenClaw with a local gateway.](assets/hosts.svg)

The diagram shows host roles. It does not imply automation between the two machines.

- **Intel NUC** · The [VM record](docs/security-analysis-vm.md) documents the isolation boundary for authorized defensive testing. The guest has no virtual network adapter. The test results apply to the configuration recorded at the time.
- **Mac mini** · [OpenClaw (Kurotchi A)](docs/openclaw-status-2026-11-06.ja.md) runs its gateway locally. The [setup notes](docs/mac-mini-kitting-record-2026-11.md) cover the M4 hardware and initial macOS configuration.

## OpenClaw tests

How do you know a scheduled message arrived? On November 10 the lab checked **what each recipient actually received** alongside the sender’s exit code. The records below are in Japanese and describe individual tests from November 2026.

| Lab notes | What passed | What remained open |
| --- | --- | --- |
| [Nov 6 · Installation](docs/openclaw-status-2026-11-06.ja.md) | OpenClaw read a public page in a browser. | Access to signed-in pages was outside the test. |
| [Nov 9 · GitHub](docs/kurotchi-improvements-2026-11-09.ja.md) | A branch push succeeded and CI passed for that commit. | The approval and merge steps were still unverified. |
| [Nov 10 · Message delivery](docs/kurotchi-lounge-codex-cutover-2026-11-10.ja.md) | Both destinations received a message in the first scheduled cycle after recovery. | Reliability across restarts and repeated runs was untested. |

The November 10 report also covers the switch to a Codex subscription for direct messages. In a synthetic task list, OpenClaw correctly counted **two unfinished tasks totaling 37 minutes**. The test did not cover quota exhaustion or measure cost savings.

## Archive

Prometheus, Grafana, n8n and Uptime Kuma no longer run in the lab. The [former NUC architecture](docs/architecture.md) explains how these services once fit together.

- **Configuration examples** · [Docker Compose stacks](stacks/) and [Ansible playbooks](ansible/) preserve the earlier setup for reference.
- **Project notes** · [GitHub reports](docs/github-monitoring.md), [MCP](docs/mcp-internal-api.md) and [Open WebUI](docs/ai-api-key-management.md) describe earlier work.

[Browse all documentation →](docs/README.md)
