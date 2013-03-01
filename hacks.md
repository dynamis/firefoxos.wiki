Firefox OS 本体を書き換えたい場合のメモです

* [Firefox OS Simulator](https://github.com/dynamis/firefoxos/wiki/simulator)
* [ハッキング Firefox OS](https://dev.mozilla.jp/2012/12/hacking-firefox-os/) - 原文: [Hacking Firefox OS](https://hacks.mozilla.org/2012/11/hacking-firefox-os/)
* [Hacking Gaia](https://wiki.mozilla.org/Gaia/Hacking)
* [Foundations of an HTML5 Web app](https://marketplace.firefox.com/developers/docs/)
* [イントロ・チュートリアル解説記事リスト](https://github.com/dynamis/firefoxos/wiki/article#wiki-intro)
* [カスタマイズ解説記事リスト](https://github.com/dynamis/firefoxos/wiki/article#wiki-hacks)

## アプリケーション管理
* アプリケーションは \<b2gprofile>/webapps ディレクトリの下に納められている。
* インストールしたアプリケーションは \<b2gprofile>/webapps/webapps.json というレジストリファイルで管理されている。
  * いろいろいじって壊すと起動しない＆手動復旧不可能になるのでバックアップしておくことを推奨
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
    "localId": \<appId>,
    "manifestURL": "app://<アプリのドメイン>/manifest.webapp",
    "basePath": "<b2gprofile>/webapps",
    "removable": true,
    "name": "<アプリ名>",
    "csp": ""
  },
```
* Packaged App は CSP が必須となっているが、制限を緩めたい場合は csp で設定する。ただし CSP 仕様をフルサポートしておらず解除できない制限もあるので素直に CSP 有効で動作するアプリを書くのが望ましい。
  * eval 禁止を解除する unsafe-eval はサポートしていないしサポート予定もない。Packaged App では eval() や Function/setTimeout などにコードを文字列で渡す処理はできない。ライブラリ中で eval 使ってるものがあるので注意
* manifestURL で指定したファイルが一つでも存在しないと B2G は起動画面で停止する
* manifest.webapp は \<b2gprofile>/webapps/<アプリディレクトリ>/manifest.webapp を読み込むようで、ファイルが無いと B2G が起動しない。しかし application.zip は \<bathPath>/<アプリディレクトリ>/application.zip を読み込んでくれるので、bathPath を application.zip は自由なところにおける。r2d2b2g をアンインストールしても削除されず、開発しやすいディレクトリに奥野もアリ。
* localId で指定した \<appId> はアプリの権限管理をしているデータベース \<b2gprofile>/permissions.sqlite などでも使われるため、Gaia アプリはインストール後に \<appId> を変えてしまうと起動しなくなる。実機に書き込む際にアプリを追加すると reset-gaia しなければ起動しなくなるのはアプリ追加でそれぞれの ID が変わってしまうが permissions.sqlite 側が古いままになっているため。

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

## 新規アプリの追加
### シミュレータで Packaged アプリを追加
* ローカルでお茶を濁す場合の手順。
* アプリ用ディレクトリを作って webapp.manifest と HTML/CSS/JS ファイルを用意する。
* シミュレータの「Add Directory」で webapp.manifest を選択する。
* \<b2gprofile>/myapp\<appId>.gaiamobile.org ディレクトリに、webapp.manifest とそれが含まれていたディレクトリ全体を zip した application.zip が含まれる形でインストールされる。
* インストール時のファイルを zip してコピーしているので、その後読み込み元のディレクトリでファイルを書き換えても反映されないことに注意。

### シミュレータで Packaged アプリを手動追加
* シミュレータの機能を使わずにレジストリをいじって追加する場合の手順。
* \<b2gprofile>/webapps 配下に新しいアプリディレクトリを追加する。
* \<b2gprofile>/webapps/webapps.json ファイルにそのアプリの情報を追加する。最低限これくらいで大丈夫:

```
  "<アプリディレクトリ>": {
    "localId": <appID>,
    "origin": "app://<アプリのドメイン>",
    "installOrigin": "app://<アプリのドメイン>",
    "manifestURL": "app://<アプリのドメイン>/manifest.webapp",
    "basePath": "<b2gprofile>/webapps",
    "name": "<アプリ名>"
  },
```

* localId は既存のものと変えること。同じものがあるとホーム画面に出てこない(先に書いてる方が優先される？)。
* localId を設定しなかった場合は 1000 以上の数値を自動インクリメントで付与される。

### シミュレータで Hosted アプリを追加
* 真面目に Web で公開する場合の手順。
* 好きなドメインにアプリを公開する。webapp.manifest も含めることが望ましいが、なくともインストールしてテストは可能。
* シミュレータの Dashboard の テキストフィールドにアプリの URL または webapp.manifest の URL を入力して「Add URL」ボタンをクリックする。
* \<b2gprofile>/myapp\<appId>.gaiamobile.org ディレクトリに webmanifest だけがコピーされる(または自動生成される)形でインストールされる。

### 実機でアプリを手動追加
* 既存アプリやデータを残して Packaged App を追加したい場合、シミュレータで手動追加するときと同様にがんばる。
  * Hosted App なら実機のブラウザで開いてインストールするだけ
* ファイルの書き換えなどは adb pull/push コマンドですること、\<b2gprofile> ディレクトリのファイルパスが端末に依存することなどには注意が必要だが基本は一緒。
* Marketplace でアプリをインストールするのと同様に installPackage() させる方法もあるはずだが未確認。

### 実機でプリインストールアプリを追加
* 既存アプリやデータを消してもよい場合は gaia の標準アプリ一覧に追加して reset-gaia すればよい
* Gaia のデフォルトアプリは [gaia/apps ディレクトリ](https://github.com/mozilla-b2g/gaia/tree/master/apps) に入っているため、自分で作ったアプリのディレクトリを追加する。ディレクトリ名は小文字だけにすること。
* 端末を USB 接続して gaia ディレクトリで `make reset-gaia` することで gaia/apps ディレクトリのアプリをパッケージ化、レジストリの作成、既存データを削除して入れ直しが行われる

### 実機でユーザ設定ファイルを書き込み
```
cd gaia
adb shell "stop b2g"
adb push profile/user.js /data/local/
adb reboot
```

## Trouble Shooting
### File not found (app://system.gaiamobile.org/index.html)
* B2G の自動時にいきなり File not found エラーが出てくる場合
* アプリケーションレジストリ (webapps.json) に system.gaiamobile.org の登録情報が無い場合や、system.gaiamobile.org/application.zip を書き換えたが中身が正しくない場合に見られる。
* webaaps.json が壊れてる場合はバックアップから復元させましょう。
* system.gaiamobile.org/application.zip を書き換えた場合は zip のルートに index.html があるか確認してください。application ディレクトリを zip して application/index.html に入ってる状態などにしてしまうとダメです。

### 起動ロゴが表示されて止まる
* system.gaiamobile.org が読み込まれているが正常動作していない場合など
* webapps.json アプリケーションレジストリを壊した場合や、実機に書き込むときには webapps.json が自動生成されるが、アプリの数が以前と異なるとそれぞれの appId が変わるが permission.sqlite がそのままであり system.gaiamobile.org に適切な権限が与えられていない場合などに見られる。
* JSConsole には "NO SETTINGS PERMISSION FOR: app://system.gaiamobile.org" などといったエラーが出力される。
* 実機の場合は gaia リポジトリのディレクトリで make reset-gaia することでアプリとユーザデータ全部消して復旧可能。

### webapps.json が空になってしまった
* 構文エラーの JSON のまま B2G を起動したりすると空の json で上書きされる残念挙動。
* バックアップ大事。

## Coding Rule
* Gaia 本体にパッチを送る場合 JS のコードは [Closure Tools の gjslint](http://code.google.com/closure/utilities/docs/linter_howto.html) をパスする必要があるので注意  

```
sudo easy_install http://closure-linter.googlecode.com/files/closure_linter-latest.tar.gz
```
