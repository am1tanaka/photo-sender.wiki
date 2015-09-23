ローカルのビルドとHerokuへのデプロイをgulpで実行するための設定を行う。以下でコミット。その後の作業は表示メッセージを参考に実行する。
```
gulp --m 'コミットメッセージ'
```

# gulpのインストール
- ターミナルを起動して、プロジェクトフォルダーにcdする
- 以下を実行
```
npm install gulp gulp-git gulp-load-plugins browser-sync gulp-shell --save-dev
```

# 設定ファイルの作成
- テキストエディターでgulpfile.jsを作成
- 以下をテキストファイルに入力
```
var gulp = require('gulp');
var $ = require('gulp-load-plugins')();
var browserSync = require('browser-sync');
var reload = browserSync.reload;

// gitコミット
gulp.task('git', function() {
  var comm = 'Commit from gulp.';
  for (var i=0 ; i<process.argv.length-1 ; i++) {
    if (process.argv[i] == '--m') {
      comm = process.argv[i+1];
    }
  }
  return gulp.src('.')
    .pipe($.git.add())
    .pipe($.git.commit(comm));
});

gulp.task('default', ['git'], function() {
  console.log('--m Commit Message.');
  console.log('heroku local web');
  console.log('git push heroku master');
});
```

# 以下、そのうち解決したい
- gulp local でローカルにデプロイしてブラウザー表示
- gulp hdev でHerokuに開発デプロイしてopen
- gulp heroku で正式公開してopen


