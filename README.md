# 赤ペン暗記帳（Gemini版）

`index.html` 1ファイルだけで動く暗記アプリ。サーバーもビルドもいらない。

## 公開する（GitHub Pages）
1. GitHubで公開リポジトリを作り、`index.html` を一番上の階層にアップロードする
2. Settings → Pages → Source を「Deploy from a branch」、ブランチを `main`、フォルダを `/(root)` にして Save
3. 出てきたURLを友達に送る

## AI採点を使う
右上の「AI設定」に、各自が https://aistudio.google.com/apikey で作ったキーを入れる。
キーは人に渡さない。コードにも書かない。

## 気をつけること
- Gemini APIの利用条件は18歳以上。18歳未満向けのアプリや、18歳未満が使いそうなアプリでの利用も規約で禁止されている
  https://ai.google.dev/gemini-api/terms
- 問題集とキーはブラウザの中に保存される。閲覧データを消すと消えるので、「バックアップ」でファイルに残す
- 同じ `ユーザー名.github.io` に置いた他のページからも、保存したキーは読める。信用できないページを同居させない
- 問題集を友達に渡すときは、問題集の画面の「CSV書き出し」と「CSV読み込み」を使う
