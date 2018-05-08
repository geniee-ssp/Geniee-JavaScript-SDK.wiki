# Implementation when displaying advertisements with iOS UIWebView

it will introduce the detailed implementation of [[Introduction of ad tag in WebView|JavaScript Ad SDK for WebView in App]]

The sample is [here](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/UIWebViewSample)
Below is an explanation of implementation by referring to the sample.

## Notes
In order to have the advertisement display properly in WebView, you need to change App Transport Security settings.

Since some ads delivered are not compatible with HTTPS communication, all HTTP communication is permitted.
Please add the following description in Info.plist of the application.

```
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

## Description in the sample

* ViewController.m
    * Class that displays WebView.
    * This sample reads the local test.html.
* AppData.m
    * IDFA, LAT, bundle ID, carrier acquisition.
* test.html
    * This is the page to display in WebView.

## Editing the page displayed on WebView

We will place an ad tag in the page to display in WebView.
Then, before setting up the ad tag, set various information of the application on the JavaScript to the global variable.

In test.html of [Sample](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/UIWebViewSample/UIWebViewSample/test.html), we first create an iFrame, call native processing, and get application information.
In addition, the processing makes it possible to call JavaScript and deliver application information.


```
<script>
     // Global variables used in ad tags
     var geparams = window.geparams || {};

     // Function to set IDFA etc in the global variable geparams. It is called from native.
     function gnjs_setParameters(lat, idfa, bundle, carrier) {
         geparams.lat = lat;
         geparams.idfa = idfa;
         geparams.bundle = bundle;
         if (carrier) { geparams.carrier = carrier; }
     }

      // Call the native processing with the following processing.
      // process flow
      // 1. Create iframe
      // 2. Set the URL of the native implementation to invoke in the iframe
      // 3. Get various data of the application with native implementation
      // 4. setParameters is called from the native implementation.
     (function() {
         var iframe = document.createElement("iframe");
         iframe.src = "gnjsscheme:call_native"; // Create URL to call native
         iframe.setAttribute("style", "display:none; width:0; height:0;");
         var cs = document.currentScript;
         cs.parentNode.insertBefore(iframe, cs);
     }());
</script>
```

## Acquisition of application information

The items to be set for the parameter used in RTB are IDFA, LAT, bundle ID, carrier.

Please refer to the [sample](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/UIWebViewSample/UIWebViewSample/) AppData.h / AppData.m.
The need to import AdSupport to get IDFA and LAT and CoreTelephony to get a carrier.
And When using IDFA, it is necessary to declare the use of IDFA at the time of application review.

## Control of WebView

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