# MCP 設定の同期とハーネス別の反映

正本は `~/.agents/mcp.json`。`servers.<name>.harnesses.<opencode|dsh>` が各ハーネスのネイティブ表現を持つ。
ハーネス側の変更は、正本と実ファイルの両方を同じ変更で揃える。

## 同期と検証

```bash
rust-script ~/.agents/bin/mcp-sync.rs --check       # opencode.jsonc との差分
rust-script ~/.agents/bin/mcp-sync.rs --check-dsh   # DSH プロファイル（web / agentrouter）
rust-script ~/.agents/bin/mcp-sync.rs --emit-dsh    # 生成のみ。適用は別途
```

- 差分が出ても、既存の乖離（timeout や command の表記差）を一括で直さない。今回触ったサーバー分だけ合わせる。
- 新規サーバは `--check` / `--check-dsh` の両方が通ることを確認する。

## opencode

- 設定: `~/.config/opencode/opencode.jsonc` の `mcp.servers`。
- 追加: `opencode mcp add <name> -- <command> <args...>`（グローバルは `--global`）。
- 状態: `opencode mcp list`（`connected` / `needs authentication`）。
- OAuth: `opencode mcp auth <name>`。ブラウザでの承認が必要。
- local の `command` は配列で書く。設定変更は実行中セッションへホットリロードされる。
- ツールがカタログに出ない場合は 401/402 を疑い、`~/.local/share/opencode/log/opencode.log` を見る。

## DSH

- プロファイル: `~/.dsh/profiles/<name>/cordis.patch.yml`（`web` / `agentrouter` / `headless` / `trial` / `webtest`）。
- dsh 表現のキー: `serverName` / `transport` / `command` / `args` / `toolCallTimeoutMs` / `failOnStartupError`。
- 検証: `dsh --profile <name> --dump-config`。これは実際のローダでパースするため、YAML パーサ単体より確実。
- 反映: `systemctl --user restart dsh-web-agentrouter.service`。
  この unit は `DSH_HOME=~/.dsh` の `web` プロファイルを動かす。unit 名と中身は一致しない。
- `~/.dsh/cordis.patch.yml` は全プロファイル共通の追加パッチ。壊れていると `--dump-config` も起動も失敗する。

## Tavily の認証

- `X-Tavily-Access-Mode: keyless` ヘッダーで API キー無しでも一部ツールが使える（crawl / map / research はキーが必要）。
- opencode は OAuth でも接続できる（`opencode mcp auth tavily-mcp`）。認証が壊れたら `rm -rf ~/.mcp-auth`。

## ルーティング

- 外部検索 MCP: `context7`（ライブラリ公式）→ `exa`（一般 Web）→ `tavily`（整形済み）
  → 補助: `github` / `web_fetch` / `jarvis`。
- 検索結果は出典・鮮度を確認し、compile/lint/test の代替にしない。

## rustxng

- 私的利用は `--profile full` のみ許可する（2026-12-03 に検索・本文取得・フィルタ・
  ページングを実測して確認）。
- 外部公開する場合は `full` を使わない。`--profile standard` に契約済み検索 API
  （`braveapi` / `exaapi` / `kagi`）またはローカル索引を追加して構成する。
- `standard` 単体は一般 Web 検索として実用性が低い（Wikimedia 中心）ことを前提とする。

## 落とし穴

- YAML の `!!js` にバッククォート式を裸で書かない。`!!js '`...`'` と単一引用で囲む。
- `.env` / `*.env` はエージェントの read / edit / bash 権限で拒否される。キー名だけを見たい場合も本文を出さない。
- token 方式の cloudflared は ingress がダッシュボード管理。ローカルの `config.yml` に ingress を書いても効かない。
- MCP サーバはセッション / ディレクトリ単位で起動する。同一サーバが複数プロセス常駐しうる。
