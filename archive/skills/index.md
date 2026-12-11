# アーカイブ済みスキル索引（archive/skills）

常時コンテキスト肥大化・誤発火を防ぐため `skills/` から退避したスキルの一覧。
現行スキルで対応できない専門作業時のみこの索引を検索し、必要時は `references/tool-lifecycle.md` の手順で元ソースとの鮮度を確認のうえ `skills/` へ復活（`measuring` 戻し）させる。

## Codex / Cursor 専用

| スキル | 用途（要約） | 元ソース |
| --- | --- | --- |
| `automate` | Use this skill to create Codex Automations. | local / bundled |
| `canvas` | A Codex Canvas is a live React app that the user can open beside the chat. You MUST use a ca... | local / bundled |
| `create-hook` | Create Codex hooks. Use when you want to create a hook, write hooks.json, add hook scripts, ... | local / bundled |
| `create-rule` | Create Codex rules for persistent AI guidance. Use when you want to create a rule, add codin... | local / bundled |
| `create-skill` | Create Codex Agent Skills. Use when authoring a new skill or asking about SKILL.md structure. | local / bundled |
| `create-subagent` | Create custom subagents for specialized AI tasks. Use when you want to create a new type of ... | local / bundled |
| `loop` | Run a prompt or skill in this session on a recurring or variable interval (e.g. /loop 5m /fo... | local / bundled |
| `migrate-to-skills` | Convert 'Applied intelligently' Codex rules (.cursor/rules/*.mdc) and slash commands (.curso... | local / bundled |
| `review` | Review code changes with the Bugbot or Security Review subagent. | local / bundled |
| `review-bugbot` | Review code changes with Bugbot subagent. | local / bundled |
| `review-security` | Review code changes with Security Review subagent. | local / bundled |
| `sdk` | Guide users building apps, scripts, CI pipelines, or automations on top of the Codex SDK - T... | local / bundled |
| `shell` | Runs the rest of a /shell request as a literal shell command. Use only when the user explici... | local / bundled |
| `statusline` | Configure a custom status line in the CLI. Use when the user mentions status line, statuslin... | local / bundled |
| `update-cli-config` | View and modify Codex CLI configuration settings in ~/.cursor/cli-config.json. Use when the ... | local / bundled |
| `update-cursor-settings` | Modify Codex/VSCode user settings in settings.json. Use when you want to change editor setti... | local / bundled |

## Azure 専用

| スキル | 用途（要約） | 元ソース |
| --- | --- | --- |
| `airunway-aks-setup` | Set up AI Runway on AKS — from bare cluster to running model. Covers cluster verification, c... | [microsoft/azure-skills](https://github.com/microsoft/azure-skills) |
| `appinsights-instrumentation` | Guidance for instrumenting webapps with Azure Application Insights. Provides telemetry patte... | [microsoft/azure-skills](https://github.com/microsoft/azure-skills) |
| `discover-azure-skills` | Searches the Azure skills catalog and recommends installable agent skills by matching an Azu... | [microsoft/azure-skills](https://github.com/microsoft/azure-skills) |
| `entra-agent-id` | Provision Microsoft Entra Agent Identity Blueprints, BlueprintPrincipals, and per-instance A... | [microsoft/azure-skills](https://github.com/microsoft/azure-skills) |
| `entra-app-registration` | Guides Microsoft Entra ID app registration, OAuth 2.0 authentication, and MSAL integration. ... | [microsoft/azure-skills](https://github.com/microsoft/azure-skills) |
| `microsoft-foundry` | Build, deploy, evaluate, optimize, fine-tune, and manage Microsoft Foundry agents, models, a... | [microsoft/azure-skills](https://github.com/microsoft/azure-skills) |
| `python-appservice-deploy` | Deploy Python (Flask/Django/FastAPI) code to Azure App Service Linux. WHEN: \"Flask App Serv... | [microsoft/azure-skills](https://github.com/microsoft/azure-skills) |

## Tavily 業務特化

| スキル | 用途（要約） | 元ソース |
| --- | --- | --- |
| `tavily-competitor-analysis` | Compare a set of competitors on pricing, plans, usage limits, features, positioning and rece... | [tavily-ai/official-workflows](https://github.com/tavily-ai/official-workflows) |
| `tavily-due-diligence` | Write a due-diligence memo on one company before an investment, acquisition, partnership or ... | [tavily-ai/official-workflows](https://github.com/tavily-ai/official-workflows) |
| `tavily-entity` | Fill in a company, person, or organization for a CRM from the web, using Tavily, including a... | [tavily-ai/skills](https://github.com/tavily-ai/skills) |
| `tavily-lead-gen` | Build a qualified prospect list from an ideal customer profile (ICP), using Tavily. Finds co... | [tavily-ai/official-workflows](https://github.com/tavily-ai/official-workflows) |
| `tavily-list` | Build a deduplicated table of matches for a set, using Tavily. The table is what search retu... | [tavily-ai/skills](https://github.com/tavily-ai/skills) |
| `tavily-literature-review` | Write a sourced literature review from research papers, preprints, working papers and techni... | [tavily-ai/official-workflows](https://github.com/tavily-ai/official-workflows) |
| `tavily-market-research` | Write a sourced market sizing report for a market or industry, using Tavily. Covers size and... | [tavily-ai/official-workflows](https://github.com/tavily-ai/official-workflows) |
| `tavily-meeting-prep` | Write a one-page brief before a sales or partnership meeting with named people at a named co... | [tavily-ai/official-workflows](https://github.com/tavily-ai/official-workflows) |
| `tavily-monitor` | Build a Tavily search or extraction that runs on a cadence, with a saved baseline. Search mo... | [tavily-ai/skills](https://github.com/tavily-ai/skills) |
| `tavily-sdk` | Build production-ready Tavily integrations with best practices baked in. Reference documenta... | [tavily-ai/skills](https://github.com/tavily-ai/skills) |

## 重複・低頻度・強トリガー

| スキル | 用途（要約） | 元ソース |
| --- | --- | --- |
| `build-with-exa` | Build applications and agents with Exa's API: search, contents extraction, answer, Agent API... | [exa-labs/agent-skills](https://github.com/exa-labs/agent-skills) |
| `find-docs` | Retrieves up-to-date documentation, API references, and code examples for any developer tech... | local / bundled |
| `find-skills` | Helps users discover and install agent skills when they ask questions like "how do I do X", ... | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| `modern-web-guidance` | Search tool for modern web development best practices. MANDATORY: Execute FIRST for all HTML... | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) |
| `typst` | Create, compile, and manage Typst documents. Use when writing technical documents, reports, ... | local / bundled |

## ハーネス退役（2026-12-11）

| スキル | 用途（要約） | 元ソース |
| --- | --- | --- |
| `orca-cli` | Orca 管理の worktree・folder context・terminal・automation・埋め込みブラウザを CLI で操作する。 | local / Orca 同梱 |
| `orchestration` | Orca ワーカーへ作業を分割委譲し、monitor・task DAG・ask/reply・decision gate を扱う。 | local / Orca 同梱 |
