# 賞味期限カレンダー

商品の賞味期限と在庫数をカレンダーで管理するWebアプリです。データは利用者それぞれのGoogleドライブに保存されます。

## ドライブに保存されるもの

フォルダ「賞味期限カレンダー」の中に次の2つを作ります。

- スプレッドシート「商品名」：A列 商品名、B列 最初の値下げ（日前）、C列 最終値下げ（日前）。行の順番がアプリの並び順。スプレッドシートで直接編集できます。
- `期限データ.json`：商品名ごとの、賞味期限日と在庫数・アラームの確認状態。

2つは商品名で結び付けます。スプレッドシートにない商品名の期限データは、アプリが自動で削除します。

## ファイル

- `index.html` … アプリ本体
- `config.js` … GoogleのOAuthクライアントID
- `privacy.html` … プライバシーポリシー（Googleの公開手続きで必要）
- `manifest.json`, `icon.svg` … ホーム画面に追加したときの設定とアイコン

## Googleドライブ保存の設定

1. Google Cloud Consoleでプロジェクトを作る
2. 「Google Drive API」と「Google Sheets API」を有効にする
3. 「Google Auth Platform」（OAuth同意画面）を設定し、スコープ `https://www.googleapis.com/auth/drive.file` を追加する
4. 「クライアント」で「ウェブアプリケーション」のOAuthクライアントIDを作る
   - 承認済みのJavaScript生成元：`https://<ユーザー名>.github.io`
   - 承認済みのリダイレクトURI：`https://<ユーザー名>.github.io/<リポジトリ名>/`
5. 発行されたクライアントIDを `config.js` に入れる

`config.js` が空のままでも、アプリは端末の中だけに保存する形で動きます。
