# Herokuの環境構築
- https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction を参照して、アカウントの作成とHeroku Toolbeltをインストールする
- ターミナルから以下を実行すると初回でインストール
```
heroku login
```

# GitHubのリポジトリを作業用としてクローンする
- photo-senderリポジトリをクローン

# Expressプロジェクトの作成
Herokuにデプロイするための環境がある。簡単なのは https://github.com/heroku/node-js-getting-started.git か、 https://github.com/heroku/heroku-buildpack-nodejs.git をクローンする。今回はシンプルなExpressのEJSプロジェクトなので、チュートリアルと同じくGetting Startedをもとに構築する。

- webブラウザーで https://github.com/heroku/node-js-getting-started.git を開く
- [Download ZIP]を押してZIPでダウンロードして解凍
- 解凍フォルダー内のREADME.md以外をphoto-senderフォルダーにコピー
- photo-senderフォルダーにcdする
```
cd photo-sender
```

# HerokuのDeploy設定を作成する
- https://devcenter.heroku.com/articles/getting-started-with-nodejs#deploy-the-app を参照
- herokuにアプリを作成する
    - heroku createのみだと自動的にアプリ名が決まる
    - 自分でアプリ名を指定したい場合は、heroku create の後ろにアプリ名を書く
```
heroku create [アプリ名]
```
- 以上で、アプリが生成される
- アプリ名を変更したい場合は以下
```
heroku rename 新しい名前
```

# herokuにデプロイする
- 必要なファイルをgitに追加してコミットする
- 以下で追加されたファイルリストを取得
```
git status
```
- git add ファイル名で、追加されたり更新されたファイルを登録する
- git commit -m 'メッセージ' でコミット
- 以下のコマンドでデプロイする
```
git push heroku master
```

# 起動
- 以下のコマンドで起動
```
heroku ps:scale web=1
```
- 以下で開く
```
heroku open
```

# ローカルで動くようにする
- photo-senderフォルダー内で以下のコマンドを実行
```
npm install
```
- 以下でローカルで起動
```
heroku local web
```

# 修正を反映
- 以下の流れで実行
```
git add .
git commit -m 'コミットメッセージ'
git push heroku master
heroku open
```

