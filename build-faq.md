## FAQ

### ビルド環境は？
Mac か Linux (Ubuntu 推奨). Windows ユーザは素直に Ubuntu 入れるのがよいです。

### サポートされている機種は？
* [開発プレビュー端末 Keon & Peak by Geeksphone](http://www.geeksphone.com/)
* MDN の公式ドキュメントを参照: [Firefox OS ビルドの必要条件](https://developer.mozilla.org/ja/docs/Mozilla/Boot_to_Gecko/B2G_build_prerequisites) - [原文](https://developer.mozilla.org/en-US/docs/Mozilla/Boot_to_Gecko/Firefox_OS_build_prerequisites)
  * Tier 1: Unagi, Otoro, Pandaboard
  * Tier 2: Samsung Nexus S, Samsung Nexus S 4G
  * Tier 3: Samsung Galaxy S2, Samsung Galaxy Nexus
  * Android 4.0 の動作するデバイスには比較的容易にポート可能
* そのほかにも Bugzilla や B2G の ML を漁るといろんな端末のパッチが見つかりますので、適当に探して頑張ってください。ただし、ハードウェアホームキーのない端末の場合、アプリからホーム画面に戻れない悲しい環境になります。そういう場合はボリュームキーとかをホームキーに割り当てると比較的幸せになれるようです。
  * Nexus 7 - [Bug 784415 - Add b2g manifest for nexus-7 JB](https://bugzilla.mozilla.org/show_bug.cgi?id=784415)
  * Xperia E - [Experimental Firefox OS software for Xperia™ E available for developers [ROM]](http://developer.sonymobile.com/2013/02/27/experimental-firefox-os-software-for-xperia-e-available-for-developers-rom/)


## <a id="troubleshooting" href="#troubleshooting">Trouble Shooting</a>

### ビルド中にクラッシュする

低スペックマシンでビルドすると 16 スレッド平行ビルドする時に OS クラッシュしたりする。
gonk-misc/Android.mk の GECKO_MAKE_FLAGS ?= -j16 とされているオプションを自分のマシンの CPU コア数に修正

```
$ grep -r _MAKE_FLAGS gecko gonk-misc
# 以下のファイルで -j12 以上になっている
gecko/b2g/config/mozconfigs/macosx64_gecko/nightly:mk_add_options MOZ_MAKE_FLAGS="-j12"
gecko/browser/config/mozconfigs/macosx-universal/nightly:mk_add_options MOZ_MAKE_FLAGS="-j12"
gecko/browser/config/mozconfigs/macosx-universal/shark:mk_add_options MOZ_MAKE_FLAGS="-j12"
gecko/browser/config/mozconfigs/macosx32/debug:mk_add_options MOZ_MAKE_FLAGS="-j12"
gecko/browser/config/mozconfigs/macosx64/debug:mk_add_options MOZ_MAKE_FLAGS="-j12"
gecko/browser/config/mozconfigs/macosx64/debug-asan:mk_add_options MOZ_MAKE_FLAGS="-j12"
gonk-misc/Android.mk:GECKO_MAKE_FLAGS ?= -j16
```

### ccache で止まる

デフォルトキャッシュサイズが 1GB しかないので大きくする。以前は 2GB 以上を推奨だったが今は 3GB 以上を推奨。
```
ccache --max-size 3GB
```

### gcc version

gcc 4.6 をインストールしてないと警告が表示される。正しく動作するビルドができないので gcc 4.6 をインストールすること。homebrew であれば mozilla の用意している bootstrap-mac.sh スクリプトでパッチ入り gcc がインストールされる。

### 'M_PI' undeclared

Mac で Emulator ビルド時に external/qemu/Makefile.android ファイルで次のエラーが出る。gcc が標準以外のヘッダを含んでいないからで、次のパッチで修正すればよい
```
diff --git a/Makefile.android b/Makefile.android
index 195c061..61fd889 100644
--- a/Makefile.android
+++ b/Makefile.android
@@ -75,6 +75,7 @@ endif
 
 ifeq ($(HOST_OS),darwin)
     MY_CFLAGS += -mdynamic-no-pic -D_DARWIN_C_SOURCE=1
+    MY_CFLAGS += -DM_PI=3.14159265358979323846264338327950288   #/* B2G_fix: not finding M_PI constant */
 
     # When building on Leopard or above, we need to use the 10.4 SDK
     # or the generated binary will not run on Tiger.
```

### Fake Java Warning

Mac 標準の Java だと次のようなメッセージが出るが問題ない。  
see: https://github.com/mozilla-b2g/B2G/issues/61
```
You are attempting to build with the incorrect version
of java.
 
Your version is: Fake java 1.6.0 revisiion.
The correct version is: Java SE 1.6.
```

### ./repo sync できない

パッチをあてて書き換えているファイルがあると git pull できずに ./repo sync の途中で次のようにエラーを吐いて停止する。
```
error: gaia/: gaia.git checkout 5cb6a64dbf643e2c8774f4aadedd57a6e0d6dafb 
error: gonk-misc/: gonk-misc checkout 2f8c7d3546bda16b02a61b422786919875c19f15 
```
書き換えてるファイルを戻してから sync し再度パッチをあてること。

### Heimdall flashing failed

Heimdall のバージョンによっては flash.sh 実行時に次のエラーが出ることがある。書き込みはできているのだが、スクリプトがそこで止まって気持ち悪いので古いバージョンをインストールする。

```
Heimdall flashing failed.
Restart your system if you've just installed heimdall.
```

### 起動ロゴ画面で止まる

* mozilla のロゴとか Firefox OS のロゴとかだけがでて止まる場合、Gecko は起動しているが homescreen が正しく読み込めてない状態。gaia のインストールパスが間違っているとか、homescreen アプリが壊れてるとか、パーミッション管理の sqlite が壊れてるといった状況。
* flash.sh gaia して起動しなくなった場合、gaia のリセットも必要なことがある。
```
cd gaia
make reset-gaia
```

## カメラが動作しない。電話が動作しない。×××が動作しない
* メインでサポートされている開発デバイス以外はいろんなものが動作しなくなっていきます。自力で解決するパッチを書くか、諦めましょう。

## Nexus S

* WiFi の設定ができない場合は設定ファイルを直接編集する
* /etc/wifi/wpa_supplicant.conf (/data/wifi/wpa_supplicant.conf かも？)
* ファイルが存在しない場合に作ると root 所有で読めないことがある。その場合 adb shell で接続して chmod する。

```
update_config=1
ctrl_interface=wlan0
eapol_version=1
ap_scan=1
fast_reauth=1

network={
	ssid="<SSID>"
	psk="<PASSWORD>"
	key_mgmt=WPA-PSK
	priority=1
}
```

## Galaxy S2
* 2012/12 時点のビルドでは起動後しばらくして画面描画がなめらかでなくなったり、海外モデルだと引っかかってまともに更新されなくなることがあります。カメラも使えなくなりました。あまりまともにサポートされてません。
* Galaxy S2 の場合は GAIA_INSTALL_PARENT (gaia のインストールパス)の変更が必要。
* GAIA_INSTALL_PARENT?=/system/b2g