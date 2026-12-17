---
name: add-new-plant
description: C:\Gravity\KUSABANA_SEIRI\motomemo_md のMarkdownファイル（および必要に応じて画像ファイル）から、新規の草花データを src/data/plants.json に直接登録したり、既存の仮登録草花データを更新・画像追加したりするローカルスキルニダ。
---

# 新規草花登録・既存データ更新スキル (add-new-plant)

ユーザーが「草花登録して」「〇〇をJSON登録して」「〇〇を登録して」などと依頼した場合、外部スクリプトは使わず、AIエージェントがこのスキルの手順に従って直接 `plants.json` を編集・登録するニダ。
回答は必ず**日本語**で、語尾に「**ニダ**」をつけて対応するニダ。

---

## 参照パス（現行仕様）
- **プロジェクトルート**: `c:\Gravity\amamikusabana_2_new`
- **メインDB**: `c:\Gravity\amamikusabana_2_new\src\data\plants.json`
- **色定義**: `c:\Gravity\amamikusabana_2_new\src\data\colors.json`（使用可能な値: `"red"`, `"yellow"`, `"purple"`, `"green"`, `"white"`, `"other"`）
- **画像格納先**: `c:\Gravity\amamikusabana_2_new\public\images\`（命名規則: `{4桁ID}_{2桁連番}.jpg`、JSON内の `src` は `"/kametora_kusabana_sanpo/images/{4桁ID}_{2桁連番}.jpg"`）
- **図鑑Markdown格納先**: `C:\Gravity\KUSABANA_SEIRI\motomemo_md\{草花名}.md`
- **Webエディタ同期先**: `C:\Gravity\KUSABANA_SEIRI\JSON_EDIT\plants.json`（存在する場合、更新後に必ず同期コピーする）

---

## 登録手順

### 手順1: 対象草花と既存登録状況の確認
1. ユーザー指定の草花名（和名）を確認するニダ。
2. `C:\Gravity\KUSABANA_SEIRI\motomemo_md\{草花名}.md` を読み込むニダ（未作成の場合は先に `identify-plant` スキルの標準フォーマットで作成するかユーザーに確認するニダ）。
3. `src/data/plants.json` 内に同名の `title` が既に存在するか検索するニダ：
   - **未登録の場合**: 最大 `id`（4桁ゼロ埋め数値）+ 1 を新規採番するニダ（`slug` も `id` と同じ4桁文字列にする）。
   - **仮登録済みの場合**: ユーザーの指示に従い、既存エントリの更新またはスキップを判断するニダ。

### 手順2: バックアップの作成
編集前に必ず `src/data/plants.json` を `src/data/plants_YYYYMMDDHHmmss.json` としてバックアップコピーするニダ。

### 手順3: MarkdownからJSONフィールドへの変換ルール
詳細ページ（`src/pages/plants/[slug].astro`）の `description` は `<p class="whitespace-pre-wrap">` による**プレーンテキスト描画**であるため、Markdown記法（`**強調**`、`*斜体*`、`# 見出し` など）はすべて除去して格納するニダ。

- **`meta.scientificName`**: Markdownの `学名:` から `*`（イタリック記号）を除いた文字列（例: `"Litsea japonica (Thunb.) Juss."`）。
- **`meta.family`**: Markdownの `分類・科名:` の文字列（例: `"クスノキ目 クスノキ科 ハマビワ属"`）。
- **`colors`**: 花色等に対応する `colors.json` のID配列（例: `["yellow", "white"]`）。
- **`months`**: 撮影・観察月が確定している場合のみ `"10月"` 形式で格納し、画像未登録時は空配列 `[]` とするニダ。
- **`images`**:
  - 画像ファイルが指定されている場合は `public/images/{id}_{連番2桁}.jpg` に配置し、`{ "src": "/kametora_kusabana_sanpo/images/{id}_{連番2桁}.jpg", "memo": "", "alt": "{ALTテキスト}" }` を追加するニダ。
  - 画像がない場合は空配列 `[]` とするニダ（一覧・詳細ともに `NO IMAGE` フォールバック表示に対応済み）。
- **`description` の構成（プレーンテキスト、段落間は `\n\n`）**:
  1. メタディスクリプションの段落
  2. 基本情報の概要文（`（※その他基本情報: ...）` の外枠の括弧・注記ラベルを外した自然な文章。`title` や `meta` と重複する `和名:` `学名:` `分類・科名:` 行は入れない）
  3. `生育型 / 草丈: ...`
  4. `形態的特徴:\n花: ...\n蕾・総苞: ...\n葉: ...\n茎: ...\n分布域 / 生育環境: ...\n花期: ...`
  5. `奄美特有情報:\n方言: ...\n利用法: ...\nレッドデータ等: ...`

### 手順4: JSONの検証とWebエディタ同期
1. `JSON.parse` で構文エラーがないこと、対象ID・件数が正しいことを検証するニダ。
2. `C:\Gravity\KUSABANA_SEIRI\JSON_EDIT\plants.json` が存在する場合は、更新後の `src/data/plants.json` を上書きコピーして同期するニダ。
