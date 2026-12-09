---
type: Reference
title: "muse-ember-1.1-free"
description: "opencodeGO 上流カタログに追加された Meta Muse Ember 1.1 Free。DSH 側は未登録・未疎通のため candidate"
tags:
  - model
  - opencode-go
  - openai-responses
  - free
generated:
  by: dsh-agent
  at: "2026-12-10T00:35:00+09:00"
verified:
  at: "2026-12-10T00:56:00+09:00"
status: candidate
---

## 登録情報

| 項目 | 値 |
| --- | --- |
| モデル ID | `opencode-go/muse-ember-1.1-free`（予定。DSH 未登録） |
| Canonical ID | `meta/muse-ember-1.1` |
| 表示名 | Muse Ember 1.1 Free |
| プロバイダ | opencode-go |
| 状態 | candidate（上流 API と Console Go 画面で存在確認。`list_subagent_models` と `cordis.patch.yml` には未反映） |
| 初回確認 | 2026-12-10 |
| 最終検証 | 2026-12-10T00:56:00+09:00 |

## 特性

| 観点 | 値 | 出典 | 信頼度 |
| --- | --- | --- | --- |
| 公開日 | 2026-12-09 | models API | 公式 |
| 説明 | Meta のエージェント作業向け軽量 reasoning モデル。期間限定で無料 | models API | 公式 |
| 推論 | 対応（`effort: minimal / low / medium / high / xhigh / max`） | models API | 公式 |
| コンテキスト長 | 1,048,576 tokens | models API | 公式 |
| 出力上限 | 270,000 tokens | models API | 公式 |
| マルチモーダル入力 | text / image / video / PDF | models API | 公式 |
| ツール / 制御 | `tools: true`、`structured_output: true`、`temperature: true`、`top_p: true`、`system_updates: false` | models API | 公式 |
| 推奨 API | `responses` | models API | 公式 |
| 学習利用 / ZDR | `training: false` / `zdr: false` / `limited_regions: true` | models API | 公式 |
| 応答速度 | 未計測 | - | 未確認 |
| Go サブスク枠 | Console の Go タブに `Muse Ember 1.1 Free` が `New` / `Limited time` 付きで表示。usage / cost は `∞` 表示 | Console 画面（ユーザー提示画像） | 確認済み |
| DSH 疎通 | 未実施（このセッションの `list_subagent_models` に存在しない） | 実測 | 確認済み（未登録） |

## コスト / クオータ（スナップショット）

| 項目 | 値 | 取得時刻 | 出典 |
| --- | --- | --- | --- |
| 公式価格（input / output） | 0 / 0 USD per 1M tokens（期間限定） | 2026-12-10T00:35:00+09:00 | models API |
| キャッシュ読み取り | 0 USD per 1M tokens | 2026-12-10T00:35:00+09:00 | models API |
| Go 月間上限 | `null`（モデル別固定枠の記載なし） | 2026-12-10T00:35:00+09:00 | models API |
| cost_usd（実測） | 未計測 | - | `get_usage` 未確認 |
| 429 / レート制限 | 未検証 | - | 未確認 |

## 利用可否

- **上流 OpenCode Go**: `muse-ember-1.1-free` が models API に存在する。
- **Console Go 画面**: Go タブに `Muse Ember 1.1 Free` が表示され、
  `New` / `Limited time` バッジ、usage / cost `∞` を確認。
- **DSH このセッション**: `list_subagent_models` の `opencode-go` は
  `beam-contributor` / `deepseek-v4.1-flash` / `iceman-contributor-free` / `hy4-flash` のみ。
- **DSH 設定**: `~/.dsh/cordis.patch.yml` の `opencode-go` / `opencode-go-responses` の
  `models` 配列に未登録。
- **モデルレジストリ**: 2026-12-10 に candidate として登録。active へは昇格させない。

## 調査 TODO

- [ ] DSH GUI で `muse-ember-1.1-free` を `opencode-go` または `opencode-go-responses` へ追加する。
- [ ] `/responses` 推奨ルートでツール呼び出しを含む probe を 1 件通す。
- [ ] 実リクエストの `cost_usd`、429 有無、期間限定終了日を記録する。
- [ ] 使い分けが確認できたら `active` へ昇格する。

## 更新履歴

- 2026-12-10 00:35: 上流 models API のメタデータと、DSH 側の未登録事実を記録し candidate として作成。
- 2026-12-10 00:56: ユーザー提示の Console Go 画面で `New` / `Limited time` / usage・cost `∞` を確認し、
  Go サブスク枠で提供されている事実を追記。DSH 側未登録のため status は candidate を維持。
