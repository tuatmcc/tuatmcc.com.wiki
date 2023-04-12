# Node.js関連の知識

## Node.jsとは

サーバーサイドのJavaScriptの実行環境。よく混同されるのが、ブラウザ上で実行されるJavaScript。あっちはChromeが実行しているなど。

## パッケージマネージャー

Node.jsで作ったやつのルートディレクトリには`package.json`が存在し、そこみみれば、主にどんなライブラリやパッケージを使っているか分かる。

これらのパッケージを管理するツールがパッケージマネージャーで、Node.js公式のは`npm`。他にも、`yarn`, `pnpm`などがある。

## Node.jsのバージョン管理ツール

Microsoftストアなどから直接ダウンロードできてしまうが、おすすめしない。

バージョン管理ツールをインストールして、Node.jsのバージョンをプロジェクトごとに切り替えられるようにすると良い。

`nvm`, `volta`, `nodenv`, etc…

色々ありすぎるが、`volta`か、`nodenv`でいいと思う。インストールは`volta`の方が楽。

## 記事

- [Node.js と Deno と Bun のどれを使えばいいのか](https://qiita.com/access3151fq/items/2466126b612fad1c084a)