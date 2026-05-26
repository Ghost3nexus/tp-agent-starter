<!-- SampleCo のエージェントが起動時に参照する標準ルール — ビジュアル/ブランド全般 -->

# SampleCo Brand Guide

全アウトプット（LP / HP / ダッシュボード / SNS / 資料 / 動画 / 音楽）でこのトーンを一貫させる。
スキル詳細は `.claude/skills/branding/SKILL.md`、ダッシュボード系は `.claude/skills/visualizer/SKILL.md`。

---

## Section 1 — ブランドフィロソフィー

### 4 キーワード
**ダーク × ミニマル × エッジ × テック**

- **ダーク**: 黒・濃灰・深紺基調。光は控えめに、必要な場所だけ点す
- **ミニマル**: 情報密度は最小限。1 画面 1 メッセージ
- **エッジ**: 角を残す。丸めすぎない。鋭利さを保つ
- **テック**: 装飾でなく構造で語る。等幅・コード・グリッド

### 例外
- **クライアントG 系のみ**: ダーク禁止。白基調 + LINE 緑 + 「おばあちゃんでもわかる UI」（(内部メモ参照)）
- クライアントG の LP のみさらにポップ / SaaS 型（(内部メモ参照)）

---

## Section 2 — カラーパレット

### コア
| 用途 | HEX | 備考 |
|------|-----|------|
| 背景 (primary) | `#0A0A0A` | ほぼ黒。純黒 `#000000` は避ける |
| 背景 (panel) | `#111111` | カード・モーダル |
| ボーダー / 区切り | `#1F1F1F` | 1px、控えめに |
| テキスト (primary) | `#F5F5F5` | 純白 `#FFFFFF` は避ける |
| テキスト (muted) | `#9CA3AF` | 補足・キャプション |
| アクセント (SampleCo) | `#4F46E5` | インディゴ系 / リンク・主要 CTA |
| アクセント (success) | `#10B981` | KPI 上昇 |
| アクセント (warn) | `#F59E0B` | 注意・締切近 |
| アクセント (danger) | `#EF4444` | 障害・遅延 |

### サブブランド派生
- **メディアM2**: 黒 + ネオン青 `#00E5FF` + ノイズグレイン
- **AI 実装カレッジ**: クリーム白 + ティール + オレンジ（PDF 用、(内部メモ参照)）
- **クライアントG**: 白 `#FFFFFF` + LINE 緑 `#06C755` + 黒文字

業務ダッシュボード（Cockpit / プロダクトP1 / Dashboard / 内部レポート）はデジタル庁ガイド準拠 7 パレットを使用（dashboard_design スキル / (内部メモ参照)）。

---

## Section 3 — タイポグラフィ

### フォント
- **見出し（日本語）**: `Noto Sans JP` Bold / ExtraBold
- **見出し（欧文）**: `Inter` 700 または `Geist` 700
- **本文**: `Inter` / `Noto Sans JP` 400-500
- **等幅 / コード**: `Geist Mono` / `JetBrains Mono`

### サイズ階層（Tailwind 既定ベース）
| 用途 | サイズ | weight |
|------|--------|--------|
| Hero | `text-5xl` 〜 `text-7xl` | 800 |
| Section 見出し | `text-3xl` 〜 `text-4xl` | 700 |
| カード見出し | `text-xl` 〜 `text-2xl` | 600 |
| 本文 | `text-base` 〜 `text-lg` | 400 |
| 補足 | `text-sm` 〜 `text-xs` | 400, muted |

### 行間 / トラッキング
- 見出しは `tracking-tight`、本文は標準
- 日本語見出しは `leading-tight`、本文は `leading-relaxed`

---

## Section 4 — ロゴ規定

- ワードマーク: `SampleCo` または `SampleCo`
- 単色運用が基本（白 / 黒）。多色・グラデは禁止
- 最小余白 = ロゴ高さの 1/2
- メディアM2 は別ロゴ（ネオン青 + サブモノグラム）

---

## Section 5 — 画像・動画スタイル

### メディアM2（L4 クリエイティブ）
- 参照: ANYMA × PERIMETRON × 攻殻機動隊美学
- 質感: フィルムグレイン、CRT ノイズ、ボリュメトリックライト
- 月 1 本リリース。デビュー作 = MANIFESTO 001 NOISE
- 詳細: `.claude/rules/projects/lumina-lab.md`

### SampleCo 本体 / 営業資料
- 画像生成テンプレ運用: X 5 テンプレ固定（(内部メモ参照)）
- note 用画像のみ**明るい背景 + 3 層コピー**（例外）
- AI 画像 → 動画は **1 枚ずつ承認制**（(内部メモ参照)）
- 動画スタック: gpt-image-2 + kling-v3 + hailuo-02（(内部メモ参照)）
- 音楽: Suno Custom モード（(内部メモ参照)）

### LUCAS MORI（クライアントA AI モデル）
- 仕様の Single Source of Truth: `content/packages/visuals/lucas-mori/CHARACTER-BIBLE.md`
- 全画像・動画・SNS 生成時に必ず参照

---

## Section 6 — チャネル別差分

| チャネル | トーン | 例外・備考 |
|---------|--------|-----------|
| HP / LP（SampleCo 本体） | ダーク × ミニマル × エッジ × テック | デフォルト |
| HP / LP（クライアントG） | 白 + LINE 緑、ポップ | (内部メモ参照) |
| Dashboard / Cockpit | ダーク、デジタル庁準拠 | dashboard_design skill |
| X | ダーク 5 テンプレ画像、短文 | `.claude/skills/sns/SKILL.md` |
| note | 明るい背景 + 3 層コピー | `.claude/skills/writer/SKILL.md` |
| Instagram | ダーク、グリッド統一 | クライアントA は別ガイド |
| TikTok / Reels | LUMINA 寄りの質感、縦 9:16 | motion_designer skill |
| 提案資料 (PDF) | ダーク（SampleCo）/ クリーム（カレッジ） | document skill |
| 名刺 | ダーク、箔押し可 | 役職表記はパートナーG事例参照 |

---

## Section 7 — 禁止表現

| # | 禁止 | 根拠 |
|---|------|------|
| 1 | 絵文字の無制限使用（ユーザー明示なし） | SampleCo 規律 |
| 2 | 競合実名を批判文脈で出す | (内部メモ参照) |
| 3 | クライアント実名を HP / LP に出す（許諾なし） | (内部メモ参照) |
| 4 | 取引先名刺を X に投稿（自社のみ可） | (内部メモ参照) |
| 5 | 架空売上・捏造実績の掲載 | (内部メモ参照) |
| 6 | 1F1 ハロウィン色のような奇抜配色（HP/LP） | SampleCo 規律 |
| 7 | 純黒 `#000000` / 純白 `#FFFFFF` の多用 | コントラスト過剰 |
| 8 | 丸角 `rounded-full` の濫用（エッジ喪失） | SampleCo 規律 |

---

## 関連ドキュメント

- ビジネス文脈: `.claude/rules/business-os.md`
- スキル: `.claude/skills/branding/SKILL.md`, `.claude/skills/visualizer/SKILL.md`, `.claude/skills/motion_designer/SKILL.md`
- LUMINA: `.claude/rules/projects/lumina-lab.md`
- 写真・動画運用ログ: (内部メモ参照), (内部メモ参照)
