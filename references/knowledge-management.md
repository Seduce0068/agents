---
type: Reference
title: "ナレッジ管理は Markdown を正とし、Obsidian と Gemini Notebook を用途で分ける"
description: "Obsidian と Gemini Notebook（旧 NotebookLM）を、正本・閲覧・調査の役割に分け、この環境の knowledge リポジトリへ接続する"
tags:
  - knowledge
  - obsidian
  - gemini-notebook
  - workflow
generated:
  by: opencode
  at: "2026-12-04T23:10:00+09:00"
status: draft
---

## 出典

- ベク (@beku_AI) の投稿
  （<https://x.com/beku_AI/status/2128773552266744096>）
- 今野健介「ObsidianとGemini Notebook、どっちを使う？天才の使い分け」
- Gemini Notebook 公式（<https://notebook.google/>、旧 NotebookLM）
- Google Workspace Updates「Transform your notes and research into dynamic
  tools with Gemini Notebook」（2026-11-18）

## 結論

**正本は Markdown + git。Obsidian は任意のクライアント、Gemini Notebook は
一時的な調査ワークスペースとして使う。**

- Obsidian を正本にしない。`.obsidian/` の設定・プラグイン・キャッシュが
  リポジトリを汚し、環境ごとに挙動が変わる。
- Gemini Notebook を正本にしない。ソースは notebook 内に閉じ、恒久的な
  リンク・版管理・差分レビューの対象にならない。
- Gemini Notebook の出力は、根拠を確認して Markdown へ移す。移した時点で
  git の履歴とレビューの対象になる。

## 比較

| 観点 | Markdown + git | Obsidian | Gemini Notebook |
| --- | --- | --- | --- |
| 正本性 | 高い（差分・履歴） | 高い（ローカルファイル） | 低い（notebook 内） |
| 可搬性 | 高い | 高い（Markdown） | 低い（Google 依存） |
| AI  grounding | 自前で組む | プラグイン次第 | 強い（出典付き回答） |
| 引用 | 自分で書く | 自分で書く | 自動で付く |
| 音声・動画・サイト化 | 不可 | プラグイン次第 | 可能 |
| 秘密情報 | ローカルで制御 | ローカルで制御 | クラウドへ送信 |
| 自動化 | git / CI / CLI | プラグイン依存 | API は限定的 |
| 長期の保守 | 容易 | プラグイン更新に依存 | サービス仕様に依存 |

## 使い分け

### Markdown + git を使う

- 残す結論、設計、ADR、Runbook、法務メモ。
- レビューと差分が必要なもの。
- 秘密情報・個人情報を含むもの。
- 外部へ出したくないもの。

### Obsidian を使う

- Markdown リポジトリを**読む・繋ぐ**ためのクライアント。
- グラフ、バックリンク、デイリーノート、Canvas を補助的に使う。
- 使う場合も `.obsidian/workspace*.json` は共有しない。
- プラグインは最小限にし、正本の変換はしない。

### Gemini Notebook を使う

- 数十件の PDF・Web・議事録をまとめて読み、出典付きで質問する。
- 音声 Overview、学習ガイド、インタラクティブなサイト化。
- 一時的な調査。結論は Markdown へ書き戻す。
- 機密・要配慮個人情報は入れない。

## ワークフロー

1. **収集**: 原本 URL・PDF・議事録を集める。
2. **調査**: Gemini Notebook に投入し、出典付きで質問する。
3. **検証**: 引用元を原典で確認する。Notebook の要約だけを信じない。
4. **執筆**: `type: Note` / `Report` の Markdown に、結論・根拠・
   未確認事項を分けて書く。
5. **記録**: `resource` キーか `参照` セクションに原典 URL を残す。
6. **レビュー**: markdownlint、リンク切れ、出典の再確認。
7. **コミット**: 1 論理変更 1 コミット。`log.md` に 1 行。

## アンチパターン

- Notebook の回答をそのまま正本にする。
- Obsidian のプラグイン設定をリポジトリへコミットする。
- Notebook に機密情報を入れて、あとで消す。
- 出典を確認せず、引用だけをコピーする。
- 同じ内容を Obsidian、Notebook、memory MCP、todo に重複させる。

## この環境へのマッピング

| 用途 | 置き場 |
| --- | --- |
| 正本の知識 | `knowledge/`、`docs/`（OKF Markdown） |
| 政策・法務メモ | `Policy_discussion_casualconversation/notes/` |
| 法令の改正履歴 | `work/houritsu` + `policy-law` スキル |
| 過去セッションの recall | `~/.config/opencode/scripts/session-search.py` |
| 安定した判断のキャッシュ | memory MCP（L0） |
| 一時的な調査 | Gemini Notebook（クラウド、機密不可） |

## 注意

- Gemini Notebook のソース数・プラン・対応機能は変わる。利用前に公式で確認する。
- Notebook の引用は、原典の該当箇所まで戻って確認する。
- クラウドへ送った時点で、削除しても完全消去を保証できない前提で扱う。
- Obsidian を使う場合も、正本はあくまで Markdown ファイル群とする。
