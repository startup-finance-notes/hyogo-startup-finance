# ひょうご スタートアップ資金調達ノート

兵庫県・神戸市のスタートアップ資金調達に関する公開情報を整理した、静的サイトです。

## ファイル構成

```
hyogo-startup-finance/
├─ index.html                     トップページ（資金調達マップ・制度一覧・出典）
├─ assets/
│   └─ style.css                  全ページ共通のスタイル
├─ articles/
│   ├─ kinyu-bukai.html           記事：金融部会とは何か
│   └─ debt-and-equity.html       記事：デットとエクイティの使い分け
└─ README.md                      このファイル
```

依存ライブラリはありません。フォントのみ Google Fonts から読み込んでいます（Zen Old Mincho / Noto Sans JP / IBM Plex Mono）。

## GitHub Pages での公開手順

既存サイト（yoshi-startup.github.io）とは **別のリポジトリ** として公開するのがおすすめです。運営主体を分けておきたいという本サイトの性格上、同じリポジトリに同居させない方が安全です。

### 1. 新しいリポジトリを作る

GitHub で新規リポジトリを作成します（例：`hyogo-startup-finance`）。Public を選択してください（Private だと Pages が使えないプランがあります）。

### 2. ファイルを push する

このフォルダの中身を、リポジトリの **ルート直下** に置きます。

```bash
cd hyogo-startup-finance
git init
git add .
git commit -m "初版：資金調達マップと解説記事2本"
git branch -M main
git remote add origin https://github.com/<ユーザー名>/hyogo-startup-finance.git
git push -u origin main
```

### 3. Pages を有効にする

リポジトリの **Settings → Pages** を開き、

- Source: `Deploy from a branch`
- Branch: `main` / `/ (root)`

を選んで Save。数十秒〜数分で `https://<ユーザー名>.github.io/hyogo-startup-finance/` が公開されます。

### 4. 独自ドメインを使う場合（任意）

運営主体を切り離したいなら、独自ドメイン（年額1,000円程度〜）を当てると、GitHub のユーザー名が URL に出なくなります。取得したドメインの DNS に以下を設定し、リポジトリ直下に `CNAME` ファイル（中身はドメイン名1行のみ）を置いてください。

- `A` レコード → `185.199.108.153` / `185.199.109.153` / `185.199.110.153` / `185.199.111.153`
- または `CNAME` レコード → `<ユーザー名>.github.io`

設定後、Settings → Pages の Custom domain にドメインを入力し、`Enforce HTTPS` にチェックを入れます。

## 編集するときの注意

- **リンクの相対パス**：`articles/` 配下のページから CSS を読むパスは `../assets/style.css` です。記事を増やすときは同じ階層に置いてください。
- **出典の番号**：記事中の `[1]` は `<a href="#s1">` で、ページ下部の `<li id="s1">` に飛びます。出典を足すときは id と番号をセットで増やします。
- **ダークモード**：`style.css` の `@media (prefers-color-scheme: dark)` で色を差し替えています。色を変えるときは `:root` と合わせて2か所。
- **更新日**：各ページのフッターに「最終更新：2026年12月」を直書きしています。内容を更新したら書き換えてください。

## 掲載内容についての方針（自分用メモ）

このサイトは公開情報のキュレーションとして成立させる前提で作っています。次の情報は掲載しません。

- プレスリリース等で公表されていない支援実績（融資・協調支援の件数、対象企業名など）
- 公表されていない参加機関の名簿、開催回数、内部の運営ルール
- 運営に関与する個人・所属が特定される記述

制度の募集時期は年度ごとに変わります。年度替わり（4月）と、各プログラムの公募開始時期に、リンク先を確認して更新するのがおすすめです。
