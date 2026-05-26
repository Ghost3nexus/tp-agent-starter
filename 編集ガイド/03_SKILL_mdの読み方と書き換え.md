# 03. SKILL.md の読み方と書き換えポイント

> `.claude/skills/<name>/SKILL.md` = **反復タスクの手順書**。
> Claude が会話の中で関連キーワードを検知すると、**自動でこのファイルを読みに来る**。

---

## SKILL.md の核 = 自動呼出

agent と違い、**受講者が「○○ skill を呼んで」と明示する必要はない**。
- 「議事録まとめて」と言えば `document` skill が自動でロードされる
- 「日報書いて」と言えば `journal` skill が自動でロードされる
- 「ツイート文案作って」と言えば `sns` skill が自動でロードされる

これは `description` の文言とユーザー発話のマッチングで決まる。**`description` の書き方が一番大事**。

---

## SampleCo 本物の skills 38 個 (用途別マップ)

### 全業種で即使える 12 個 (S3 当日のターゲット)

| SampleCo skill | 何 | 受講者の書き換え案 |
|----------|---|------------------|
| `cfo` | 会計・キャッシュフロー・コスト管理 | 自社の会計ツール (freee → MFクラウド / 弥生 / 紙) に書き換え |
| `document` | Markdown 文書作成 (議事録・報告・提案) | 自社のフォーマット (議事録テンプレ・診療メモ・物件報告書) に書き換え |
| `journal` | 日報・週報・月報 | 自分の業務日報フォーマットに書き換え |
| `legal` | 契約書・規約・法務チェック | 業種特有の規制を追記 (医療広告 / 宅建業法 / 政治資金規正法) |
| `marketing` | 集客・キャンペーン設計 | 自社のチャネル (患者紹介・口コミ・地域広告) に書き換え |
| `news` | ニュース監視・要約 | 自分の業界専門メディアに書き換え |
| `research` | 単発リサーチ | 自分の業務での "調べたい" 対象に書き換え |
| `sales` | 営業フロー (リード→提案→契約) | 自分の集客動線に書き換え |
| `sns` | X/Instagram/TikTok 投稿 | 業務 SNS (LINE 公式・院内ブログ・物件 SNS) に書き換え |
| `tax` | 税務 | 顧問先プロファイルを書き換え |
| `time_manager` | スケジュール管理 / 期限管理 | 自分の業務時間帯に書き換え (例: 診療時間外しか触れない) |
| `writer` | 文章執筆 | 自分の文体 (です・ます / 体言止め / カジュアル) に書き換え |

### SampleCo 固有度が高く今回は **触らない** 26 個 (`_archive/` 格納)

`3d_supervisor` `ar_generator` `branding` `chrome-cdp` `community` `concept_director` `dashboard_design` `dev` `dev-content-infra` `ec_director` `evaluator` `google_ads` `linx_outbound` `lumina_lab` `maruyama` `meta` `motion_designer` `music_producer` `planner` `security` `shopify` `sound_designer` `superpowers` `ui_ux_designer` `visualizer` `council`

→ これらは S5 (SampleCo 業務解剖) / S6-S8 で扱う。S3 では「SampleCo にはこんなのもある」と一覧だけ見せる。

---

## SKILL.md の構造 (SampleCo 本物の例: `journal/SKILL.md`)

```markdown
---
name: journal
description: SampleCo 日次・週次の業務ジャーナル作成。何をやって、何を決めて、どこに時間を使ったかをリアルタイム記録。Use whenever 業務ブロックの区切り、プロジェクト切替、1日の終わり、1週の終わり。
---

# Journal Skill

## いつ使うか
- ...

## 出力フォーマット (固定)
```
## YYYY-MM-DD (曜日)

### 完了したこと
- ...

### 決めたこと
- ...

### 時間配分 (おおよそ)
- 案件A 2h
- 案件B 1h
- ...

### 明日の頭タスク
- ...
```

## 振る舞い
- ...

## NG パターン
- ...
```

---

## 4 つの編集ポイント

### ① YAML frontmatter の `description` (自動呼出のキー)

```yaml
---
name: journal
description: SampleCo 日次・週次の業務ジャーナル作成。Use whenever 業務ブロックの区切り、プロジェクト切替、1日の終わり、1週の終わり。
---
```

**書き換えのコツ**: 「**いつ呼ばれてほしいか**」を**動詞 + 場面**で書く。
- ❌ `description: 日報を書く`
- ✅ `description: 診療終了時、週末カンファ前、月次の症例集会前。診療メモから症例サマリ・処置・追跡を整理する。`

### ② "出力フォーマット (固定)"

```markdown
## 出力フォーマット (固定)
```

**ここを書き換えると**: 成果物の見た目が変わる。
- 例: SampleCo の "完了したこと / 決めたこと / 時間配分 / 明日の頭タスク" → 医師なら "本日の主訴 / 処置・処方 / 経過観察事項 / 次回確認"

### ③ "振る舞い"

```markdown
## 振る舞い
- 元情報に書かれていないことは創作しない
- 数字は元のまま (半角・単位明記)
- 固有名詞は伏字のまま
```

**ここを書き換えると**: 各業種の "禁則" を入れる場所。

### ④ "NG パターン"

```markdown
## NG パターン
- 「私見ですが」のような講評を付けない
```

**業種別 NG を追記する場所**:
- 医師: 「診断名の確定」「処方の決定」
- 不動産: 「価格保証」「絶対値上がり」
- 議員秘書: 「政治的見解の誘導」
- 顧問: 「税務・労務・法務の確定的助言」

---

## skill を新規で作るとき (S6 で本格的に扱う)

```bash
mkdir -p .claude/skills/my-new-skill
```

```yaml
# .claude/skills/my-new-skill/SKILL.md
---
name: my-new-skill
description: いつ呼ばれるか (動詞 + 場面で具体的に)
---

# 中身
```

ファイル名は `SKILL.md` (大文字) が標準。フォルダ名 = skill 名 = description の name と一致させる。

---

## "やりがちな失敗"

- ❌ `description` が漠然 → 自動呼出されない (一番多い失敗)
- ❌ 出力フォーマットを毎回変える → 「固定」になっていない。フォーマットは1つに絞る
- ❌ 1 SKILL.md に 5 個の用途を詰める → 分割して別 skill にする方が呼出精度が上がる
- ❌ 同名 skill が複数ある → どれが呼ばれるか不明瞭。フォルダ名で区別

---

## 書き換え後の動作確認

1. Claude Code を閉じて開き直し
2. **書き換えた description の場面に当てはまる発話**を投げる
   - 例 (journal を医師用に書き換えた場合): 「今日の診療メモから症例サマリを作って」
3. Claude が冒頭で `Using journal skill to ...` と宣言したら成功
4. 出力フォーマットが書き換えた通りになっているか確認

---

— SampleCo / 〇〇
