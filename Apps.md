todo: [過去のメモ](https://dynamis.etherpad.mozilla.org/osawarifx20121115) とか最近試した結果をまとめる形でFirefox OS のアプリ開発手順を書く。

### manifest.webapp の作成
詳しいものは[アプリマニフェスト](https://developer.mozilla.org/ja/docs/Apps/Manifest)を参照されたし

これは最低限のもの
```
{
  "name": "My App",
  "description": "My elevator pitch goes here",
  "launch_path": "/",
  "icons": {
    "128": "/img/icon-128.png"
  },
  "developer": {
    "name": "Your name or organization",
    "url": "http://your-homepage-here.org"
  },
  "default_locale": "en"
}
```
`"launch_path"` は絶対パス(ルートパス)

CSS は相対パスでも平気。JavaScript はjQuery が使用できる。
### デザインテンプレートの使用
[ mozilla-b2g / Gaia-UI-Building-Blocks ](https://github.com/mozilla-b2g/Gaia-UI-Building-Blocks) を git clone か zip でダウンロード。

[Building Blocks](http://buildingfirefoxos.com/) にあるものから必要なものを自分のアプリのディレクトリへコピー。

----------------------------------------
### シミュレータでのアプリ開発
Simulator Dashboard - Firefox OS resource://r2d2b2g-at-mozilla-dot-org/r2d2b2g/data/content/index.html 
 でアプリの追加や更新を行う。詳しくは[こちら](https://github.com/dynamis/firefoxos/wiki/simulator)
### シミュレータでのデバッグ
Console にチェックを入れます。

----------------------------------------
### 実機でのアプリ開発
実際にインストールするためには ` navigator.mozApps.install("http://path.to/my/example.webapp"); ` で
アプリをインストールします。
### 実機でのデバッグ
`adb logcat` でデバッグログを見ることが可能。

----------------------------------------
### Marketplace に登録
サインインして [Submit an App](https://marketplace.firefox.com/developers/submit/app/manifest) にアクセスしてください。

#### Hosted App の場合
Device Type を選択し、マニフェストファイルの URL (e.g. http://path.to/my/example.webapp) を入力し Validate します。

誤ったパスなどを入力しますと、error が返されます。エラー部分を修正して、Validate してください。

##### ContentType ？
github pages として公開している場合は自動でマニフェストファイルの ContentType を設定してくれます。

自分のサーバーなどで公開する場合は、ContentType を設定してください。

例えば、apache の場合は、.hraccess に`AddType application/x-web-app-manifest+json .webapp` を追加します。

See also [マニフェストの提供](https://developer.mozilla.org/ja/docs/Apps/Manifest#Serving_manifests)

----------------------------------------
### <a id="troubleshooting" href="#troubleshooting">トラブルシューティング</a>

#### シミュレータで問題がある
[シミュレータのトラブルシューティング](https://github.com/dynamis/firefoxos/wiki/simulator#wiki-troubleshooting) もご覧ください。

#### mozilla と書かれた画面で止まって起動しない
B2G のエンジンは起動できているがホーム画面を正しく読み込みできない場合に黒画面の右下に mozilla のワードマークが表示されている状態で停止します。

エラーログに `manifest is null` というエラーが resource://gre/modules/Webapps.jsm や app://system.gaiamobile.org/shared/js/manifest_helper.js で出力されている場合、｀DOMApplicationRegistry: Could not parse JSON: ... /manifest.webapps ...` というエラーが resource://gre/modules/Webapps.jsm で出力されている場合などは、インストールされているアプリの manifest.webapp ファイルに何らかの問題があります。manifest ファイルが UTF-8 で書かれており、JSON 構文が間違っていないか (キー名を引用符でくくっているか、カンマを忘れていないかなど) 確認してください。

シミュレータでは問題となる manifest.webapp ファイルを持つアプリを削除しても (Undo できるようファイルが残っているため)、シミュレータをインストールしている Firefox を再起動するまでこの問題は解決しません。

#### インラインスクリプトが動かない
シュミレータで Add Directory してテストする場合など、Packaged App として開発している場合には CSP がデフォルトオンになっています。CSP のデフォルトでは HTML ページの \<script> タグ中に直接書いたインラインスクリプトは禁止されているため動作しません。独立した js ファイルに分離するか、アプリの CSP 設定を変更してください。

#### eval() が動かない
シュミレータで Add Directory してテストする場合など、Packaged App として開発している場合には CSP がデフォルトオンになっています。CSP がオンになっている場合に eval() (や Function コンストラクタ、setTimeout(), setInterval() など) にコードを文字列として与えることは禁止されています。許可するための方法はありません。eval() を使う場合は Web サイトから読み込む Hosted Apps として開発する必要があります。