ドキュメントや命名規則の置き場

## 画面遷移図 & 機能設計図
https://www.figma.com/file/iH5A4okV5ItpxDpk10lm0C/Trivia-Copy?node-id=0%3A1

## gitブランチルール
参考：git-flow作成方法
https://liginc.co.jp/248864

`main`
* マージされると本番に自動反映されます。

`develop`
* 本番反映前に確認するための環境（ステージング環境）。
* 常駐しているブランチで、feature からの変更を受け付け、main にマージする。

`hotfix`
* 本番で発生した緊急のバグに対処するためのブランチ。
* 必ず `main` から分岐し、`main` と `develop` にマージする。

`feature/自分のGitHub名-*`
* 開発にはここを用いる。
* 必ず `develop` から分岐し、`develop` にマージする。
* `*`は開発するものを簡易的に記入。
* 例: `feature/xxx-add-about-page`

`main`, `develop`, `hotfix` に直接 push してはいけません。基本的に触って良いのは `feature/自分のGitHub名_*` ブランチだけ

## firebase
コンソール
https://console.firebase.google.com/u/0/project/trivia-project-4b4fd/overview?pli=1

#### firebaseコマンド

```
sudo npm install -g firebase-tools
firebase login   // Googleアカウントでログイン
firebase init    // 各種設定
```
