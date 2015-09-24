# Heroku Addon
addonを利用するためにVerificationが必要。add-onsを利用しないフリープランではクレジットカード情報は不要。5つ以上のアプリを一度に利用したり、postgresql:devやpgbackups:plus以外のadd-onsを利用したりする場合は、無料のadd-onsを利用する場合でもクレジットカード情報が必要。

## クレジットカード情報の登録
- [アカウントページ](https://dashboard.heroku.com/account)を開く
- [Billing]タブを押して[Add Creadit Card]を押す
- クレジットカード情報を登録する

# SendGridのインストール
- herokuのadd-onsでフリー版をインストール
```
heroku addons:create sendgrid:starter
```

# SendGridの環境設定
- SENDGRID_USERNAMEとSENDGRID_PASSWORDは以下で確認できる
```
heroku config:get SENDGRID_USERNAME
heroku config:get SENDGRID_PASSWORD
```

# Node.jsで利用
- https://devcenter.heroku.com/articles/sendgrid#node-js にある
- npmでインストール
```
npm install sendgrid --save
```
- herokuのページにあるコードをjsファイルにコピー＆ペーストして、編集する
- sendgrid-nodejsのページはこちら https://github.com/sendgrid/sendgrid-nodejs

## IDとパスワードを設定
- heroku config:get SENDGRID_USERNAMEとheroku config:get SENDGRID_PASSWORDで確認した設定を、.envに書く

# テスト
- Express単体では動作しない。heroku local webで起動して、localhost:5000で実行する

