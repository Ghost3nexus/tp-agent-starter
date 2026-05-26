<!-- SampleCo のエージェントが起動時に参照する標準ルール — 技術スタック / 実装規約 -->

# SampleCo Tech Stack

SampleCo の全リポジトリ・全プロダクトで使う技術標準と実装規約。
スキル: `.claude/skills/dev/SKILL.md`, `.claude/skills/dev-content-infra/SKILL.md`, `.claude/skills/superpowers/SKILL.md`。

---

## Section 1 — フロントエンド

### スタック
- **Next.js**（App Router）
- **React** 19 系
- **TypeScript** strict
- **Tailwind CSS**（design tokens は branding.md 準拠）

### 規約
- **Server Components by default**。`'use client'` は明示時のみ
- 状態管理は React 標準 + Server Actions を優先。Redux は不要
- フォームは React Hook Form + Zod
- 画像は `next/image`、フォントは `next/font`

### ディレクトリ慣習
```
src/
  app/        # ルート（page.tsx, layout.tsx）
  components/ # 再利用 UI
  lib/        # api, utils, schema
  middleware.ts
```

---

## Section 2 — バックエンド

### スタック
- **Node.js** 20 LTS+
- **Express** または Next.js Route Handlers
- **Discord.js**（discord-bot）

### Express API 規約
- 共通レスポンス形式: `{ success: boolean, data?: T, error?: string }`
- 全ルートに `helmet` + `express-rate-limit` 適用済（CLAUDE.md Critical Rules）
- 認証: `timing-safe` 比較を使用（タイミング攻撃対策）
- エラーメッセージで内部情報を漏らさない（sanitize）

### lazy-load 規則
- `googleapis` の require は 60 秒ハングするため必ず lazy-load
- ads / calendar route も lazy-load 化済

---

## Section 3 — データレイヤー

### Supabase
- DB（Postgres）+ Auth + Storage
- マイグレーションは `supabase/migrations/` に番号付け（例 `028..046`）
- **RLS 必須**。本番デプロイ前に必ず verify
- JWT claims でロール伝搬（SampleCo スタッフ / クライアント / オーナー）
- `[auth.hook.custom_access_token]` は production で有効化

### スキーマ規律
- マルチテナント = `tenant_id` 必須
- 監査ログテーブル: `audit_logs`
- 削除は論理削除（`deleted_at`）優先

---

## Section 4 — 決済 / 課金

### Stripe
- **`STRIPE_SECRET_KEY` はサーバー専用**。`NEXT_PUBLIC_*` / `VITE_*` 禁止
- Stripe Billing（プロダクトP1 SaaS 3 プラン）
- Webhook は署名検証必須
- テスト → 本番切替時は webhook URL と API key 両方更新

---

## Section 5 — ホスティング

| プロダクト | ホスト | 備考 |
|----------|--------|------|
| HP / LP / Dashboard | **Vercel** | git push → 自動ビルド |
| プロダクトP2 | Vercel project `sample-project` (URL: `example.com`) | 旧 `legacy-removed` (二重L) は 404 |
| クライアントH | Vercel (example/cardnoir) | 凍結中・現状維持のみ |
| Discord Bot / API | **Railway** | Docker, `node src/index.js` |
| アプリ系（一般） | Railway | port 3001 系 |
| Lambda レンダー | **AWS Lambda**（Remotion） | region `ap-northeast-1` |

### デプロイハードルール（(内部メモ参照)）
- `npx vercel --prod` / `vercel deploy` **絶対禁止**（Production URL 上書き事故 2 回済）
- Vercel は `git push` → 自動ビルドのみ
- デプロイ前に `.vercel/project.json` で project 確認
- 本番デプロイは平日 10:00–16:00 のみ

---

## Section 6 — AI / 動画 / 音楽スタック

### LLM
- **Anthropic Claude**（primary）: `ANTHROPIC_API_KEY` サーバー専用
- **OpenAI**（補助 / 一部 GPT-5 系で利用）

### 画像 / 動画
- **Replicate** 実証スタック: `gpt-image-2` + `kling-v3` + `hailuo-02`
- 詳細手順: (内部メモ参照) と `.claude/skills/motion_designer/SKILL.md`
- fal.ai は locked、Veo MCP は不安定（採用見送り）

### 音楽
- **Suno** v5.5
- 3 モード: Custom（メイン楽曲）/ Sounds（SFX）/ Simple（不使用）
- `[instrumental]` だけだと短尺になる。セクションタグ必須
- 詳細: (内部メモ参照)

### 動画レンダー（大量生成）
- **Remotion Lambda**（プロダクトP5）
- function: `remotion-render-4-0-460-mem3008mb-disk2048mb-240sec`
- region: `ap-northeast-1`
- AWS account: `[AWS_ACCOUNT_ID]` (`sample@example.com`)
- 詳細: (内部メモ参照)

### VTON
- **CatVTON** (fal.ai, Apache 2.0, ~$0.03-0.05/枚)
- **FASHN** (fal.ai, $0.075/枚, 商用 OK)
- **Leffa** CVPR2025 (fal.ai, $0.10/枚)
- 禁止: IDM-VTON / FitDiT（CC BY-NC-SA = 商用不可）

---

## Section 7 — 会計・業務システム

### freee
- 法人 freee + 個人事業 freee の 2 アカウント運用
- API ベース URL は会計（`/api/1/`）と請求書（`/iv/`）で別（(内部メモ参照)）
- **OAuth refresh_token はワンタイム**。並行リフレッシュ禁止 → Promise-based mutex で保護
- SaaS 課金分類は**通信費で統一**（(内部メモ参照)）

### Google Workspace
- 法人メイン: `sample-main@example.com`（経費・請求書・カレンダー・ドライブ）
- GCP / OAuth / Lumina 系: `sample-gcp@example.com`
- 個人: `sample-personal@example.com`
- 対外ベンダー登録 / 公式ドメイン: `sample@example.com`
- 使い分け詳細: (内部メモ参照)

---

## Section 8 — 開発環境 / ツール

### Primary
- **Claude Code**（`effort=high` 維持、(内部メモ参照)）
- MCP は 4 本構成（フルバックアップは `.mcp.json.full-backup`）
- 深い推論ターンは `ultrathink`

### Secondary
- **Codex CLI** plugin（codex:* スキル群）
- ハイブリッド分業: Claude = 設計・複雑実装、Codex = 単純並列タスク
- 直列ループより**サブエージェント並列**を選ぶ（(内部メモ参照)）

### Browser CDP
- **dev-browser**: localhost:9222 で Chrome DevTools Protocol 接続
- SNS 分析・競合調査用（(内部メモ参照)）
- X 未ログイン時は Default プロファイルの Cookie + Local State を tmp プロファイルに複製して起動

### Git Workflow
- リポジトリは GitHub（org `example` 中心）
- 作業ディレクトリ: **`~/Code/` 配下のみ**。`~/Desktop` / `~/Documents` / iCloud 禁止（(内部メモ参照)）
- ブランチ命名: `feat/<scope>-<desc>`, `fix/<scope>-<desc>` 等
- コミットプレフィックス: `feat:` / `fix:` / `chore:` / `refactor:` / `docs:`
- **変更したら即コミット → 即 push**。「あとでまとめて」禁止
- `force push` 禁止。`revert` で対応
- worktree 活用は `.claude/skills/superpowers/SKILL.md` 参照

---

## Section 9 — 禁止事項（ハードルール）

| # | 禁止 | 根拠 |
|---|------|------|
| 1 | `npx vercel --prod` / `vercel deploy` | (内部メモ参照) |
| 2 | `VITE_*` / `NEXT_PUBLIC_*` に API キー | CLAUDE.md Critical Rules |
| 3 | `.mcp.json` / `settings.json` にシークレットハードコード | CLAUDE.md |
| 4 | Vercel Serverless で fire-and-forget（await なし外部 fetch） | (内部メモ参照) |
| 5 | AI 出力を別 AI に食わせる二重パイプ | CLAUDE.md / 白飛び事件 |
| 6 | 旧実装を消さず新実装追加（3 系統共存） | (内部メモ参照) |
| 7 | iCloud / Desktop / Documents 配下での開発 | (内部メモ参照) |
| 8 | `console.log` を本番コードに残す | CLAUDE.md Pre-commit Checklist |
| 9 | catch で例外を握りつぶす（サイレント失敗） | (内部メモ参照) |
| 10 | セキュリティスキャンのスキップ | (内部メモ参照) |

---

## Pre-commit Checklist（必ず回す）

- [ ] ハードコードされたシークレットがないか（`sk-`, `YOUR_REPLICATE_TOKEN`, `YOUR_FAL_KEY`, `YOUR_SLACK_TOKEN`, APIキー）
- [ ] `VITE_*` / `NEXT_PUBLIC_*` にシークレットが入っていないか
- [ ] `console.log` が本番コードに残っていないか
- [ ] ユーザー入力のバリデーション（Zod 等）があるか
- [ ] エラーメッセージが内部情報を漏洩していないか
- [ ] RLS / rate-limit / auth が新規エンドポイントで効いているか

---

## 関連ドキュメント

- ビジネス: `.claude/rules/business-os.md`
- ブランド: `.claude/rules/branding.md`
- 組織: `.claude/rules/team-structure.md`
- パイプライン: `.claude/rules/pipelines.md`
