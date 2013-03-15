## Marketplace に登録
アプリを公開するうえで、Marketplace は必須というわけではない。
サインインして [Submit an App](https://marketplace.firefox.com/developers/submit/app/manifest) にアクセスしてください。

### Hosted App の場合
Device Type を選択し、マニフェストファイルの URL (e.g. http://path.to/my/example.webapp) を入力し Validate します。

誤ったパスなどを入力しますと、error が返されます。エラー部分を修正して、Validate してください。

文字コードは UTF-8 ( BOM なし)が推奨。

#### ContentType
Firefox では ContentType は特に指定はありませんが、Marketplace では指定があります。自分のサーバーなどで公開する場合は、ContentType を設定してください。

* 例えば、apache の場合は、.hraccess に`AddType application/x-web-app-manifest+json .webapp` を追加します。

* github pages として公開している場合は自動でマニフェストファイルの ContentType を設定してくれます。

See also [マニフェストの提供](https://developer.mozilla.org/ja/docs/Apps/Manifest#Serving_manifests)

#### オフラインでの利用

オフラインにキャッシュを残すため、HTML の 最初に
```
<!DOCTYPE html>
<html manifest="cache.appcache">
...
```
としてこの場合、同一ディレクトリに `cache.appcache` を作成する。
```
CACHE:
index.html
manifest.webapp
img/batsu.svg
img/icon128.png
img/icon16.png
img/icon256.png
...
```
という風に記述すればローカルにキャッシュされる。
See also [アプリをオフラインでも使えるようにする](https://developer.mozilla.org/ja/docs/Apps/Using_apps_offline) 

### Packaged App の場合
Marketplace にて Packaged の場合は Firefox OS のみ対応。

Hosted App の中身を zip に格納する。

`package.manifest` というミニマニフェストファイルが必要になる。
```
{
  "name": "My App",
  "package_path": "http://<server-ip>/package.zip",
  "version": "1.0"
}
```
自サバでの公開の場合 ContentType の変更が必要かと思われるが、ドキュメントに言及箇所が見つからず。

MDN の記事 https://developer.mozilla.org/ja/docs/Apps/Packaged_apps

## Marketplace を使わない場合
### Hosted App の場合
基本的には、`navigator.mozApps.install('http://example.org/manifest.webapp');` を使用する。

例えば
```
var install = navigator.mozApps.install('http://example.org/manifest.webapp');
install.addEventListener('success', function() {
    alert('インストールに成功しました。');
}, false);
install.addEventListener('error', function() {
    alert('インストールに失敗しました。' + install.error.name);
}, false);
```
など。
## アプリの更新
https://developer.mozilla.org/ja/docs/Apps/Updating_apps