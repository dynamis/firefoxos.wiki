todo: [過去のメモ](https://dynamis.etherpad.mozilla.org/osawarifx20121115) とか最近試した結果をまとめる形でFirefox OS のアプリ開発手順を書く。


----------------------------------------
### シミュレータでのアプリ開発


### シミュレータでのデバッグ


----------------------------------------
### 実機でのアプリ開発


### 実機でのデバッグ


----------------------------------------
### トラブルシューティング

#### シミュレータで Add Directory しても何も起きない
manifest.webapp が正しくない場合や、必要な項目が含まれていない場合には何も起きないことがあります。シミュレータの Add Directory の処理中にエラーが発生してしており、(Firefox OS シミュレータでなく) Firefox のエラーコンソールを開けばシミュレータ (r2d2b2g) のエラーメッセージが残されているはずです。

例えば、manifest ファイルの仕様上は本来必須じゃないはずですが、一部のバージョンのシミュレータでは icons が不足している場合次のようなエラーログが残ります:
```
r2d2b2g: An exception occurred.
Traceback (most recent call last):
  File "resource://r2d2b2g-at-mozilla-dot-org/addon-sdk/lib/sdk/timers.js", line 31, in notify
    callback.apply(null, args);
  File "resource://r2d2b2g-at-mozilla-dot-org/addon-sdk/lib/sdk/content/worker.js", line 109, in onContentEvent/<
    self._emit.apply(self, JSON.parse(args));
  File "resource://r2d2b2g-at-mozilla-dot-org/addon-sdk/lib/sdk/deprecated/events.js", line 123, in _emit
    return this._emitOnObject.apply(this, args);
  File "resource://r2d2b2g-at-mozilla-dot-org/addon-sdk/lib/sdk/deprecated/events.js", line 153, in _emitOnObject
    listener.apply(targetObj, params);
  File "resource://r2d2b2g-at-mozilla-dot-org/addon-sdk/lib/sdk/content/worker.js", line 221, in postMessage
    self._addonWorker._emit('message', data);
  File "resource://r2d2b2g-at-mozilla-dot-org/addon-sdk/lib/sdk/deprecated/events.js", line 123, in _emit
    return this._emitOnObject.apply(this, args);
  File "resource://r2d2b2g-at-mozilla-dot-org/addon-sdk/lib/sdk/deprecated/events.js", line 153, in _emitOnObject
    listener.apply(targetObj, params);
  File "resource://r2d2b2g-at-mozilla-dot-org/r2d2b2g/lib/main.js", line 634, in onMessage
    this.kill(function() {
  File "resource://r2d2b2g-at-mozilla-dot-org/r2d2b2g/lib/main.js", line 544, in simulator.kill
    onKilled();
  File "resource://r2d2b2g-at-mozilla-dot-org/r2d2b2g/lib/main.js", line 635, in onMessage/<
    simulator.addAppByDirectory();
  File "resource://r2d2b2g-at-mozilla-dot-org/r2d2b2g/lib/main.js", line 102, in simulator.addAppByDirectory
    let size = Object.keys(webapp.icons).sort(function(a, b) b - a)[0] || null;
TypeError: webapp.icons is not an object
```

#### シミュレータでアプリ名が文字化けしている
シュミレータで Add Directory した manifest.webapp の文字エンコーディングが UTF-8 となっていない場合、文字化けして正しく登録できません。アプリを削除、manifest.webapp ファイルを UTF-8 に変換、再度登録してください。

#### mozilla と書かれた画面で止まって起動しない
シュミレータのエンジンは起動できているがホーム画面を正しく読み込みできない場合に黒画面の右下に mozilla のワードマークが表示されている状態で停止します。

エラーログに `manifest is null` というエラーが resource://gre/modules/Webapps.jsm や app://system.gaiamobile.org/shared/js/manifest_helper.js で出力されている場合、｀DOMApplicationRegistry: Could not parse JSON: ... /manifest.webapps ...` というエラーが resource://gre/modules/Webapps.jsm で出力されている場合などは、インストールされているアプリの manifest.webapp ファイルに何らかの問題があります。manifest ファイルが UTF-8 で書かれており、JSON 構文が間違っていないか (キー名を引用符でくくっているか、カンマを忘れていないかなど) 確認してください。

シミュレータでは問題となる manifest.webapp ファイルを持つアプリを削除しても (Undo できるようファイルが残っているため)、シミュレータをインストールしている Firefox を再起動するまでこの問題は解決しません。

#### インラインスクリプトが動かない
シュミレータで Add Directory してテストする場合など、Packaged App として開発している場合には CSP がデフォルトオンになっています。CSP のデフォルトでは HTML ページの \<script> タグ中に直接書いたインラインスクリプトは禁止されているため動作しません。独立した js ファイルに分離するか、アプリの CSP 設定を変更してください。

#### eval() が動かない
シュミレータで Add Directory してテストする場合など、Packaged App として開発している場合には CSP がデフォルトオンになっています。CSP がオンになっている場合に eval() (や Function コンストラクタ、setTimeout(), setInterval() など) にコードを文字列として与えることは禁止されています。許可するための方法はありません。eval() を使う場合は Web サイトから読み込む Hosted Apps として開発する必要があります。