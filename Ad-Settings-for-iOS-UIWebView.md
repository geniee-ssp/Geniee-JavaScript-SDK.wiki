# iOS UIWebViewで広告を表示する場合の実装

[[WebView内の広告タグ導入|JavaScript Ad SDK for WebView in App]]の詳細な実装について紹介します。

サンプルは[こちら](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/UIWebViewSample)にあります。
以下ではサンプルを参考に実装の説明をしています。

## 注意事項
正常にWebView内に広告を表示させるため、App Transport Securityの設定を変更する必要があります。  


配信される広告の中にはHTTPSによる通信に対応していないものもあるため、全てのHTTP通信を許可します。
アプリの Info.plist に以下の記述を追記してください。

```
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

## サンプル実装内の主要なファイルの説明

* ViewController.m
    * WebViewを表示するクラスです。
    * このサンプルではローカルのtest.htmlを読み込んでいます。
* AppData.m
    * IDFAやLAT、バンドルID、キャリアの取得を行っているクラスです。
* test.html
    * WebViewで表示させるページです。


## WebViewで表示させるページの編集

WebViewで表示させるページ内に広告タグを設置します。
そして、その広告タグが呼び出される前にJavaScript上でアプリの各種情報をグローバル変数に設定します。

[サンプル](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/UIWebViewSample/UIWebViewSample/test.html)のtest.htmlでは
まずiFrameを作成してネイティブの処理を呼び出し、アプリの情報を取得します。
さらにその処理がJavaScriptを呼び出してアプリの情報を引き渡すことを可能にしています。

```
<script>
     // 広告タグで利用するグローバル変数
     var geparams = window.geparams || {};

     // グローバル変数geparamsにIDFA等をセットする関数。ネイティブから呼び出されます。
     function gnjs_setParameters(lat, idfa, bundle, carrier) {
         geparams.lat = lat;
         geparams.idfa = idfa;
         geparams.bundle = bundle;
         if (carrier) { geparams.carrier = carrier; }
     }

     // 以下の処理でネイティブの処理を呼び出します。
     //　処理の流れ
     //  1. iframeを作成
     //  2. iframeのに呼び出すネイティブ実装のURLを設定
     //  3. ネイティブ実装でアプリの各種データを取得
     //  4. setParametersがネイティブ実装から呼び出される。
     (function() {
         var iframe = document.createElement("iframe");
         iframe.src = "gnjsscheme:call_native"; // ネイティブを呼び出すようのURLを作成
         iframe.setAttribute("style", "display:none; width:0; height:0;");
         var cs = document.currentScript;
         cs.parentNode.insertBefore(iframe, cs);
     }());
</script>
```

## アプリ情報の取得

RTBで使用するパラメータに設定する項目はIDFA、LAT、バンドルID、キャリアです。

アプリ情報の取得方法は、[サンプル](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/UIWebViewSample/UIWebViewSample/)のAppData.h/AppData.mを参考にしてください。
IDFAおよびLATを取得するにはAdSupportを、キャリアを取得するにはCoreTelephonyをインポートする必要があります。

またIDFAを使用する場合は、アプリ審査する際にIDFAの使用を申告する必要があります。
詳細は[[こちらのページ|iOS App Submission]]をご覧ください。


## WebViewの制御

WebViewの処理内で
* JavaScriptとの連携
* 広告がタップされた際の処理
を制御します。

[サンプル](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/UIWebViewSample/UIWebViewSample/)のViewController.h/ViewController.mファイルを参考にしてください。

### JavaScriptとの連携

UIWebViewのshouldStartLoadWithRequestはHTTPリクエストが発生する度に呼び出されます。
この機能を利用して、JavaScriptとネイティブの処理間で値の受け渡しを行います。

1. JavaScriptで任意のURLをしてiFrameを作成
2. shouldStartLoadWithRequestでそのURLを捉えてネイティブの処理を実行
3. WebViewのstringByEvaluatingJavaScriptFromStringでJavaScript上に定義した関数を呼び出す

```
// 略

- (BOOL)webView:(UIWebView *)_webView
    shouldStartLoadWithRequest:(NSURLRequest *)request
                navigationType:(UIWebViewNavigationType)navigationType {

    NSURL *url = [request URL];
    NSString *urlString = [[request URL] absoluteString];

    // HTML側から呼ばれるネイティブ処理。ネイティブ側でIDFA、LAT、バンドルID、キャリアを取得し、HTML側に戻す。
    if ([[url scheme] isEqualToString:@"gnjsscheme"]) {
        if ([[url resourceSpecifier] hasPrefix:@"call_native"]) {
            NSString *js = [NSString stringWithFormat:@"gnjs_setParameters(%@, '%@', '%@', '%@');", ![AppData canTracking] ? @(true) : @(false), [AppData idfa], [AppData bundleId], [AppData carrierCode]];
            [webView stringByEvaluatingJavaScriptFromString:js];
        }
        return NO;
    }

    // 略

    return YES;
}
```

### 広告がタップされた際の処理

配信される広告はiFarmeを利用するケースがあります。
こうした広告をタップすると広告が表示されているiFrameの枠内でページが遷移されたり、期待する挙動になりません。

広告がタップされたらブラウザアプリを起動させて遷移先のページを表示させるのが妥当です。
こうした挙動を実現するには、下記のようにします。

1. 管理ツール上でゾーンの設定を編集し、広告URLに含める任意のキーワードを登録
2. shouldStartLoadWithRequestで登録キーワードを含むURLを捉えたら、広告のタップによるものと判断
3. そのURLをブラウザアプリで開く


```
// 略

- (BOOL)webView:(UIWebView *)_webView
    shouldStartLoadWithRequest:(NSURLRequest *)request
                navigationType:(UIWebViewNavigationType)navigationType {

    NSURL *url = [request URL];
    NSString *urlString = [[request URL] absoluteString];

    // 略

    // URLに外部ブラウザで起動するためのキーワードが含まれていたら外部ブラウザで開く処理
    // (広告に管理画面で設定したキーワードが設定され、広告をタップすると外部ブラウザで開く処理を実現する)
    // 下の例の、@"外部ブラウザ起動用キーワード"を登録済みのものに書き換える。
    if (navigationType == UIWebViewNavigationTypeLinkClicked) {
        if ([urlString rangeOfString:@"外部ブラウザ起動用キーワード"].location != NSNotFound) {
            [[UIApplication sharedApplication] openURL:url];
            return NO;
        }
    }

    return YES;
}
```

## 実装後の確認方法
広告タグを設置して、WebView内に広告が表示されていても
RTBのパラメータが正しく設定されていなければRTBは行われません。

パラメータが正しくされているか確認するためにログ出力する方法が用意されています。
下記のタグをパラメータ設定処理の後に設置してください。
コンソールにログが出力されるようになります。
iOSではWebインスペクターでコンソールのログを確認できます。

```
<script type='text/javascript' src='http://js.gsspcln.jp/l/jssdk_debug.js'></script>
```


・パラメータの設定に成功している場合のログ

```
idfa=xxx　 (xxxにはアプリから取得した値が表示される)
lat=xxx
bundle=xxx
carrier=xxx
```

・パラメータの設定に失敗している場合のログ

```
idfa=undifined
lat=undifined
bundle=undifined
carrier=undefined
```


## アプリ審査に申し込む際の注意

アプリの審査時に広告ID(IDFA)の使用に関する質問があります。広告配信に使用するため、適切に回答してください。
詳細は[[こちらのページ|iOS App Submission]]をご覧ください。