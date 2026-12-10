# RideShare Connect Pro PWA版

## 公開ファイル
- `index.html`：アプリ本体（既存機能を維持したPWA対応版）
- `manifest.webmanifest`：アプリ名・表示方式・アイコン設定
- `sw.js`：Service Worker（アプリ本体の基本キャッシュ）
- `icons/`：Android・iPhone・マスク可能アイコン一式

## GitHub Pagesへの設置手順
1. GitHubで現在のRideShare Connectを公開しているリポジトリを開きます。
2. 現在のHTMLをバックアップします。
3. このフォルダ内の `index.html`、`manifest.webmanifest`、`sw.js`、`icons` フォルダを、現在のアプリHTMLと同じ公開フォルダにアップロードします。
4. HTMLのファイル名は必ず `index.html` にします（既存URLを維持する場合は、既存アプリの公開フォルダ内で置き換えます）。
5. GitHub PagesのHTTPS URLをスマートフォンで開き、設定画面の「インストール」または「利用者向けインストール手順」を確認します。

例：公開先が `https://ユーザー名.github.io/RYU/` の場合、4ファイル群を `RYU` フォルダ直下に配置します。別階層に置く場合は、manifestとService Workerの相対パスが同じ階層関係になっていることを確認してください。

## 利用者への案内
- Android：ChromeでURLを開く → アプリ内「設定」→「インストール」。ボタンが出ない場合はChrome右上「︙」→「アプリをインストール」または「ホーム画面に追加」。
- iPhone/iPad：SafariでURLを開く → 共有ボタン →「ホーム画面に追加」→「追加」。

## オフラインについて
このService Workerはアプリ画面とアイコンを基本キャッシュします。ただし、地図タイル、CDNライブラリ、Firebase/GAS、GPS共有、チャット、売上同期、周辺情報などの通信機能はオフラインでは動作しません。完全なオフライン対応を意味するものではありません。

## 更新時
新しい版を同じファイル群に上書きし、`sw.js` の `CACHE_NAME` を `ride-share-connect-pwa-v2` のように更新してください。利用者はアプリをオンラインで再読み込みすると新しい版を取得できます。
