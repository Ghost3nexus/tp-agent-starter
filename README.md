# tp-agent-starter ── SampleCo AI実装カレッジ S3 学習用クローン

> **何これ**: SampleCo が実際に使っている `.claude/` (AI 社員 60 体超のオペレーション環境) を、**学習用に sanitize したクローン**。
> S3 (Claude Code 体験回) で受講者に配布する。

---

## 想定する使い方 (S3 当日のフロー)

```
1. このフォルダをダウンロード (ZIP) or git clone
2. Claude Code (Desktop App) で "Open Folder" → このフォルダを選ぶ
3. CLAUDE.md と MEMORY.md を読む
4. .claude/agents/ と .claude/skills/ の中身を眺める
5. 編集ガイド/01-04 を読みながら、どこを書き換えるか決める
6. CLAUDE.md か agent.md か SKILL.md のどれか 1 つを 1 箇所書き換える
7. 自分の業務文書 (伏字版) を 1 本食わせて、出力を output.md に保存する
```

## このリポジトリの主軸

「業種別エージェントを新規で作る」のではなく、
**SampleCo の本物の skills 38 個 + agents 13 体 + rules + MCP + harness を sanitize して渡し、
"どこを書き換えれば自社用になるか" を学ぶ** ── これが当日の学習設計。

## フォルダ構成

```
tp-agent-starter/
├── CLAUDE.md                     ← SampleCo のルール (sanitize 版・★ここを書き換える)
├── MEMORY.md                     ← 引継ぎノートの空テンプレ (★ここに自分のことを書く)
├── README.md                     ← この説明書
├── 編集ガイド/                    ← 当日触る "編集ポイント" の見開き 4 種
│   ├── 01_CLAUDE_mdの読み方と書き換え.md
│   ├── 02_agent_mdの読み方と書き換え.md
│   ├── 03_SKILL_mdの読み方と書き換え.md
│   └── 04_MCPとharnessの説明.md
├── samples/                       ← 業種別ダミー文書 (秘書/医師/不動産/顧問)
│   ├── secretary/
│   ├── doctor/
│   ├── realtor/
│   └── advisor/
└── .claude/
    ├── agents/                    ← SampleCo 本物 13 体の sanitize 版 (★ここから選んで書き換える)
    │   ├── README.md
    │   ├── browser-driver.md
    │   ├── council.md
    │   ├── debugger.md
    │   ├── devils-advocate.md
    │   ├── evaluator.md
    │   ├── legal-reviewer.md
    │   ├── news-watcher.md
    │   ├── parallel-researcher.md
    │   ├── planner.md
    │   ├── pmf-evaluator.md
    │   ├── researcher.md
    │   ├── security-auditor.md
    │   └── tax-advisor.md
    ├── skills/                    ← SampleCo 本物の主要 12 個 (38 個から絞り込み)
    │   ├── README.md
    │   ├── cfo/SKILL.md
    │   ├── document/SKILL.md
    │   ├── journal/SKILL.md
    │   ├── legal/SKILL.md
    │   ├── marketing/SKILL.md
    │   ├── news/SKILL.md
    │   ├── research/SKILL.md
    │   ├── sales/SKILL.md
    │   ├── sns/SKILL.md
    │   ├── tax/SKILL.md
    │   ├── time_manager/SKILL.md
    │   └── writer/SKILL.md
    ├── rules/                     ← SampleCo 本物 5 本の sanitize 版
    │   ├── business-os.md
    │   ├── branding.md
    │   ├── pipelines.md
    │   ├── team-structure.md
    │   └── tech-stack.md
    ├── settings.json              ← harness 雛形 (読むだけ)
    ├── _optional_industry_examples/  ← 補助: 業種別 4 体テンプレ (SampleCo に無い業種特化例)
    │   ├── secretary-of-diet-member.md
    │   ├── clinic-doctor.md
    │   ├── realtor.md
    │   └── advisor.md
    └── _archive/                  ← SampleCo 固有度が高くて学習に不要な skill (見るだけ)
```

> ⚠️ このリポジトリは **6/1-6/5 の間に 〇〇 がサニタイズスクリプト** (`事前準備/sanitize_script.md`) を走らせて本物の `.claude/` を取り込んだ後の状態を想定しています。現時点ではスケルトンのみ。

## 編集ガイドの読み方

最低限、当日の所要時間 15 分で 4 つ全部に目を通せます:
- **01_CLAUDE_md** ── 一番上の階層
- **02_agent_md** ── 専門部署
- **03_SKILL_md** ── 業務マニュアル
- **04_MCP_harness** ── 外部接続と動作環境 (今日は読むだけ)

## 機微情報の扱い (重要)

このスターターは **SampleCo 本物の sanitize 版**です。受講者が本物の業務情報を貼るときは、
- 患者名 → `〇〇様`
- クライアント名 → `□□社`
- 議員名 → `△△議員`
- 物件住所 → `XX町△丁目`

など必ず伏字化してから貼ってください。詳細: `.claude/rules/` の各ルール。

## このスターターでカバーする業種

| 業種 | おすすめ書き換え先 |
|------|-------------------|
| 議員秘書 | `.claude/skills/journal/SKILL.md` (出力フォーマットを陳情整理に) |
| 医師 | `.claude/skills/document/SKILL.md` (フォーマットを診療メモに) |
| 不動産 | `.claude/skills/writer/SKILL.md` (文体ルールを物件紹介文に) |
| 顧問業 | `.claude/agents/tax-advisor.md` (Persona を顧問先の業種別に) |

業種が違う場合 → `.claude/skills/document/SKILL.md` をコピーして書き換えるのが一番早い。

## ライセンス

学習目的の配布物。商用利用・再配布の場合は SampleCo に確認してください。

— SampleCo / 〇〇
