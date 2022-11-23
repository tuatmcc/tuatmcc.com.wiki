# Next.js プロジェクトを作成した

wsl(Ubuntu)でやってます。IDEとかは使わずVSCodeを使用。

## 環境のアップデート

1. `nvm`(`node.js`のバージョン管理ツールの1つ)のアップデート。`apt`で管理できないので忘れがち。
2. 最新バージョンの`node.js`を使うよう切り替え。`nvm install --lts`

## プロジェクトの作成

コマンド一つでひな形が出来上がります。（らくちん）

公式HPをみましょう。

1. 親ディレクトリにて、`npx create-next-app@latest`を実行
2. プロジェクト名を聞かれる。TypeScriptを使うかと、ESLintを使うかも聞かれるので、両方`Yes`
3. 完了（超らくちん）

`git init`なども自動でされるので、あとはリモートを追加してとりあえず`commit`&`push`!
