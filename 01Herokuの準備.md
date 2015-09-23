# Herokuの環境構築
- https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction を参照して、アカウントの作成とHeroku Toolbeltをインストールする
- ターミナルから以下を実行すると初回でインストール
```
heroku login
```

# GitHubのリポジトリを作業用としてクローンする
- photo-senderリポジトリをクローン

# Expressプロジェクトの作成
- photo-senderのクローン先の親のフォルダーを開く
- 以下でexpressのejsプロジェクトを作成
```
express -e photo-sender
```
- README.mdとLICENSEファイルがあるので上書き確認が表示されるのでyで進める
- photo-senderフォルダーにcdする
```
cd photo-sender
```
- photo-senderフォルダーをAtomなどで開く
- photo-senderフォルダー内に新規に「.gitignore」というファイルを作成して以下を記載して保存
```
.DS_Store
.env
node_modules
Dockerfile
docker-compose.yml
```
- Herokuの起動用のファイルを作成するので、photo-senderフォルダー内に新規に「Procfile」というファイルを作成
- 以下を入力して保存
```
web: npm start
```
- 以上の変更をgitに登録してコミットしておく
```
git add .
git commit -m 'コミットメッセージ。macは半角英数の方が無難'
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
- localhost:5000 をブラウザーで開く
- 終了するには[Ctrl]+[C]


# 修正を反映
```
git add .
git commit -m 'コミットメッセージ'
git push heroku master
heroku ps:scale web=1
heroku open
```

