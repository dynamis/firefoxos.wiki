Firefox OS 関連のドキュメントリンク集です。

メディアやブログでの掲載記事については別途 [article ページ](article) にまとめています

## <a id="firefoxos" href="#firefoxos">Firefox OS</a>
* [Firefox OS](https://developer.mozilla.org/ja/docs/Mozilla/Firefox_OS) - [原文](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox_OS)
  * [Firefox OS 概論](https://developer.mozilla.org/ja/docs/Mozilla/Firefox_OS/Introduction) - [原文](https://developer.mozilla.org/en-US/docs/Mozilla/Boot_to_Gecko/Introduction)
  * [Firefox OS architecture](https://developer.mozilla.org/ja/docs/Mozilla/Firefox_OS/Architecture)
  * [Debugging on Firefox OS](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox_OS/Debugging)
     * [Setting up to debug on Firefox OS using Firefox developer tools](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox_OS/Debugging/Setting_up)
     * 2013/01 現在リモートデバッグは無効化されている
  * [Troubleshooting Boot to Gecko](https://developer.mozilla.org/ja/docs/Mozilla/Boot_to_Gecko/Troubleshooting)
* [Gaia/Hacking](https://wiki.mozilla.org/Gaia/Hacking)
  * [**Gaia Technical Walkthrough**](https://docs.google.com/presentation/d/1TLGwqBJs3Tb1ZcEhL7xURcImqqAebYxz4EM2GzmOl_U/edit)
* 開発者向け端末
  * [Keon/Peak by Geeksphone](http://www.geeksphone.com/)


## <a id="apps" href="#apps">アプリケーション開発</a>
* [Foundations of an HTML5 Web app](https://marketplace.firefox.com/developers/docs/)
  * [Firefox OS](https://marketplace.firefox.com/developers/docs/firefox_os)
  * [Using Firefox OS Simulator](https://marketplace.firefox.com/developers/docs/using_firefox_os_simulator)
  * [Manifest](https://marketplace.firefox.com/developers/docs/manifests)
     * [Manifest FAQ](https://marketplace.firefox.com/developers/docs/manifest_faq)
     * [validator](https://marketplace.firefox.com/developers/validator)
* [Web Apps](https://developer.mozilla.org/ja/docs/Apps) - [原文](https://developer.mozilla.org/en-US/docs/Apps)
  * [**App Manifest**](https://developer.mozilla.org/ja/docs/Apps/Manifest) - [原文](https://developer.mozilla.org/en-US/docs/Apps/Manifest)
  * [Open Web Apps for Android](https://developer.mozilla.org/ja/docs/Apps/Apps_for_Android) - [原文](https://developer.mozilla.org/en-US/docs/Apps/Apps_for_Android)
* アプリケーションのテンプレート
  * [https://hacks.mozilla.org/2013/01/introducing-the-firefox-os-boilerplate-app/](https://hacks.mozilla.org/2013/01/introducing-the-firefox-os-boilerplate-app/)
  * [App Templates](https://marketplace.firefox.com/developers/docs/templates)
  * [App Generator](https://marketplace.firefox.com/developers/docs/app_generator)
* 標準アプリのデザインテンプレート
  * [**Reusable UI Components for Firefox OS**](http://buildingfirefoxos.com/)
  * [Building Blocks](http://mozilla-b2g.github.com/Gaia-UI-Building-Blocks/)
  * [Design Pattern](https://wiki.mozilla.org/Gaia/Design/Patterns)
* アプリケーションの種類と権限管理
  * [**Apps - Security**](https://wiki.mozilla.org/Apps/Security) - セキュリティモデル、アプリの種類などの定義
     * [Hosted App](https://wiki.mozilla.org/Apps/Security#Hosted_apps) / [Packaged App](https://wiki.mozilla.org/Apps/Security#Packaged_apps)
        * Packaged App では [CSP](https://developer.mozilla.org/ja/docs/Security/CSP_%28Content_Security_Policy%29) が有効になることに注意！
     * [Web Content](https://wiki.mozilla.org/Apps/Security#Normal_web_content) / [Installed Web App](https://wiki.mozilla.org/Apps/Security#Installed_privileged_application) / [Privileged App](https://wiki.mozilla.org/Apps/Security#Installed_privileged_application) / [Certified App](https://wiki.mozilla.org/Apps/Security#Certified_application)
  * [Permission Matrix](https://docs.google.com/spreadsheet/ccc?key=0Akyz_Bqjgf5pdENVekxYRjBTX0dCXzItMnRyUU1RQ0E#gid=0) - どの API がどの Type のアプリに許可されているか
  * [PermissionsTable.jsm](http://mxr.mozilla.org/mozilla-central/source/dom/apps/src/PermissionsTable.jsm#36) - 各 API の Type 別制限定義
* CSP (Content Security Policy)
  * インラインスクリプトや eval, 文字列引数の Function/setTimeout/setInterval などが使えない
  * [MDN - CSP (Content Security Policy)](https://developer.mozilla.org/ja/docs/Security/CSP_%28Content_Security_Policy%29)
  * [Firefox Security Features - CSP](http://www.slideshare.net/dynamis/firefox-security-features/22)

## <a id="series" href="#series">Web API</a>
* [Web API](https://wiki.mozilla.org/WebAPI)
  * [Documentation status](https://developer.mozilla.org/en-US/docs/WebAPI/Doc_status)
  * [System level APIs in W3C WGs](https://docs.google.com/spreadsheet/ccc?key=0AumnENZtWRzYdG0tcmh4S1pfNUM1OXZVUW1WWDVLYlE) - API と標準化している WG の対応表
* アプリ間連携 (Web Activities, Android で言えば Intent)
  * [Introducing Web Activities](https://hacks.mozilla.org/2013/01/introducing-web-activities/)

## <a id="debug" href="#debug">デバッグ</a>
* リモートデバッグ
  * [Remote Debugging Firefox OS with Weinre](https://hacks.mozilla.org/2013/01/remote-debugging-firefox-os-with-weinre/) - Chrome でリモートデバッグ

## <a id="marketplace" href="#marketplace">Firefox Marketplace</a>
* [Firefox Marketplace](http://www.mozilla.jp/apps/)
  * [Marketplace Submission](https://marketplace.firefox.com/developers/docs/mkt_submission)
  * [Submitting an app to the Firefox Marketplace](https://developer.mozilla.org/en-US/docs/Apps/Submitting_an_app)
  * [**Marketplace review criteria**](https://developer.mozilla.org/en-US/docs/Apps/Marketplace_review_criteria)

## <a id="build" href="#build">ビルドとポーティング</a>
* [Building and installing Firefox OS](https://developer.mozilla.org/en-US/docs/Mozilla/Boot_to_Gecko/Building_and_installing_Firefox_OS)
  * [Customization with the .userconfig file](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox_OS/Customization_with_the_.userconfig_file) - ビルド設定のカスタマイズファイル
* [Porting Firefox OS](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox_OS/Porting)
  * [Firefox OS: Devices and Dark Matter](http://autonome.wordpress.com/2013/01/15/firefox-os-devices-and-dark-matter/)
  * [Pandaboard](https://developer.mozilla.org/ja/docs/Mozilla/Boot_to_Gecko/Pandaboard) - [原文](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox_OS/Pandaboard)
  * [Make b2g work on minimal ubuntu/debian linux image](https://bugzilla.mozilla.org/show_bug.cgi?id=731498)
* Developer Preview Phone
  * [Announcing the Firefox OS Developer Preview Phone!](https://hacks.mozilla.org/2013/01/announcing-the-firefox-os-developer-preview-phone/)

## <a id="rom" href="#rom">公開 ROM</a>
* SONY Xperia E
  * [Experimental Firefox OS software for Xperia™ E available for developers [ROM]](http://developer.sonymobile.com/2013/02/27/experimental-firefox-os-software-for-xperia-e-available-for-developers-rom/)