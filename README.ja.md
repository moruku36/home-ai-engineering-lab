# Home AI Engineering Lab

[English](README.md) · [日本語](README.ja.md)

2台で役割を分けたホームラボです。Intel NUC はセキュリティ検証用の隔離サンドボックス、Mac mini は OpenClaw のホストとして使っています。NUC を自動化・監視基盤として使っていた頃の構成は、現在の運用には含めていません。

## 現在の構成

| ホスト | 役割 | 運用の境界 |
|---|---|---|
| Intel NUC | 許可された範囲のセキュリティ検証・防御試験を行う隔離サンドボックス | [記録上の KVM ゲスト](docs/security-analysis-vm.md)には仮想 NIC がありません。ゲストは OpenClaw のホストと分けています。 |
| Mac mini | OpenClaw（クロッチA）のホスト | ゲートウェイはローカルで稼働します。OpenClaw と NUC の間の自動連携は、この概要には含めていません。 |

Prometheus、Grafana、n8n、Uptime Kuma は現在のラボでは稼働していません。Docker Compose、GitHub レポート、MCP、Open WebUI の資料は、稼働中サービスの一覧ではなく過去の参考資料です。

## 構成図

```mermaid
flowchart LR
    subgraph LAB["ホームラボ"]
        direction TB
        NUC["Intel NUC<br/>セキュリティ検証用の隔離サンドボックス"]
        MAC["Mac mini<br/>OpenClaw ホスト"]
    end
    classDef sandbox fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef host fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class NUC sandbox
    class MAC host
```

テキスト版：NUC はサンドボックス、Mac mini は OpenClaw の実行環境です。この図は2台の役割を示したもので、ネットワーク構成図ではありません。

## 読み方

- **サンドボックスの隔離範囲を知る：** [セキュリティ分析 VM の記録](docs/security-analysis-vm.md)。検証結果は記載時点のものです。
- **OpenClaw の立ち上げを振り返る：** [Mac mini のセットアップ記録](docs/mac-mini-kitting-record-2026-11.md)、[OpenClaw 導入・検証記録](docs/openclaw-status-2026-11-06.ja.md)。
- **以前の NUC 構成を参照する：** [旧アーキテクチャ](docs/architecture.md)、[ドキュメント索引](docs/README.md)。`stacks/` や `ansible/` の定義と関連手順は参考用に残しています。旧スタックを再稼働させるための案内ではありません。
