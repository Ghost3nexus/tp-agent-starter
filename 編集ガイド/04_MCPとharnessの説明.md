# 04. MCP と Harness の説明

> ここは S3 当日は **読むだけ** (書き換えは S6 以降)。
> 「SampleCo のセットアップが何でできているか」を理解するためのページ。

---

## MCP (Model Context Protocol) とは

**Claude に外部ツール (Google Drive / Slack / GitHub / freee / Shopify 等) を接続する仕組み**。
USB-C のような共通規格と思えば良い。

### 比喩

```
[Claude Code]  ←→ [MCP] ←→ [外部サービス]
  本体              中継            銀行口座 / Slack / GitHub / Drive
```

Claude 本体は外部サービスのことを知らない。MCP が "翻訳機" として間に入る。

### SampleCo が実際に使っている MCP (7 本)

`.mcp.json` を見ると以下が定義されている (本物の SampleCo):

| MCP | 何 | 何ができる |
|-----|---|-----------|
| `context7` | ライブラリ・SDK の最新ドキュメント取得 | 「React 19 の最新仕様教えて」が古くない情報で返る |
| `shopify-dev` | Shopify Admin API | 商品・在庫・受注の操作 |
| `chrome-devtools` | Chrome ブラウザ自動操作 | ログイン後ページの分析・スクショ |
| `replicate-flux` | 画像生成 (Flux / Imagen 等) | プロンプトから画像 |
| `blender` | 3D ソフトの Blender 自動操作 | メディアM2 用の 3D 作業 |
| `genmedia-gemini` | Google Gemini 経由の生成 | 動画・音声 |
| `genmedia-veo` | Google Veo 経由の動画生成 | ショート動画 |

### `.mcp.json` の構造 (簡略)

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp@latest"],
      "env": {}
    },
    "shopify-dev": {
      "command": "npx",
      "args": ["-y", "@shopify/dev-mcp@latest"],
      "env": { "SHOPIFY_TOKEN": "${SHOPIFY_TOKEN}" }
    }
  }
}
```

**ポイント**:
- `command` = 何を起動するか
- `args` = 起動引数
- `env` = その MCP が必要とする環境変数 (API キーなど)
- `${SHOPIFY_TOKEN}` のように環境変数参照にする (`.mcp.json` にキーを**直接書かない**)

### 受講者が当日触らない理由

- MCP の追加は API キー・認証フロー・OAuth 設定が必要で、初回は 30-60 分かかる
- 「まず Claude Code 単体で動かす → 効果を実感 → 必要になったら MCP 追加」が正しい順序
- S3 では「MCP という入り口がある」「SampleCo は 7 本使っている」を**見せるだけ**

### 個人で最初に追加すると効くもの (推奨)

S6-S7 で本格的にやるが、業種別おすすめ:

| 業種 | おすすめ MCP | 用途 |
|------|-------------|------|
| 議員秘書 | `context7` (常時オン) + 公式 e-Gov API (自作) | 法令・国会会議録の最新を引く |
| 医師 | `context7` + PubMed MCP (将来) | 文献検索 |
| 不動産 | Google Maps MCP (将来) + chrome-devtools | 物件周辺情報 + 競合サイト分析 |
| 顧問業 | `context7` + Drive MCP (公式) + freee MCP (自作) | 顧問先データの統合 |

→ SampleCo の標準セットは `context7` だけ。他は案件に応じて追加。

---

## Harness とは

`.claude/settings.json` + `.claude/hooks/` の組合せ = **Claude Code 本体の動作環境**。
- どの tool に何の権限を与えるか (permissions)
- 何かが起きたときに何を自動実行するか (hooks)
- 環境変数 / メモリ / プロジェクト設定

「Harness (馬具)」= Claude を**馬車に繋ぐベルト**のイメージ。馬 (Claude) を **どの方向に走らせるか・どこで止めるか** を縛る。

### SampleCo の `.claude/settings.json` (本物・抜粋)

```json
{
  "permissions": {
    "allow": [
      "Bash(git*)",
      "Bash(npm:*)",
      "Read(*)",
      "Edit(*)"
    ],
    "deny": [
      "Bash(rm -rf /:*)",
      "Bash(npx vercel --prod:*)",
      "Bash(vercel deploy:*)"
    ]
  },
  "env": {
    "EDITOR": "code",
    "TZ": "Asia/Tokyo"
  }
}
```

**読み方**:
- `allow` = この種類の操作は許可
- `deny` = この種類の操作は禁止 (SampleCo では `vercel --prod` 等の事故防止)
- `env` = Claude Code 実行時の環境変数

### hooks (発火型自動実行)

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'edited at $(date)' >> .claude/edit.log"
          }
        ]
      }
    ]
  }
}
```

例: `Edit` か `Write` が使われた直後に編集ログを残す。

### 受講者が当日 触らない理由

- `settings.json` を間違えると Claude Code が起動しなくなる / 何もできなくなる
- hooks は便利だが暴発する (毎回 5 秒のスクリプトを走らせて遅延発生 等)
- S3 当日は「Harness の存在を見せる」だけ。書き換えは S6 以降

---

## まとめ ── 4 階層の地図

```
1. CLAUDE.md          ← 会社のミッション・ルール (一番上)
2. .claude/rules/     ← 部署横断のルール
3. .claude/agents/    ← 専門部署 (税務・法務・調査 …)
4. .claude/skills/    ← 業務マニュアル (議事録・日報・SNS …)
5. .claude/settings.json + hooks  ← 動作環境 (Harness)
6. .mcp.json          ← 外部接続 (MCP)
7. MEMORY.md          ← 引き継ぎノート
```

**S3 で触る順序**:
1. **CLAUDE.md** (1 番)
2. **agent.md** (3 番) または **SKILL.md** (4 番) のどちらか1つ
3. **MEMORY.md** (7 番)

5・6 は S6-S8 で。

---

— SampleCo / 〇〇
