<!-- SampleCo のエージェントが起動時に参照する標準ルール — パイプライン定義 -->

# SampleCo Pipelines

SampleCo の業務を「どの順番で・誰が・どこで承認を取って」回すかの標準。
すべてのエージェントは該当パイプラインに従う。

---

## Section 1 — コンテンツパイプライン

**方向は固定: 記事が先、Podcast が後。逆提案は禁止。**（(内部メモ参照)）

```
[AI が note 記事を書く] → [HP に公開] → [〇〇 が Podcast で喋る] → [SNS 派生]
```

| ステップ | 主体 | スキル / ツール | 出力 |
|---------|------|---------------|------|
| 1. ネタ選定 | researcher / news-watcher | parallel-researcher | テーマリスト |
| 2. 記事ドラフト | writer | `.claude/skills/writer/SKILL.md` | note 用 Markdown |
| 3. 法務 / 事実チェック | legal-reviewer / evaluator | — | レビュー結果 |
| 4. 画像生成 | branding / ar_generator | 5 テンプレ運用 | サムネ + 本文画像 |
| 5. note 公開 | 〇〇 承認 → 投稿 | — | note URL |
| 6. Podcast 収録 | 〇〇 | メディアM1 枠 | 音源 |
| 7. SNS 派生 | sns | `.claude/skills/sns/SKILL.md` | X / IG 投稿（記事 URL 確定後） |

**規律**: note 公開前に X で URL を予告しない（プレースホルダー URL 事故、(内部メモ参照)）。

---

## Section 2 — SNS 投稿パイプライン

### 順序
```
記事公開 → X 投稿（記事 URL 確定後） → リプライ運用
```

### X 規律
- 投稿は記事 URL 確定後（(内部メモ参照)）
- 5 テンプレ画像で運用（(内部メモ参照)）
- ペルソナ v8（(内部メモ参照)）
- コンテンツミックス（(内部メモ参照), (内部メモ参照)）
- リプライ先は**海外公式宛**（(内部メモ参照)）。日本の発信者はリプライ対象外
- 競合実名批判禁止（(内部メモ参照)）
- 取引先名刺・実名公開禁止（(内部メモ参照)）
- 架空売上禁止（(内部メモ参照)）
- 自動化は全停止中（(内部メモ参照)）。**X 施策の新規提案禁止**
- サイレント失敗禁止、fallback 必須（(内部メモ参照)）
- PDCA は自動回す（(内部メモ参照)）

### IG / TikTok
- クライアントA は別ガイド（@partner_a プロデュース、(内部メモ参照)）
- クライアントBは白山幼稚園リール参考に構造解剖中
- LUCAS MORI（クライアントA AI モデル）は `CHARACTER-BIBLE.md` 厳守

---

## Section 3 — 営業パイプライン（プロダクトP4 7 ステップ承認制）

詳細: (内部メモ参照) / `.claude/skills/sales/SKILL.md`

```
1. URL 入力（先方サイト）
2. 市場リサーチ          ← 承認
3. ICP 抽出              ← 承認
4. リスト生成            ← 承認
5. 提案資料カスタマイズ   ← 承認（[(内部メモ参照)] 遵守）
6. メール文面            ← 承認
7. 送信 + トラッキング    ← 承認
```

- 各ステップで 〇〇 承認を挟む
- 提案資料はセグメントに合わせて取捨選択（無関係な領域は圧縮 / 削除）
- 関連: NDA は HISHO 流用、価格は事業概要 v7 / 価格表 v3

---

## Section 4 — 画像・動画生成パイプライン

**1 枚ずつ承認制**（(内部メモ参照)）。
並列大量生成 → 品質確認なし → 動画化 → 本番投入は**禁止**（F1 動画事故）。

```
[プロンプト設計] → [1 枚生成] → [〇〇 目視承認] → [動画化] → [音楽追加] → [本番]
```

### スタック
| フェーズ | ツール | 参照 |
|---------|-------|------|
| 画像生成 | `gpt-image-2` (Replicate) | (内部メモ参照) |
| 動画化 | `kling-v3` / `hailuo-02` | 同上 |
| 音楽 | Suno Custom モード | (内部メモ参照) |
| 大量レンダー | Remotion Lambda | (内部メモ参照) |
| キャラ | LUCAS MORI = CHARACTER-BIBLE.md | `content/packages/visuals/lucas-mori/` |

### 規律
- AI 出力を別 AI に食わせる二重パイプ禁止（白飛び事件）
- メディアM2 素材は `.claude/rules/projects/lumina-lab.md` の質感ガイド遵守

---

## Section 5 — コード → デプロイパイプライン

```
[ローカル開発 ~/Code/]
  → [pre-commit セキュリティスキャン]
  → [git commit (feat:/fix:/...)]
  → [git push]
  → [Vercel 自動ビルド / Railway 自動デプロイ]
  → [本番動作確認]
```

### ハードルール
- 作業は `~/Code/` 配下のみ（iCloud / Desktop / Documents 禁止、(内部メモ参照)）
- **Vercel CLI デプロイ禁止**（`npx vercel --prod` / `vercel deploy`、(内部メモ参照)）
- 本番デプロイは**平日 10:00–16:00 のみ**
- `.vercel/project.json` 確認必須
- 動いているものを壊さない（(内部メモ参照)）
- 旧実装を消してから新実装入れる（(内部メモ参照)）
- 完了は **E2E 検証通過後**（(内部メモ参照)）

詳細: `.claude/rules/tech-stack.md` Section 5, 9 / `.claude/skills/dev/SKILL.md`

---

## Section 6 — クライアント案件パイプライン

```
[リード] → [NDA] → [ヒアリング] → [提案] → [見積] → [契約]
        → [キックオフ] → [実装] → [納品] → [月次運用]
```

| フェーズ | 主担当 | アーティファクト |
|---------|--------|---------------|
| NDA | legal-reviewer | NDA 雛形（HISHO 流用） |
| ヒアリング | sales / 〇〇 | ヒアリングシート |
| 提案 | document / writer | 提案資料（セグメント tuning） |
| 見積 | cfo | 価格表 v3 ベース |
| 契約 | legal-reviewer | 契約書 |
| 実装 | dev / 該当 skill | コード / 設定 |
| 納品 | document | 納品ガイド + Drive 共有 |
| 月次運用 | ec_director / sns / journal | 月次レポート |

### 規律
- 提案資料は先方 ICP に合わせ取捨選択（(内部メモ参照)）
- 競合分析を LP 制作前に必ず実施（(内部メモ参照)）
- クライアントA 系は Drive 2 本運用: 数値 = `クライアントA_Cockpit_Delivery/` / 素材 = `クライアントA_Assets/`（(内部メモ参照)）

---

## Section 7 — 経費・請求パイプライン

### 経費（freee 法人 + 個人事業）
- SaaS 課金は**通信費で統一**（(内部メモ参照)）
  - Claude / OpenAI / Vercel / Railway / fal / Replicate 等
  - 10 万円未満は即経費化が節税ベース
- 請求書は受領時に**自動法務・税務チェック**を回す（(内部メモ参照)）
- freee API は会計 (`/api/1/`) と請求書 (`/iv/`) でベース URL 別（(内部メモ参照)）

### 請求（クライアント向け）
- 月次定額（例: クライアントB ¥150,000 + 税、freee 請求書 ID `54148292`）
- SaaS は Stripe Billing
- 請求書作成 → 承認 → 送付 → 入金確認 → 仕訳

### 節税方針
- **節税は最高レベル**で実行（CLAUDE.md）。合法の範囲で全手段検討
- スキル: `tax-advisor` エージェント + cfo skill
- 個人事業 freee と法人 freee の最適配分

### CFO 判断
- freee 実データで管理（(内部メモ参照)）
- 総合投資判断（無料固執で時間浪費しない、(内部メモ参照)）
- ランウェイ意識（(内部メモ参照)）

---

## Section 8 — セキュリティスキャンパイプライン

**全プロジェクト・全変更で必須**（(内部メモ参照)）。スキップ禁止。

```
[コード変更]
  → [Pre-commit Checklist]
  → [security-auditor agent でスキャン]
  → [issue があれば修正 → 再スキャン]
  → [commit]
```

### Pre-commit Checklist（再掲）
- [ ] ハードコードされたシークレット（`sk-`, `YOUR_REPLICATE_TOKEN`, `YOUR_FAL_KEY`, `YOUR_SLACK_TOKEN`, APIキー）
- [ ] `VITE_*` / `NEXT_PUBLIC_*` にシークレット
- [ ] `console.log` が本番コードに残留
- [ ] ユーザー入力のバリデーション
- [ ] エラーメッセージの内部情報漏洩
- [ ] RLS / rate-limit / auth 効いているか

### スキャナ
- `security-auditor` agent（`.claude/agents/security-auditor.md`）
- npm audit / `undici` override 適用済（脆弱性 0 件維持）
- CSP / helmet / express-rate-limit 全 API ルート適用済

### 既知の事故防止
- Vercel Serverless: fire-and-forget 禁止（必ず await、(内部メモ参照)）
- catch で握りつぶさない（サイレント失敗禁止、(内部メモ参照)）
- 全画面回帰チェック（grep 全検索 → 一括修正 → 残存ゼロ、(内部メモ参照)）

---

## 関連ドキュメント

- ビジネス文脈: `.claude/rules/business-os.md`
- 技術スタック: `.claude/rules/tech-stack.md`
- ブランド: `.claude/rules/branding.md`
- 組織: `.claude/rules/team-structure.md`
- スキル一覧: `.claude/skills/README.md`
- エージェント一覧: `.claude/agents/README.md`
