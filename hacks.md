## アプリケーション管理
* アプリケーションは \<b2gprofile>/webapps ディレクトリの下に納められている。
* インストールしたアプリケーションは \<b2gprofile>/webapps/webapps.json というレジストリファイルで管理されている。
* アプリごとの情報が記録されているので、項目をコピーして適当に書き換えれば良い。

### Packaged アプリのレジストリ
* Packaged アプリのレジストリ項目はこのような感じ:

```
  "<アプリディレクトリ>": {
    "origin": "app://<アプリのドメイン>",
    "installOrigin": "app://<アプリのドメイン>",
    "receipt": null,
    "installTime": 1355031971549,
    "appStatus": 1,
    "localId": 44,
    "manifestURL": "app://<アプリのドメイン>/manifest.webapp",
    "basePath": "<b2gprofile>/webapps",
    "removable": true,
    "name": "<アプリ名>",
    "csp": ""
  },
```
* Packaged App は CSP が必須となっているが、制限を緩めたい場合は csp で設定する。ただし CSP 仕様をフルサポートしておらず解除できない制限もあるので素直に CSP 有効で動作するアプリを書くのが望ましい。
* manifestURL で指定したファイルが一つでも存在しないと B2G は起動画面で停止する
* manifest.webapp は \<b2gprofile>/webapps/<アプリディレクトリ>/manifest.webapp を読み込むようで、ファイルが無いと B2G が起動しない。しかし application.zip は \<bathPath>/<アプリディレクトリ>/application.zip を読み込んでくれるので、bathPath を application.zip は自由なところにおける。r2d2b2g をアンインストールしても削除されず、開発しやすいディレクトリに奥野もアリ。

### Hosted アプリのレジストリ
* install() 関数で Hosted アプリをインストールした場合、レジストリ項目はこのような感じ:

```
  "{7a9bb44f-7d6f-c54e-af1c-351f8eee8bfb}": {
    "name": "<アプリ名>",
    "csp": "",
    "installOrigin": "http://<アプリをインストールしたドメイン>",
    "origin": "http://<アプリのドメイン>",
    "receipts": [],
    "installTime": 1355035286641,
    "manifestURL": "http://<アプリのドメイン>/manifest.webapp",
    "appStatus": 1,
    "removable": true,
    "localId": 1001,
    "progress": 0,
    "installState": "installed",
    "downloadAvailable": false,
    "downloading": false,
    "readyToApplyDownload": false,
    "downloadSize": 0,
    "lastUpdateCheck": 1355035286641,
    "etag": "¥"12a4373-103-505f368c¥"",
    "basePath": "<b2gprofile>/webapps"
  },
```
* アプリのディレクトリはインストール時にランダムな SSID が生成される。同じアプリでもインストールするごとに異なるディレクトリになる。

## system.gaiamobile.org
### 起動ロゴを変更する 
* system.gaiamobile.org/application/resources/images/initlogo.png を好きな画像で置き換える。

### 起動ロゴの位置を変更する
* system.gaiamobile.org/application/index.html に書かれている CSS を書き換える
```
-      background: #000 url('./resources/images/initlogo.png') bottom right no-repeat;
+      background: #000 url('./resources/images/initlogo.png') center no-repeat;
```

### 起動音を変更する
* system.gaiamobile.org/application/resources/sounds/unlock.ogg を好きな音声ファイルで置き換える。

## wallpaper.gaiamobile.org
### 壁紙を追加する
* wallpaper.gaiamobile.org/application/resources/320x480/ 配下に好きな画像を配置する。
* wallpaper.gaiamobile.org/application/pick.html で \<div id="wallpapers"> 配下に \<img class="wallpaper" src="resources/320x480/*****.png"> を追加する

## アプリケーション管理
### アプリケーションレジストリ
* アプリケーションは \<b2gprofile>/webapps ディレクトリの下に納められている。

### アプリを追加する
* アプリケーションの追加

### 
