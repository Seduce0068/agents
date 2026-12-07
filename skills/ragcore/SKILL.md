---
name: ragcore
description: ローカル RAG（ragcore CLI）でコーパスの投入・検索・評価・診断を行う。Use when RAG の検索、投入、評価、または設定の診断が必要なとき。
---
# RAG（ragcore）

`~/.local/bin/ragcore`（実体: `~/document/deepseek-harness/default-workspace/rag_poc/ragcore/target/release/ragcore`）を使う。

## いつ使うか

- 手元のコーパスから根拠を検索したい（大量の文書を丸ごと読む代わりのトークン節約）
- コーパスの投入・再インデックス、検索品質の評価、設定の診断

## 基本手順

1. まず `ragcore doctor` で設定・Qdrant・embedding エンドポイントの健全性を確認する。
   - `embedding endpoint is unreachable` と出たら、ローカル embedding サーバ（llama-server）を起動してから再実行する。
2. 検索: `ragcore query "質問"`（`--top-k`、`--mode hybrid|...`、`--collection` で調整）
3. 投入: `ragcore ingest`（対象コーパスは設定に従う）
4. 評価: `ragcore evaluate`（qrels 使用）、比較は `ragcore compare`
5. 実効設定の確認: `ragcore config`（秘密値は伏せられる）

## 注意

- 秘密値は表示しない。設定ファイルやトークンを echo しない。
- `ragcore init` は `.env` を生成するため、既存設定を上書きしないか事前に確認する。
- Qdrant のコレクションが多数残っている場合は `ragcore stats` で確認し、整理は明示承認を得てから行う。
