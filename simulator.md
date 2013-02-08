## Firefox OS シミュレータ

### ダウンロード
* リリース版: https://addons.mozilla.org/ja/firefox/addon/firefox-os-simulator/
* 最新開発版: http://people.mozilla.com/~myk/r2d2b2g/
* FTP: https://ftp.mozilla.org/pub/mozilla.org/labs/r2d2b2g/
  * シミュレータと環境の組み合わせによっては正常動作しないことがあります。正しく動作しない場合は一度アンインストールしたり、FTP から別のバージョンをダウンロードして試してください。

### Firefox OS Simulator (r2d2b2g) とは
[Firefox OS のデスクトップビルド](https://developer.mozilla.org/ja/docs/Mozilla/Boot_to_Gecko/Using_the_B2G_desktop_client) と B2G 用のプロファイルにいくつか開発者向けの機能を追加して、拡張機能の形にまとめたもの。Firefox OS アプリはまずシミュレータ上で開発して最後に実機で試す感じで進めるのが楽です。

* [シミュレータ紹介スライド by catback](http://www.slideshare.net/catback/firefox-os-simulator)
* [Developer Hub - Firefox OS Simulator](https://marketplace.firefox.com/developers/docs/firefox_os_simulator)
  * [MDN - Using Firefox OS Simulator](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox_OS/Using_Firefox_OS_Simulator)
  * [シミュレータのプロトタイプ公開アナウンス記事](https://hacks.mozilla.org/2012/11/announcing-the-prototype-firefox-os-simulator/)

### 使い方
シミュレータをインストールすると Firefox ボタン (ツールバー表示時や Mac ではツールメニュー) 下のWeb 開発メニューに "Firefox OS Simulator" が追加され、そのメニューを開くとシミュレータのダッシュボード (起動・管理) 画面が表示されます。

ダッシュボード左側の「Stopped」と書かれているボタンを押すとシミュレータ (デスクトップビルド) が別プロセス別ウィンドウで起動します。console と書かれているチェックボックスをオンにしていると同時にエラーコンソールも表示されます。

* ハードウェアキーの割り当てについてはヘルプ (resource://r2d2b2g-at-mozilla-dot-org/r2d2b2g/data/content/index.html#help) に書いてあります:
  * Home key (Fn + LeftArrow on Mac): Home Button
  * End key (Fn + RightArrow on Mac): Power Button
  * PageUp/PageDown keys (Fn + UpArrow/DownArrow on Mac): Volume Up/Down buttons

新しいアプリを作ってテストする場合は「Add Directory」ボタンで manifest.webapp ファイルを選択してシミュレータにインストールさせてください。標準で入っているアプリを書き換えたい場合は \<webapps>/******.gaiamobile.org/application.zip を展開し、中身を書き換え、再び zip してください。

----------------------------------------
### ディレクトリパス
#### Firefox のプロファイルディレクトリ
[Firefox のプロファイルディレクトリ](https://support.mozilla.org/ja/kb/profiles-where-firefox-stores-user-data) は「ヘルプ」→「トラブルシューティング」メニューで開く about:support ページ の「アプリケーション基本情報」にある「フォルダを開く (Macでは Finder で表示)」ボタンをクリックすれば開けます。

* \<firefoxprofile@win> := %APPDATA%¥Mozilla¥Firefox¥Profiles¥xxxxxxxx.default
  * \<%APPDATA%@winvista~> := C:¥Users¥\<username>¥AppData¥Roaming¥Mozilla¥Firefox¥Profiles¥xxxxxxxx.default¥
  * \<%APPDATA%@winxp/2000> := C:¥Documents and Settings¥\<username>¥Application Data¥ 
* \<firefoxprofile@mac> := ~/Library/Application support/Firefox/Profiles/xxxxxxxx.default 
* \<firefoxprofile@linux> := ~/.mozilla/firefox/xxxxxxxx.default

ここで xxxxxxxx.default というのは salt と呼ばれる乱数 8 文字 + ".default" のディレクトリです

#### Firefox OS Simulator インストールパス
Firefox の拡張機能はプロファイルディレクトリの中にあります。シミュレータの場合は次のパスになります:

* \<r2d2b2g> := \<firefoxosprofile>/extensions/r2d2b2g@mozilla.org

#### B2G デスクトップビルドパス
シミュレータ内の B2G デスクトップビルドは次のパスにあります:

* \<b2g>/resources/r2d2b2g/data/win32/b2g/b2g.exe
* \<b2g>/resources/r2d2b2g/data/mac64/B2G.app/Contents/MacOS/b2g

#### B2G プロファイルディレクトリ
シミュレータで使用する B2G プロファイルディレクトリは次のパスにあります:

* \<b2gprofile> := \<r2d2b2g>/profile = \<firefoxprofile>/extensions/r2d2b2g@mozilla.org/profile
   * 初期のシミュレータでは \<b2gprofile> := \<r2d2b2g>/resources/r2d2b2g/data/profile でした

#### B2G プロファイルディレクトリ＠実機
Firefox OS 実機端末ではプロファイルディレクトリは通常次のパスにあります:

* \<b2gprofile> := /data/b2g/mozilla/xxxxxxxx.default

#### Web Apps ディレクトリ
Firefox OS でインストールしたアプリは B2G プロファイル配下の webapps ディレクトリに入ります:

* \<webapps> := \<b2gprofile>/webapps

----------------------------------------
### Trouble Shooting

#### Add Directory でインストールできない
manifest.webapp が正しく書かれているか確認してください。必須の項目が含まれているか、文字コードが UTF-8 であるか、JSON フォーマットとして Valid であるか。何らかの問題がある場合はエラーコンソールに JSON Parse エラーとか項目がないとかメッセージが表示されます。エラーコンソールを確認してみてください。

#### Mac の Finder で Firefox のプロファイルが見つからない
OS X 10.7 以降はデフォルトでは ~/Library が Finder で表示されません。option キーまたは alt キーを押しながら「ライブラリ」を選択してください。あるいはターミナルで `cd ~/Library/Application support/Firefox/Profiles/` のように下っていったり `open ~/Library/` のようにして Finder で隠しディレクトリを直接開いてください。

もちろん上記の説明通り Firefox の about:support から開くのが一番簡単です。

#### Mac の Finder で r2d2b2g のディレクトリまでたどり着けない
環境によっては表示されないディレクトリがあるようです。Web 開発者なら .htaccess とかも見えるようにしたいでしょうし [TinkerTools](http://www.bresink.com/osx/TinkerTool.html) とか使って見えるようにしてしまうのが良いかもしれません。

* TinkerTool -> Finder -> Finder 設定 -> 隠されたファイルおよびシステムファイルを表示する

#### application.zip 書き換えて再起動したら動かない
application.zip を展開、編集してから再圧縮するときには manifest.webapp などのファイルが zip 内のルートにある形で圧縮しなければなりません。application ディレクトリを選択して zip を作るのではなく、その中の全てのファイルを選択して zip を作ってください。

#### オススメの zip 圧縮ツールは？
Mac では [Clean Archiver](http://www.sopht.jp/cleanarchiver/downloads.html) なら .DS_Store とかゴミファイルが入りませんのでオススメです。Windows/Linux は適当に。