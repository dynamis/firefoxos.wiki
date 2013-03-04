## Marketplace に登録
サインインして [Submit an App](https://marketplace.firefox.com/developers/submit/app/manifest) にアクセスしてください。

### Hosted App の場合
Device Type を選択し、マニフェストファイルの URL (e.g. http://path.to/my/example.webapp) を入力し Validate します。

誤ったパスなどを入力しますと、error が返されます。エラー部分を修正して、Validate してください。

#### ContentType ？
github pages として公開している場合は自動でマニフェストファイルの ContentType を設定してくれます。

自分のサーバーなどで公開する場合は、ContentType を設定してください。

例えば、apache の場合は、.hraccess に`AddType application/x-web-app-manifest+json .webapp` を追加します。

See also [マニフェストの提供](https://developer.mozilla.org/ja/docs/Apps/Manifest#Serving_manifests)

### Packaged App の場合