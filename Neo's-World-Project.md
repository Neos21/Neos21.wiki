- Neo's World の独自ドメインを取得したい
- 散在するブログ類を全て Neo's World 配下に収めたい
    - Murga、El Mylar は移行して閉鎖 (移行アナウンス期間設ける)
    - Corredor も移行できたらいいかな (気にしてるのは PV 数と収益性)
    - トップレベルの GitHub Pages は、GH Pages を使っているリポジトリリストにする。CSS や JS を配下のリポジトリで共用しないことにする


# 想定するアーキテクチャ

- サーバ : XREA (s21)
    - 現在の Neo's World を使う
    - 有料プランに切り替えて広告をなくす
    - SSL も無料のヤツ使えるかな？
- ドメイン : Value Domain
    - XREA との親和性が高そう
- コード管理 : GitHub
- デプロイ : GitHub Actions


# 構成

- Git プロジェクト構成

```
./neos-world/ … プロジェクト名どうしようかな
  package.json など … 扱いやすくなりそうだから、トップは設定ファイルのみ
  src/ … 全ては src 配下にしとくか
    pages/ … HTML ベース、テンプレート変換さえすればそのままアップできそうな状態のモノ。既存の Neo's World はほぼココ
      index.html … トップページ
      games/ など
      template/ … テンプレートとかなんとか
    documents/ … 変換などせずそのまま配置するモノ。このディレクトリごと投げる
    rss/ … サイト更新を配信する RSS 関連のモノ (詳細未定)
    blog/ … ブログコンテンツ。Markdown を変換して配信する
      2020/
        10/
          15-01.md … 日付 + 01 からの連番とする。一日複数投稿しても100件はいかんやろ、という想定
          15-01-img-01.png … 添付画像などはこんな感じで
      template/ など … テンプレートとかなんとか
    admin/ … 管理用資材。アクセスはパスワード制御。シークレット類は public_html と同階層に private みたいなディレクトリ作って置いておく (配下は Git 管理なし)
  bin/ … ビルドとかするコマンド (npm-scripts) のエントリポイント
  lib/ … bin/ から呼び出して使う系
```

- 想定する URL

```
# pages/ 配下のモノたち : HTML はテンプレート変換されたモノが置かれる
neos-world/index.html
neos-world/games/index.html
neos-world/games/example.png

# documents/ 配下のモノたち : そのまま配置する
neos-world/documents/index.html
neos-world/documents/examples/example.png

# rss/ 配下のモノたち : 未定
neos-world/rss.xml

# blog/ 配下のモノたち : 変換して静的 HTML として配信する
neos-world/blog/2020/10/15-01.html
neos-world/blog/2020/10/15-01-img-01.png

# admin/ 配下のモノたち : 基本そのまま配置。実行権限付与などはファイルごとに制御しよう
neos-world/admin/example.cgi
```


# ビルド方法

- `pages/`
    - 現在の template-html でも良いし、mustache.js あたりに移行しても良いかも
    - パンくずリストは動的生成できないかな
- `blog/`
    - Hexo あたりの静的サイトジェネレータを使う。何を使うかは要検討


# ブログシステム

- データ移行 : ブログからのデータ移行は頑張るしかないかな…
    - 書式変更
    - 画像リンク制御
    - 他記事へのリンク更新
    - `[:title]` 記法は HTML 版ならそのまま使えるか
- `[:contents]` 記法
    - データ移行時は、HTML 版から変換すれば良さそう
    - 作成時は、見出しをスペースからハイフンに置換した文言で生成してやると、はてブロ相当
- `[:title]` 記法
    - スクレイピングツールを作れば何とかなりそうだが、全量再ビルドが必要になった時はキャッシュを使いたいよね
    - もしくは諦めて、ブックマークレットで最初からリンク記法を取得するか…
- Amazon・楽天アフィリエイト広告
    - API を利用して、広告 HTML 生成ウェブアプリを作る
    - HTML コードになったモノを貼り付けて記事を作ることにする


# 他環境

- XREA
    - s41 : None
    - s58 : Archives
    - g3 : MeCab CGI
- IaaS
    - GCE (30GB) : Micro Blog・(個人 : Bookmarks・Note)
    - OCI 1 (50GB) : Fonts
    - OCI 2 (50GB) : HPB
- メインに置けないモノを置く場所としてはアリ・使い分けが悩ましい