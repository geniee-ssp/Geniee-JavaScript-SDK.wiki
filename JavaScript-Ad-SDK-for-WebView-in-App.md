# アプリ内のWebViewでの広告表示

JavaScriptで処理が行われる広告タグはWebサイトをブラウザで閲覧する際と同様に、スマートフォンアプリのWebView内でも機能し広告を表示します。  
しかし、ブウラウザで閲覧される広告とアプリのWebViewで閲覧される広告ではRTB(リアルタイム入札)を有効にする設定が異なります。
このドキュメントではWebViewを使用したアプリにおける広告タグの導入方法を紹介します。

## タグの設置

WebViewが読み込むページに、管理ツールで登録したタグを設置します。
そしてアプリを起動すると広告は表示されるようになります。
しかしこの状態ではRTBは行われません。

```
<html>
  <head>
    <title>WebViewで読み込まれるページ</title>
  </head>
  <body>
    <script type="text/javascript" src="発行した広告タグ.js"></script>
  </body>
</html>
```

## RTBパラメータの設定

アプリ内広告のRTBに使用するパラメータは以下のものがあります。

* idfa (iOSでは"Identification For Advertisers"、Androidでは"Advertising ID")
* lat (Limit Ad Tracking)
* bundle (iOSでは"Bundle Id"、Androidでは"Package Name")

上記のパラメータをグローバル変数geparamsに設定すると広告タグがRTBに使用します。

```
<html>
  <head>
    <title>WebViewで読み込まれるページ</title>
  </head>
  <body>

    <script>
      var geparams = {};
      
      // アプリから取得した値を設定する
      geparams.idfa = 'xxxx';
      geparams.lat =  false;  　　
      geparams.bundle = 'xxx'; 
    </script>

    <script type="text/javascript" src="発行した広告タグ.js"></script>
  </body>
</html>
```

## 詳細な実装について

RTBに使用するパラメータはアプリのネイティブ処理で取得する必要があります。
そしてWebVeiw内のJavaScriptで利用できるように連携しなければなりません。
この実装方法はプラットフォームによって異なります。

各プラットフォーム毎に下記のページで詳細を紹介します。

* iOS UIWebViewを使用する場合
* iOS WkWebViewを使用する場合
* Androidの場合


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
