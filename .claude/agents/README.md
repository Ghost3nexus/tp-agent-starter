# SampleCo Subagents

Anthropic Claude Code Subagents 仕様準拠（[公式](https://code.claude.com/docs/en/sub-agents)、2026-05 確定版）。

## Subagent とは

独立した context window で動く specialized AI assistant。`.claude/agents/*.md` に YAML frontmatter + Markdown 本文で定義。main 会話の context を汚さず、tool 制限・permission・model・memory を個別設定できる。

**Subagent を使う基準**:

- 出力が大量で main context を汚す（research/news/audit）
- tool 制限や permission 分離が必要（legal/tax/security）
- 独立した memory 蓄積をしたい（evaluator/council）
- background 実行で並列化したい（news/researcher）

それ以外の「手順書・テンプレ展開」は **Skill** を使う（`.claude/skills/` 参照）。

## SampleCo の Subagent 一覧

### 既存 3 体（2026-05-18 構築、Founder's Playbook 系）

| 名前 | model | memory | 用途 |
|---|---|---|---|
| `devils-advocate` | opus | project | 仮説の反証専門。新規事業・pivot・投資判断の前 |
| `pmf-evaluator` | sonnet | project | Sean Ellis + Retention + Effort で PMF 判定 |
| `parallel-researcher` | haiku | なし | 独立 topic を並列リサーチ |

### 再構成 10 体（旧 .claude/skills/ から移行）

| 名前 | model | memory | tools 制限 | 用途 |
|---|---|---|---|---|
| `researcher` | haiku | project | Read/WebSearch/WebFetch/Grep | 案件リサーチ（market/competitor/tech） |
| `news-watcher` | haiku | project | WebSearch/WebFetch | 業界ニュース監視、background 実行可 |
| `evaluator` | sonnet | project | Read/Grep/Glob | 成果物評価、複数観点で品質チェック |
| `council` | opus | project | Read/Grep | 多面 stakeholder 視点でレビュー（CFO/CTO/CMO/法務） |
| `legal-reviewer` | opus | user | Read/WebSearch/WebFetch | 契約・利用規約・法務リスク。user memory（社をまたぐ判断） |
| `tax-advisor` | opus | user | Read/WebSearch/Bash | 節税・freee 連携。最高レベル節税方針 |
| `security-auditor` | sonnet | project | Read/Grep/Bash | コード/インフラのセキュリティ監査 |
| `browser-driver` | sonnet | なし | Bash + chrome-devtools MCP | ブラウザ自動操作（X/SNS/競合調査） |
| `planner` | opus | project | Read/Grep/WebSearch | プロジェクト計画立案（built-in Plan の SampleCo 拡張版） |
| `debugger` | sonnet | project | Read/Edit/Bash/Grep | バグ解析・修正・回帰防止 |

合計 **13 Subagent**。

## ファイルフォーマット

```markdown
---
name: <kebab-case-name>
description: <When Claude should delegate to this subagent>
tools: <comma-separated tool list or omit to inherit>
model: <sonnet | opus | haiku | inherit>
memory: <user | project | local | omit>
background: <true | false>
permissionMode: <default | acceptEdits | plan | etc>
color: <red | blue | green | yellow | purple | orange | pink | cyan>
---

<System prompt body in Markdown>
```

## 重要ポイント

- セッション再起動で読み込まれる（`/agents` 経由なら即反映）
- Subagent は他の subagent を spawn できない（チェーン or Skill 経由）
- memory 設定すると `.claude/agent-memory/<name>/MEMORY.md` に蓄積
- `background: true` は permission prompt 出さない（auto-deny）
- `permissionMode: bypassPermissions` は危険、必要時のみ
- plugin subagent には `hooks`/`mcpServers`/`permissionMode` 不可

## 廃止

- `linx_outbound` → クライアントG 凍結中（[(内部メモ参照)](../rules/projects/linx.md)）のため再構築見送り
