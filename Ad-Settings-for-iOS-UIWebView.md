# UIWebViewでの実装

## 共通の設定

先に[[導入ガイド|JavaScript-Ad-SDK-for-WebView-in-App]]を参照してください。

## <a name="sample">サンプル

サンプルは[こちら](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/SDKlessUIWebView)からダウンロードできます。

## HTMLファイルの編集

広告を表示するページのHTMLの`<head>`タグ内に以下を記載します。[サンプル](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/SDKlessUIWebView/SDKlessUIWebView)のtest.htmlを参照してください。

```
<script>
     // 広告タグで利用するグローバル変数
     var geparams = window.geparams || {};

     // グローバル変数geparamsにIDFA等をセットする関数。ネイティブから呼び出されます。
     function gnjs_setParameters(lat, idfa, bundle) {
         geparams.lat = lat;
         geparams.idfa = idfa;
         geparams.bundle = bundle;
     }

     // ネイティブを呼び出すようのURLを作成。外部ブラウザ起動用キーワードが設定されていればそれも渡す。
     var url ="gnjsscheme:call_native";
     if (typeof clickkeywords !== 'undefined') {
         url += "?" + clickkeywords;
     }

     // 以下の処理でネイティブの処理を呼び出します。
     //　処理の流れ
     //  1. iframeを作成
     //  2. iframeのに呼び出すネイティブ実装のURLを設定
     //  3. ネイティブ実装でアプリの各種データを取得
     //  4. setParametersがネイティブ実装から呼び出される。
     (function() {
         var iframe = document.createElement("iframe");
         iframe.src = url; //呼び出すネイティブ処理のurl
         iframe.setAttribute("style", "display:none; width:0; height:0;");
         var cs = document.currentScript;
         cs.parentNode.insertBefore(iframe, cs);
     }());
</script>
```

### Objective-Cコードの編集

#### アプリ情報の取得

[サンプル](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/SDKlessUIWebView/SDKlessUIWebView)のAppData.h/AppData.mファイルを参考に、
下記のようにRTBに使用するパラメータを取得する実装を用意します。

```
@import AdSupport;

// アプリの各種データを取得するクラスです。
@implementation AppData

// バンドルIDを取得
+ (NSString *)bundleId {
    return [[[NSBundle mainBundle] infoDictionary] objectForKey:@"CFBundleIdentifier"];
}

// LAT (Limit Ad Tracking)広告追跡可否 を取得
+ (BOOL)canTracking {
    if (NSClassFromString(@"ASIdentifierManager")) {
        return [[ASIdentifierManager sharedManager] isAdvertisingTrackingEnabled];
    }
    return NO;
}

// IDFAを取得
+ (NSString *)idfa {
    if (NSClassFromString(@"ASIdentifierManager")) {
        return [[[ASIdentifierManager sharedManager] advertisingIdentifier] UUIDString];
    }
    return @"";
}
```

#### ViewControllerの編集

[サンプル](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/SDKlessUIWebView/SDKlessUIWebView)のViewController.mファイルを参考に、ViewController.mファイルに以下を追記する対応をしてください。

```
// 例
@implementation ViewController {
    NSArray *_keywords; // 外部ブラウザ起動用キーワードを保持する
}

// 略

- (BOOL)webView:(UIWebView *)_webView
    shouldStartLoadWithRequest:(NSURLRequest *)request
                navigationType:(UIWebViewNavigationType)navigationType {

    NSURL *url = [request URL];
    NSString *urlString = [[request URL] absoluteString];
    
    // HTML側から呼ばれるネイティブ処理。ネイティブ側でIDFA、LAT、バンドルIDを取得し、HTML側に戻す。
    // また、HTML側で設定してある外部ブラウザ起動用キーワードもここで受け取っている。
    if ([[url scheme] isEqualToString:@"gnjsscheme"]) {
        if ([[url resourceSpecifier] hasPrefix:@"call_native"]) {
            _keywords = @[];
            NSArray *tmp = [[url resourceSpecifier] componentsSeparatedByString:@"?"];
            if ([tmp count] > 1) {
                _keywords = [NSArray arrayWithArray:[tmp[1] componentsSeparatedByString:@","]];
            }
            NSString *js = [NSString stringWithFormat:@"gnjs_setParameters(%@, '%@', '%@');", ![AppData canTracking] ? @(true) : @(false), [AppData idfa], [AppData bundleId]];
            [webView stringByEvaluatingJavaScriptFromString:js];
        }
        return NO;
    }

    // 広告がタップされた際の処理
    // HTML側で指定した外部キーワードが含まれていたら外部ブラウザで開くよう処理
    for (NSString *keyword in _keywords) {
        if ([urlString rangeOfString:keyword].location != NSNotFound) {
            [[UIApplication sharedApplication] openURL:url];
            return NO;
        }
    }

    return YES;
}
```

### ログ出力

[ログ出力](Ad-Settings-iOS#logging)を参考に正しくIDFAなどが設定されているかどうかを確認してください。

# アプリの申請

申請時のIDFA利用に関する項目の選択は、[[こちらのページ|iOS App Submission]]を参考にしてください。