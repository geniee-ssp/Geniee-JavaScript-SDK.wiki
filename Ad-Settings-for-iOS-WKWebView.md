# WKWebViewでの実装

## 共通の設定

先に[[導入ガイド|JavaScript-Ad-SDK-for-WebView-in-App]]を参照してください。

## <a name="sample">サンプル

サンプルは[こちら](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/SDKlessWKWebView)からダウンロードできます。

### Objective-Cコードの編集

#### アプリ情報の取得

[サンプル](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/SDKlessWKWebView)のAppData.h/AppData.mファイルを参考に、下記のようにRTBに使用するパラメータを取得する実装を用意します。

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

[サンプル](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/SDKlessWKWebView)のViewController.mファイルを参考に、ViewController.mファイルに以下を追記する対応をしてください。

```
// 例
@implementation ViewController {
    NSArray *keywords; // 外部ブラウザ起動用キーワードを保持する
}

// 略

- (void)viewDidLoad {
    [super viewDidLoad];
// 略
  WKWebViewConfiguration *configuration = [self createConfiguration];
    webView = [[WKWebView alloc] initWithFrame:self.view.bounds
                                 configuration:configuration];
```

また、ViewController.mに、以下のメソッドの実装を追加してください。

```
- (WKWebViewConfiguration *)createConfiguration {

    // ネイティブでIDFAやLAT、バンドルIDを取得し、HTML側に渡す処理
    NSString *setParams =
        [NSString stringWithFormat:@"var geparams = window.geparams || {}; "
                                   @"geparams.lat = %@; geparams.idfa = '%@'; geparams.bundle = '%@';",
                                   ![AppData canTracking] ? @(true) : @(false), [AppData idfa], [AppData bundleId]];
    WKUserScript *userScriptSetParams = [[WKUserScript alloc]
          initWithSource:setParams
           injectionTime:WKUserScriptInjectionTimeAtDocumentStart
        forMainFrameOnly:YES];

    // HTML側で指定している外部ブラウザ起動用キーワード(clickkeywords)をネイティブ側から取得する処理
    NSString *getKeywords =
        [NSString stringWithFormat:@"window.webkit.messageHandlers.bridgeKeywords.postMessage(clickkeywords);"];
    WKUserScript *userScriptKeywords = [[WKUserScript alloc]
          initWithSource:getKeywords
           injectionTime:WKUserScriptInjectionTimeAtDocumentEnd
        forMainFrameOnly:YES];

    WKUserContentController *userContentController =
        [[WKUserContentController alloc] init];
    [userContentController addUserScript:userScriptSetParams];
    [userContentController addUserScript:userScriptKeywords];
    [userContentController addScriptMessageHandler:self name:@"bridgeKeywords"];

    WKWebViewConfiguration *configuration = [[WKWebViewConfiguration alloc] init];
    configuration.userContentController = userContentController;
    return configuration;
}

// HTML側で指定している外部ブラウザ起動用キーワード(clickkeywords)をネイティブ側で取得する処理
- (void)userContentController:(WKUserContentController *)userContentController
      didReceiveScriptMessage:(WKScriptMessage *)message {
    if ([message.name isEqualToString:@"bridgeKeywords"]) {
        if ([message.body isKindOfClass:[NSArray class]]) {
            keywords = [NSArray arrayWithArray:message.body];
        }
    }
}
```

WKWebView:decidePolicyForNavigationActionメソッドに、以下のように広告タップ時の処理を追記します。

```
- (void)webView:(WKWebView *)webView
    decidePolicyForNavigationAction:(WKNavigationAction *)navigationAction
                    decisionHandler:
                        (void (^)(WKNavigationActionPolicy))decisionHandler {
    NSURL *url = navigationAction.request.URL;
    NSString *urlString = [url absoluteString];

    // 広告がタップされた際の処理
    // HTML側で指定した外部キーワードが含まれていたら外部ブラウザで開くよう処理
    for (NSString *keyword in keywords) {
        if ([urlString rangeOfString:keyword].location != NSNotFound) {
            [[UIApplication sharedApplication] openURL:url];
            decisionHandler(WKNavigationActionPolicyCancel);
            return;
        }
    }
    decisionHandler(WKNavigationActionPolicyAllow);
}
```

### ログ出力

[ログ出力](Ad-Settings-iOS#logging)を参考に正しくIDFAなどが設定されているかどうかを確認してください。

# アプリの申請

申請時のIDFA利用に関する項目の選択は、[[こちらのページ|iOS App Submission]]を参考にしてください。