# UIWebViewでの実装

## 共通の設定

先に[[Ad-Settings-iOS|iOS 導入ガイド]]を参照してください。

## <a name="sample">サンプル

サンプルは[こちら](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Sample/SDKlessUIWebView.zip)からダウンロードできます。

## ソースの取り込み

[こちら](https://github.com/geniee-ssp/Geniee-Javascript-SDK/tree/master/files)で提供されている以下のファイルを対象プロジェクトに取り込みます。

 - gnjs.js

## HTMLファイルの編集

広告を表示するページのHTMLの`<head>`タグ内に以下を記載します。

```
<script type='text/javascript' src='gnjssdk.js'></script>
```

### Objective-Cコードの編集

#### アプリ情報の取得

[サンプル](#sample)のAppData.h/AppData.mファイルを参考に、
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

[サンプル](#sample)のViewController.mファイルを参考に、ViewController.mファイルに以下を追記する対応をしてください。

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