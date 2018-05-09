# Implementation when displaying advertisements with iOS WKWebView

It will introduce the detailed implementation of [[Introduction of ad tag in WebView|JavaScript Ad SDK for WebView in App(English)]]

Sample is a [here](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/WKWebViewSample).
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

## Description of key files in sample implementation

* ViewController.m
    * Class that displays WebView.
    * This sample reads the local test.html.
* AppData.m
    * IDFA, LAT, bundle ID acquisition class.
* test.html
    * This is the page to display in WebView.

## Editing the page displayed on WebView

We will place an ad tag in the page to display in WebView.
Sample is in [here](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/WKWebViewSample/WKWebViewSample).


## Acquisition of application information

The items to be set for the parameter used in RTB are IDFA, LAT, bundle ID, carrier.

Please click [here](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/WKWebViewSample/WKWebViewSample) for AppData.h / AppData.m
To get IDFA and LAT, import AdSupport.
and need to import CoreTelephony to get a career.

When using IDFA, it is necessary to declare the use of IDFA at the time of application review.

## WebView control

Within WebView processing
* Cooperation with JavaScript
* Processing when advertisement is tapped

Please click [here](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/WKWebViewSample/WKWebViewSample) for ViewController.h/ViewController.m

### Cooperation with JavaScript

In WK Webbiew, JavaScript created on the native processing side can be executed in WebView.
This function is used to pass values between JavaScript and native processing.

1. Prepare a template of JavaScript to be executed in WebView within native processing
2. Acquire various parameters and embed them in JavaScript template
3. Register to insert this JavaScript when loading WebView page


```
- (WKWebViewConfiguration *)createConfiguration {

    // Process of acquiring IDFA, LAT, bundle ID, carrier carefully natively and passing it to the HTML side
    NSString *setParams =
        [NSString stringWithFormat:@"var geparams = window.geparams || {}; "
                                   @"geparams.lat = %@; geparams.idfa = '%@'; geparams.bundle = '%@';",
                                   ![AppData canTracking] ? @(true) : @(false), [AppData idfa], [AppData bundleId]];
    if ([AppData carrierCode].length) {
        setParams = [setParams stringByAppendingFormat:@"geparams.carrier = '%@';", [AppData carrierCode]];
    }
    
    WKUserScript *userScriptSetParams = [[WKUserScript alloc] initWithSource:setParams
                                                               injectionTime:WKUserScriptInjectionTimeAtDocumentStart
                                                            forMainFrameOnly:YES];

    WKUserContentController *userContentController = [[WKUserContentController alloc] init];
    [userContentController addUserScript:userScriptSetParams];

    WKWebViewConfiguration *configuration = [[WKWebViewConfiguration alloc] init];
    configuration.userContentController = userContentController;
    return configuration;
}
```

### Processing when an ad is tapped
There are cases where iFarme is used for the advertisement to be delivered.
Taping on these ads will cause the page to transition within the framework of the iframe where the ad is shown or will not behave as expected.

When the ad is tapped it is reasonable to activate the browser application and display the transition destination page.
In order to realize such behavior, we do as follows.

1. Edit the zone settings on the management tool and register any keywords to include in the ad URL
2. If you catch the URL containing the registered keyword with decidePolicyForNavigationAction, it is judged that it is due to tap of advertisement
3. Open the URL in the browser application


```
- (void)webView:(WKWebView *)webView
    decidePolicyForNavigationAction:(WKNavigationAction *)navigationAction
                    decisionHandler:
                        (void (^)(WKNavigationActionPolicy))decisionHandler {
    NSURL *url = navigationAction.request.URL;
    NSString *urlString = [url absoluteString];

     // Processing to open in external browser if URL contains keyword for starting with external browser
     // (Keywords set on the advertisement screen are set, and when you tap on the advertisement, processing to open in the external browser is realized)
     // Rewrite @ "external browser activation keyword" in the example below to registered one.
    if (navigationAction.navigationType == WKNavigationTypeLinkActivated) {
        if ([urlString rangeOfString:@"Keyword for starting external browser"].location != NSNotFound) {
            [[UIApplication sharedApplication] openURL:url];
            decisionHandler(WKNavigationActionPolicyCancel);
            return;
        }
    }
    decisionHandler(WKNavigationActionPolicyAllow);
}
```

## Confirmation method after implementation
Even if an ad tag is placed and an ad is displayed in WebView
RTB is not performed unless RTB parameters are set correctly.

There is a method to log output to confirm that the parameters are correct.
Please set the following tag after parameter setting processing.
Logs will be output to the console.
In iOS, you can check the console log in the Web Inspector.
```
<script type='text/javascript' src='http://js.gsspcln.jp/l/jssdk_debug.js'></script>
```


· Log when the parameter setting is successful
```
idfa=xxx　 (The value obtained from the application is displayed in xxx)
lat=xxx
bundle=xxx
carrier=xxx
```

・Log when the parameter setting has failed

```
idfa=undifined
lat=undifined
bundle=undifined
carrier=undefined
```


# Precautions when applying for application review

I have a question about using advertisement ID (IDFA) at app review. Please respond appropriately to use for ad delivery.