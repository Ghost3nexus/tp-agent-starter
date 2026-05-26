# SampleCo Skills

SampleCo の Claude Code Skill 群。各 SKILL.md は main context に展開される手順書・テンプレ・ガイドライン。`Skill` ツール経由で呼び出される、もしくは関連トリガーで自動展開される。

## Skill vs Subagent

- **Skill** (このディレクトリ): main context 内で動く手順書。Read/Write/Edit 等 main session のツールをそのまま使う。frontmatter は `name` + `description` のみ
- **Subagent** (`.claude/agents/`): 別 context で動く独立エージェント。専用 system prompt + ツール制限。詳細は `.claude/agents/README.md`

短い手順 / テンプレ / ガイドライン → Skill。長い独立タスク / 専門 context が必要 → Subagent。

## 一覧 (24 体)

### コンテンツ・ブランディング (6)
| name | 用途 | 主要参照 |
|---|---|---|
| `branding` | SampleCo ブランド (ダーク x ミニマル) を視覚物に適用 | `.claude/rules/branding.md` |
| `document` | 議事録/レポート/提案書/契約書/仕様書 | (内部メモ参照) |
| `journal` | 日次/週次ジャーナル、リアルタイム記録 | (内部メモ参照) |
| `writer` | note/X/メール/営業/HP-LP のトーン別執筆 | (内部メモ参照) |
| `marketing` | リサーチ→ペルソナ→チャネル→クリエ→測定 | (内部メモ参照) |
| `sns` | X/IG/TikTok/note 媒体別 SNS 運用 | (内部メモ参照) |

### 経営・営業 (3)
| name | 用途 | 主要参照 |
|---|---|---|
| `cfo` | freee/Stripe/月次/週次 KPI/runway | (内部メモ参照) |
| `sales` | アウトリーチ→商談→クロージング、プロダクトP4 | (内部メモ参照) |
| `time_manager` | JST 基準・緊急度・曜日ロジック・日次サイクル | CLAUDE.md「時間意識ルール」 |

### デザイン・クリエ (4)
| name | 用途 | 主要参照 |
|---|---|---|
| `ui_ux_designer` | UI/UX 設計プロセス | (内部メモ参照) |
| `motion_designer` | AI 動画/モーション (Replicate スタック) | (内部メモ参照) |
| `visualizer` | ダッシュボード/チャート (デジタル庁準拠) | (内部メモ参照) |
| `concept_director` | メディアM2 テイスト統括 | (内部メモ参照) |

### 開発・インフラ (3)
| name | 用途 | 主要参照 |
|---|---|---|
| `dev` | SampleCo 標準 stack 開発 (Next.js/Express/Vercel) | CLAUDE.md Critical Rules |
| `dev-content-infra` | Remotion Lambda・render パイプ | (内部メモ参照) |
| `shopify` | Shopify 案件 (Lumina/クライアントD/クライアントC/クライアントA) | shopify-plugin:* ラッパー |

### 広告・分析・EC (2)
| name | 用途 | 主要参照 |
|---|---|---|
| `google_ads` | Google 広告運用 (Lumina集客) | (内部メモ参照) |
| `ec_director` | EC 案件運用 (Shopify/BASE/STORES 横断) | (内部メモ参照) |

### 音響 (2)
| name | 用途 | 主要参照 |
|---|---|---|
| `music_producer` | Suno Custom メイン楽曲 | (内部メモ参照) |
| `sound_designer` | SFX/声/アンビ (Suno Sounds + VOICEVOX) | (内部メモ参照) |

### 3D / AR (2)
| name | 用途 | 主要参照 |
|---|---|---|
| `3d_supervisor` | 3D/CG 制作監督 (メディアM2) | (内部メモ参照) |
| `ar_generator` | AI 画像/AR (Higgsfield/Replicate/fal.ai) | (内部メモ参照) |

### コミュニティ・メタ (2)
| name | 用途 | 主要参照 |
|---|---|---|
| `community` | Discord/X コミュニティ運営 | (内部メモ参照) |
| `superpowers` | 公式 superpowers:* skill インデックス | (内部メモ参照) |

## 既存スキル (本タスク対象外)

`chrome-cdp` / `council` / `evaluator` / `legal` / `news` / `planner` / `research` / `security` / `tax` 等は既存。本 README は新規 24 体のみカバー。

## 廃止

`linx_outbound` (クライアントG 凍結) / `lumina_lab` (rules に統合) / `maruyama` (rules に移行予定) は削除予定。
