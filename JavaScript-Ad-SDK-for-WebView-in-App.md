# アプリ内のWebViewでの広告表示

ブラウザで閲覧されるWebサイトの広告タグと同様に、管理ツールで発行した広告タグを用いてアプリのWebView内にも広告の表示が可能です。
しかし、Webサイト上の広告とアプリ内の広告ではRTB(リアルタイム入札)を有効にする設定が異なります。
このドキュメントではアプリ内の広告における設定を紹介します。

## 概要

Webページにおける広告表示と同様に、管理ツール上から広告タグを取得して表示させたい箇所にタグを設置します。広告タグ単体でも広告の表示は可能ですが、パラメータを設定することでRTB(リアルタイム入札)が実施されます。

### 広告タグが使用するパラメータ

* IDFA
* LAT (Limit Ad Tracking)
* バンドルID

上記のパラメータは、WebViewが読み込むHTML内でグローバル変数geparamsに設定しておくと広告タグがRTBに使用されます。

広告タグの設置とパラメータの設定イメージ

```
<script>
  geparams = {};
  geparams.idfa = 'xxxx';    // アプリから取得したIDFA
  geparams.lat =  false;  　　// アプリから取得したLimit Ad Tracking
  geparams.bundle = 'xxx';  // アプリから取得したバンドルID
</script>

<script src="http://(広告).js"></script>

```

実際の実装ではアプリの情報を取得しWebView内のJavaScriptで利用するための連携が必要です。詳しい実装方法については以下で紹介します。


## アプリの実装

### App Transport Security の設定

WebView内に広告を表示可能にするため、App Transport Security を無効にしておきます。（一部広告はHTTPSに対応していないため）

アプリの Info.plist に以下の記述を追記してください。

```
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

### 外部ブラウザ起動用キーワードの設定

管理画面で登録済みの外部ブラウザ起動用キーワード文字列をアプリ側にも設定します。アプリで読み込むHTMLファイルのheaderタグ内で最初に、以下のように設定します。管理画面で設定したキーワード文字列を配列で指定してください(キーワードが一つの場合でも同様です)。

```
<script>
    var clickkeywords = window.clickkeywords || {};
    clickkeywords = ["opensafari", "browser_open"];
</script>
```

### 広告タグを貼る

対象のWebページのHTML内の広告を表示したい箇所に広告タグを貼ります。

```
<script type="text/javascript" src="http://(広告).js"></script>
```

### <a name="logging">ログ出力

RTBに使用するパラメータが設定されていなくても広告自体は表示されます。

しかし、RTBは行われません。

パラメータが正しくされているか確認する方法としてログ出力の方法が用意されています。

下記のタグをパラメータ設定処理の後に設置してください。

```
<script type='text/javascript' src='http://js.gsspcln.jp/l/jssdk_debug.js'></script>
```

#### コンソールの出力

・パラメータの設定に成功している場合

```
idfa=xxx　 (xxxにはアプリから取得した値が表示される)
lat=xxx
bundle=xxx
```

・パラメータの設定に失敗している場合

```
idfa=undifined
lat=undifined
bundle=undifined
```

WebVeiw内のコンソールの出力は、SafariからWebインスペクターを起動して確認できます。

## ネイティブのコードの修正

ネイティブのコードも修正する必要があります。以下を参照してください。

 - [[UIWebViewでの実装|Ad-Settings-UIWebView]]
 - [[WKWebViewでの実装|Ad-Settings-WKWebView]]