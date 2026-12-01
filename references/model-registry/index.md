# モデルレジストリ

最終更新: 2026-12-01T16:22:00+09:00（hungerg-free の 410 廃止と step-5 の追加を反映）

swarm 系スキルがサブエージェントのモデルを選ぶときの参照先。
運用手順は [README.md](README.md) を参照。

## active（選択可能）

DSH のサブエージェント設定に登録され、実際に選択できるモデル。
一覧の根拠は `list_subagent_models`（provider: `opencode-go`）。

| モデル | 状態 | verified.at | コスト（24h 実測） |
| --- | --- | --- | --- |
| [beam-free](models/beam-free.md) | active | 2026-11-28 | 0 USD |
| [deepseek-v4.1-flash](models/deepseek-v4.1-flash.md) | active | 2026-11-28 | 0.02410233 USD |
| [iceman-contributor-free](models/iceman-contributor-free.md) | active | 2026-11-28 | 未確認（使用実績なし） |

## deprecated（選択禁止）

2026-12-01 に Go プランでの利用不可を確認したモデル。選択すると 410 `ModelDeprecated` または 400 `server_error` を返す。

| モデル | 廃止日 | 後継 | 根拠 |
| --- | --- | --- | --- |
| [hy4-flash-free](models/hy4-flash-free.md) | 2026-12-01 | `hy4-flash`（`-free` 無し） | 400 `server_error`（Go 非収録）と Go `/models` |
| [hungerg-free](models/hungerg-free.md) | 2026-12-01 | [step-5](models/step-5.md)（有料） | ターン失敗 410 とプロバイダ応答 |

## candidate（未登録）

カタログやコミュニティ情報で見つかったが、サブエージェント設定に未登録のモデル。
ここからはモデルを選ばない。`swarm-research` で調査してレコードを作成してから評価する。

| [console-google/gemini-2.5-flash-lite](models/console-google-gemini-2.5-flash-lite.md) | active | 2026-11-30 | 未確認（無料枠の候補、実測なし） |
| [console-nvidia/nemotron-3-nano-omni-30b-a3b-reasoning](models/console-nvidia-nemotron-3-nano.md) | active | 2026-11-30 | 未確認（NIM 無料条件は未検証） |
| [console-nvidia/nemotron-3.5-lightning-30b-a3b](models/console-nvidia-nemotron-3.5-lightning.md) | active | 2026-11-30 | 未確認（NIM 無料条件は未検証） |
| [opencode-go/step-5](models/step-5.md) | candidate | 2026-12-01 | 1 / 2.7 USD per 1M（公式カタログ値、実測なし） |

`list_subagent_models` の provider は `console-google` / `console-nvidia` で、
DSH の GUI（プラグイン → サブエージェント → エージェントが選択可能なモデル）から
追加すると即時に全セッションへ反映される。`cordis.patch.yml` を直接書いても
実行中プロセスには反映されないため、GUI 編集を主手段とすること。

無料ティア・クオータはいずれも未検証。実リクエストの cost_usd と 429 を記録してから
「0 USD」と断定する。

## archived（非参照）

[アーカイブ一覧](archive/index.md) を参照。
アーカイブ済みのモデルは選択してはならない。
