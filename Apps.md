todo: [過去のメモ](https://dynamis.etherpad.mozilla.org/osawarifx20121115) とか最近試した結果をまとめる形でFirefox OS のアプリ開発手順を書く。


----------------------------------------
### シミュレータでのアプリ開発


### シミュレータでのデバッグ


----------------------------------------
### 実機でのアプリ開発


### 実機でのデバッグ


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