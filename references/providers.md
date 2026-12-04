---
type: Reference
title: "プロバイダ・ハーネス接続の現状（2026-12-04）"
description: "opencode、DSH、Antigravity、ZCode、Qoder、DeepAI のモデル提供元・認証・指示投入方法と検証コマンド"
tags:
  - providers
  - models
  - opencode
  - dsh
  - antigravity
generated:
  by: opencode
  at: "2026-12-04T19:40:00+09:00"
status: draft
---

## 原則

- 秘密値は設定ファイルと secret ファイルにだけ置き、会話・引数・ログへ出さない。
- モデル ID は入れ替わる。使う前に `opencode models` と各 CLI の `models` で実在を確認する。
- 無料モデルはレート制限・廃止・品質変動がある。常用は有料の安定モデル、探索・要約・下書きは無料モデルへ寄せる。
- ハーネスごとに認証経路が違う。同じ API キーが全ハーネスで使えるとは限らない。

## opencode

設定: `~/.config/opencode/opencode.jsonc`
秘密: `~/.config/opencode/.env`、`~/.config/opencode/secrets/*.key`

### 使えるプロバイダ（確認済み）

| プロバイダ | 認証 | 確認 |
| --- | --- | --- |
| `opencode`（Zen） | OpenCode アカウント | `opencode models` に 10 モデル |
| `nvidia` | `NVIDIA_API_KEY`（NVIDIA NIM） | `/v1/models` 200 |
| `google` | `secrets/gemini.key`（Gemini API） | `v1beta/models` 200 |
| `amd` | `secrets/radeon.key`（未設定） | キー待ち |
| `logfare` | `secrets/logfare.key`（未設定） | キー待ち |
| `zai` | `ZAI_API_KEY` | 24 モデル |
| `ollama-cloud` | `OLLAMA_CLOUD_API_KEY` | `ollama-cloud/beam` |

### 無料モデル（opencode Zen）

`opencode models | grep '^opencode/'` で確認する。2026-12-04 時点:

- `opencode/deepseek-v4.1-flash-free`（既定の軽量処理に採用）
- `opencode/big-pickle`
- `opencode/flint-40b-free`
- `opencode/hy4-flash-free`
- `opencode/iceman-free`
- `opencode/mimo-v2.6-flash-free`
- `opencode/nemotron-3.5-lightning-free`
- `opencode/nemotron-3.5-super-vl-free`
- `opencode/seaglass-alpha-free`
- `opencode/tidepool-alpha-free`

### 設定済みの使い分け

- `small_model`: `opencode/deepseek-v4.1-flash-free`（タイトル・要約）
- `free-explore` サブエージェント: `opencode/deepseek-v4.1-flash-free`（読み取り専用の探索）
- `gemini-researcher` サブエージェント: `google/gemini-3.6-flash`（調査・要約、Web 参照可）
- `nvidia-reviewer` サブエージェント: `nvidia/moonshotai/kimi-k3.1-pro`（独立レビュー）

`google/gemini-3.8-flash` と `google/gemini-flash-latest` は 2026-12-04 時点で高需要のため
リトライが続いた。`google/gemini-2.5-flash-lite` と `google/gemini-3.6-flash` は動作確認済み。

### 検証

```bash
opencode models | grep -E '^(opencode|nvidia|google|amd|logfare)/'
opencode run -m opencode/deepseek-v4.1-flash-free "Reply with exactly: FREE_OK"
opencode run -m nvidia/moonshotai/kimi-k3.1-pro "Reply with exactly: NVIDIA_OK"
opencode run -m google/gemini-2.5-flash-lite "Reply with exactly: GEMINI_OK"
~/.config/opencode/scripts/check-providers.sh
```

## Gemini API のクレジット

- `google` プロバイダは `secrets/gemini.key` の API キーで動作する。
- クレジット消費は、キーに紐づく Google Cloud プロジェクトの請求設定に依存する。
  請求先が有効なら Cloud クレジット・有料枠から引かれ、未設定なら AI Studio の無料枠の範囲で動く。
- 2026-12-04 時点で、Gemini API が有効かつ請求有効なプロジェクトが 1 つある
  （`gen-lang-client-0742085763`、請求先 `011760-C91E62-13C465`）。キーがこのプロジェクト所属なら
  有料枠・クレジットから引かれる。キー単体から所属プロジェクトは判定できないため、残高は
  Cloud コンソールで確認する。
- 無料枠の上限・対象モデルは変わる。高頻度・長文は有料枠か別プロバイダへ逃がす。

## DSH（DeepSeek Harness）

設定: `~/.dsh/cordis.patch.yml`、`~/.dsh/profiles/*`
秘密: `~/.config/opencode/dsh.env`（systemd）、`~/.dsh/.env`（headless）

### 指示の出し方

```bash
# 1 回だけ実行して結果を表示
dsh --profile headless "run the tests and report failures"

# JSON イベントで受ける
dsh --profile headless --json "review the diff"

# 継続・権限指定
dsh --profile headless --session-id <id> "continue"
dsh --profile headless --permission-mode workspace-write "fix the failing test"

# ラッパー
~/.config/opencode/scripts/dsh-task.sh "run the tests"
```

opencode のスラッシュコマンド `/dsh <指示>` からも呼べる。

### プロバイダ

`cordis.patch.yml` の `llm-pi-ai` に `opencode-go`、`console-nvidia`、`console-google`、
`console-openrouter`、`ollama-cloud`、`nvidia`、`zai`、`orcarouter`、`google`、`amd`、
`logfare` が定義済み。`amd` と `logfare` は `RADEON_API_KEY` / `LOGFARE_API_KEY` の設定で有効になる。

## Antigravity

CLI: `agy`（`/home/koppe/.local/bin/agy`）、GUI: `/opt/antigravity/antigravity`

### Antigravity への指示の出し方

```bash
agy -p "review the diff in this repo" --output-format text
agy -p "plan the change" --model gemini-4-neon-high
agy --mode plan -p "..."
agy models
agy usage
```

- `--print` / `-p` で非対話実行。`--output-format json|stream-json` で機械可読。
- `acp` サブコマンドで Agent Client Protocol の stdio サーバになる。
- ラッパー: `~/.config/opencode/scripts/agy-task.sh "..."`（既定 `--mode plan`、
  編集許可は `AGY_MODE=accept-edits`）
- opencode のスラッシュコマンド `/agy <指示>` からも呼べる。

## Google Colab CLI と Colab 上の Antigravity CLI

- Colab の全プラン（無料含む）に **Antigravity CLI (`agy`)** が標準搭載された。
  ノートブックのターミナルで `agy` を起動すると、セルを追加・編集・実行する。
- 2026-12-04 に実測: Colab ランタイムの `agy` は **1.5.5**。`colab --auth=adc` で
  ADC 認証が通り、CPU セッションの作成・実行・停止まで確認した。
- ローカルから GPU/TPU を借りるには **Colab CLI** を使う（`google-colab-cli`）。
  導入済み: `colab 0.8.0`。スキル: `~/.agents/skills/colab-operator/SKILL.md`。

```bash
# 使い捨て GPU ジョブ
colab run --gpu T4 train.py

# セッションを維持
colab new -s gpu --gpu T4
colab exec -s gpu -f script.py
colab ssh -s gpu -- nvidia-smi
colab stop -s gpu
```

- 認証は初回にブラウザ OAuth（`colab sessions`）。エージェント主体なら ADC:

  ```bash
  gcloud auth application-default login \
    --scopes=openid,https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/userinfo.email,https://www.googleapis.com/auth/colaboratory
  colab --auth=adc sessions
  ```

- GPU は T4 / L4 / G4 / H100 / A100、TPU は v5e1 / v6e1。アカウントの entitlement に依存する。
- 使い終わったら必ず `colab stop -s <name>`。`colab run` は自動で停止する。
- Colab 上の `agy` をローカルから使う場合は、セッション内で
  `colab ssh -s <name> -- agy -p "..."` を実行する（Colab 側の認証に従う）。
  SSH が使えない場合は IPython の `!` 経由:

  ```bash
  echo '!agy --version' | colab --auth=adc exec -s <name>
  ```

- 注意: `agy` の対話 TUI は `colab exec` では動かない。1 回限りの `-p` か、
  人間が `colab ssh -s <name>` で入って使う。

## ZCode

CLI: `zcode`（`zcode-app-cli 4.0.0-51`）

- 導入済み（`zcode-app-cli 4.0.0-51`、runtime `0.18.0`）。
- `zcode doctor` は設定を読むが、モデルアクセスは未設定。`ZAI_API_KEY` を渡すと認証は通るが、
  モデル未選択で止まる。`zcode login zai` のブラウザ認証でプロバイダ設定を作る必要がある。
- `-p` は非対話。`--model` は `provider/model` 形式のみ受け付ける。
- 2026-12-04 時点では `zai/...` 形式を拒否したため、認証後のプロバイダ設定を確認する。

## Qoder

CLI: `qodercli` / `qoder`（`@qoder-ai/qodercli 1.1.105`）

- 導入済み。`qodercli auth status` は「Not logged in」。
- `qodercli` を起動して `/login` するか、ブラウザ認証を完了させる。
- 非対話は `-p` / `--print`。

## DeepAI

- API は `api-key` ヘッダの独自形式で、OpenAI 互換の chat completions ではない。
- API 利用は DeepAI Pro 以上。画像・動画・編集などが中心。
- DeepAI Code（GUI）は GLM 5.3 Flash や GPT-6 Luna などの高速モデルを無料枠で使える。
  さらに ChatGPT / Claude / Cursor / Grok / OpenCode / Antigravity のアカウントを接続できる。
- インストール済み: `~/Applications/DeepAI-Code-0.3.56-x86_64.AppImage`（GUI、ログイン必要）
- キー: `~/.config/opencode/deepai.key`、`DEEPAI_API_KEY`。
- opencode のチャットプロバイダとしては登録しない。画像生成など用途別に呼ぶ。

## キー設定（AMD / Logfare）

### AMD Radeon Cloud Token Factory

1. `https://developer.amd.com.cn/` にサインインする（中国サイトのみ）。
2. コンソールで **Token Factory** を開く。
3. **Your API key** カードの **Show key** / **Copy** で `rc-` から始まるキーを取得する。
4. Base URL は `https://developer.amd.com.cn/radeon/api/v1`。モデルは `DeepSeek-V4.1-Flash`、
   `DeepSeek-V4-Flash`、`Qwen3.8-27B`。
5. Token Factory は無料だが、毎分・同時接続・日次ポイント上限がある。上限は北京時間 00:00 にリセット。
   本番利用は不可。

### Logfare

1. `https://logfare.ai/register` でユーザー名とパスワードを登録する（メール不要、即時発行）。
2. 表示された API キーをコピーする。
3. Base URL は `https://logfare.ai/v1`、モデルは `logfare/auto`。
4. **全リクエストがログされ、PII 除去後に内部評価データへ使われ得る**。機密・個人情報を送らない。
   同意しない場合は `/consent` でオプトアウトする。

### 設定と確認

```bash
~/.config/opencode/scripts/set-provider-keys.sh
~/.config/opencode/scripts/check-providers.sh
```

キーは会話に貼らず、スクリプトのプロンプトへ入力する。

`set-provider-keys.sh` は入力をエコーせず、以下へ書く。

| 対象 | 書き込み先 |
| --- | --- |
| opencode | `secrets/radeon.key` / `secrets/logfare.key` |
| DSH systemd | `~/.config/opencode/dsh.env` |
| DSH headless | `~/.dsh/.env` |

## 既知の注意

- `opencode` の古い `agents.json` には `openrouter/freecoder`、`nvidia/deepseek-ai/deepseek-v4.1-flash`、
  `opencode-go/beam-free` など、opencode 側の一覧に無い ID がコメントとして残っている。
  実際に使う前に `opencode models` で確認する。
- 無料モデルは予告なく 410 / 429 を返す。失敗時は有料の安定モデルへ切り替える。
- サブエージェントのモデルは生成元 `~/.agents/harness/opencode/agents.json` が正本。
  `~/.config/opencode/agents/*.md` を直接編集しない。
