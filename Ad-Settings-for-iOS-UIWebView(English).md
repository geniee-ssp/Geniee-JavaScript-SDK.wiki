# Implementation when displaying advertisements with iOS UIWebView

it will introduce the detailed implementation of [[Introduction of ad tag in WebView|JavaScript Ad SDK for WebView in App(English)]].

sample is a [here](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/UIWebViewSample).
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

For the following processing of WebView, refer to the ViewController.h / ViewController.m file of [Sample](https://github.com/geniee-ssp/Geniee-JavaScript-SDK/tree/master/iOS-Samples/UIWebViewSample/UIWebViewSample/) .
* Cooperation with JavaScript
* Control what happens when an ad is tapped.

### Cooperation with JavaScript

The UIWebView shouldStartLoadWithRequest is called each time an HTTP request occurs.
This function is used to pass values between JavaScript and native processing.

1. Create an iframe with an arbitrary URL in JavaScript
2. Capture that URL with shouldStartLoadWithRequest and perform native processing
3. Call a function defined on JavaScript with WebView's stringByEvaluatingJavaScriptFromString
```
// ,,,

- (BOOL)webView:(UIWebView *)_webView
    shouldStartLoadWithRequest:(NSURLRequest *)request
                navigationType:(UIWebViewNavigationType)navigationType {

    NSURL *url = [request URL];
    NSString *urlString = [[request URL] absoluteString];

    // Native processing called from HTML side. Acquire IDFA, LAT, bundle ID, carrier on the native side, and return to the HTML side.
    if ([[url scheme] isEqualToString:@"gnjsscheme"]) {
        if ([[url resourceSpecifier] hasPrefix:@"call_native"]) {
            NSString *js = [NSString stringWithFormat:@"gnjs_setParameters(%@, '%@', '%@', '%@');", ![AppData canTracking] ? @(true) : @(false), [AppData idfa], [AppData bundleId], [AppData carrierCode]];
            [webView stringByEvaluatingJavaScriptFromString:js];
        }
        return NO;
    }

    // ,,,

    return YES;
}
```

### Processing when advertisement is tapped

There are cases where iFarme is used for the advertisement to be delivered.
Tapping on these ads will cause the page to transition within the framework of the iframe where the ad is shown or will not behave as expected

When the ad is tapped it is reasonable to activate the browser application and display the transition destination page.
In order to realize such behavior, we do as follows.

1. Edit the zone settings on the management tool and register any keywords to include in the ad URL
2. If you capture the URL containing the registered keyword with shouldStartLoadWithRequest, it is judged that it is due to tap of advertisement
3. Open the URL in the browser application

```
// ,,,

- (BOOL)webView:(UIWebView *)_webView
    shouldStartLoadWithRequest:(NSURLRequest *)request
                navigationType:(UIWebViewNavigationType)navigationType {

    NSURL *url = [request URL];
    NSString *urlString = [[request URL] absoluteString];

    // ,,,

    // Processing to open in external browser if URL contains keyword for starting with external browser
    // (Keywords set on the advertisement screen are set, and when you tap on the advertisement, processing to open in the external browser is realized)
    // Rewrite @ "external browser activation keyword" in the example below to registered one.
    if (navigationType == UIWebViewNavigationTypeLinkClicked) {
        if ([urlString rangeOfString:@"Keyword for starting external browser"].location != NSNotFound) {
            [[UIApplication sharedApplication] openURL:url];
            return NO;
        }
    }

    return YES;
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

· Log when the parameter setting has failed

```
idfa=undifined
lat=undifined
bundle=undifined
carrier=undefined
```

# Notes on applying for application review

I have a question about using advertisement ID (IDFA) at app review. Please respond appropriately to use for ad delivery.