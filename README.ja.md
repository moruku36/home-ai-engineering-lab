# Home AI Engineering Lab

[English](README.md) · **日本語**  |  [構成図](#構成図) · [OpenClaw の検証記録](#openclaw-の検証記録) · [旧構成の資料](#旧構成の資料) · [資料索引](docs/README.md)

**Intel NUC** でセキュリティを検証し、**Mac mini** で AI エージェントの **OpenClaw** を動かすホームラボです。機器のセットアップから、実験で確認できたこと、次に残った課題までを記録しています。

## 構成図

![Intel NUC では仮想 NIC のない KVM ゲストを隔離。Mac mini では OpenClaw のゲートウェイがローカルで稼働。](assets/hosts.ja.svg)

図は2台の役割分担を示しています。ホスト間の自動連携は図に含めていません。

- **Intel NUC** · 許可された範囲で防御機能を検証するため、KVM ゲストに仮想ネットワークアダプターを付けていません。[VM の隔離範囲と試験結果](docs/security-analysis-vm.md)は記録当時の構成に基づきます。
- **Mac mini** · [OpenClaw（クロッチA）](docs/openclaw-status-2026-11-06.ja.md)のゲートウェイがローカルで稼働します。M4 モデルの機器構成と macOS の初期設定は[セットアップ記録](docs/mac-mini-kitting-record-2026-11.md)にまとめています。

## OpenClaw の検証記録

定期送信したメッセージは、本当に相手に届いたのか。11月10日の復旧試験では、送信処理の終了コードに加えて、**宛先ごとに届いた内容を読み戻して**確認しました。以下は2026年11月の各試験の結果です。

| 実験記録 | 確認できたこと | 残った課題・試験の範囲 |
| --- | --- | --- |
| [11月6日・導入](docs/openclaw-status-2026-11-06.ja.md) | ブラウザで公開ページを読み取れた。 | ログインが必要なページは対象外。 |
| [11月9日・GitHub 連携](docs/kurotchi-improvements-2026-11-09.ja.md) | 作業ブランチへの push に成功し、そのコミットで CI が通った。 | 承認からマージまでの動作は未確認。 |
| [11月10日・定期送受信](docs/kurotchi-lounge-codex-cutover-2026-11-10.ja.md) | 復旧後の初回定期送信で、2つの宛先に各1件届いた。 | 再起動後や長期運用時の安定性は未検証。 |

11月10日の記録では、通常の DM 処理を Codex のサブスクリプション経由に切り替えた結果も紹介しています。架空のタスク一覧から、**未完了の2件、合計37分**を正しく集計できました。利用上限に達したときの挙動は未検証で、費用の削減効果も未測定です。

## 旧構成の資料

Prometheus、Grafana、n8n、Uptime Kuma は現在のラボでは停止しています。各サービスをどう組み合わせていたかは、[以前の NUC 構成図](docs/architecture.md)で確認できます。

- **当時の設定例** · [Docker Compose の構成](stacks/) · [Ansible のプレイブック](ansible/)
- **過去の取り組み** · [GitHub 日報](docs/github-monitoring.md) · [MCP](docs/mcp-internal-api.md) · [Open WebUI](docs/ai-api-key-management.md)

[すべての資料を索引から探す →](docs/README.md)
