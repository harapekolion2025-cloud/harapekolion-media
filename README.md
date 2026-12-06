# はらぺこらいおん オウンドメディア初期プロジェクト

このフォルダは **Claude Codeで編集・改善し、GitHub Pagesなどで公開するための静的サイト** です。
Canvaの既存公式サイトは残し、補完する検索流入用の独立メディアとして設計しています。

## 重要
- まだ公開・デプロイしていません。
- 店舗の実写真・ロゴ素材は `assets/` に追加してください。AI生成画像は使っていません。
- 営業時間はユーザーが共有した最新ルールを反映していますが、臨時変更は公開前に必ず確認してください。
- 価格は未確認のものを勝手に掲載していません。
- 既存Canvaサイトを置き換えず、リンク先として案内します。

## Claude Codeで始める
1. このZIPを展開し、GitHubの新しいリポジトリにアップロード。
2. Claude Code（https://claude.ai/code）でそのリポジトリを開く。
3. `CLAUDE.md` の指示に従って、まずレビューと改善案を作らせる。
4. 公開前に実写真、営業時間、メニュー、予約リンクを確認する。
5. GitHub Pagesで公開し、Google Search Consoleに登録する。

## 公開時に設定する項目
- `index.html` 内の `SITE_URL`（本番の公開URL）
- `sitemap.xml` の各URL
- `assets/` に実店舗写真とロゴを追加
- 予約導線は既存のHot Pepper / Canva公式サイトに接続

## 公開サイトのページ
- `/` トップ
- `/lunch.html` ランチ
- `/night.html` 夜の洋食・創作居酒屋
- `/party.html` 宴会・貸切
- `/access.html` アクセス
- `/articles/hodogaya-lunch.html` 保土ケ谷ランチ記事
- `/articles/hodogaya-night.html` 保土ケ谷夜ごはん記事
- `/articles/hodogaya-party.html` 保土ケ谷宴会記事
