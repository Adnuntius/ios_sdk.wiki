Sometimes its hard to add new features without causing backwards compatibility issues, this is especially true for Objective-C.

# 1.8.0 Breaking Change

## Deprecated methods removed

- The `loadFromConfig(_ config: [String: Any], completionHandler: AdLoadCompletionHandler) -> Bool` method has been removed.
- The `loadFromApi(_ config: [String: Any], completionHandler: AdLoadCompletionHandler) -> Bool` method has been removed.

## Objective-C Only - Method renamed and deprecated

The `loadAd` method that accepts a [String: Any] dictionary has been renamed to `loadFromConfig`

The migration is very simple, from a line like this:

```
bool configResult = [self.adView loadAd:config completionHandler:self adnSdkHandler:nil];
```

To this:

```
bool configResult = [self.adView loadFromConfig:config completionHandler:self adnSdkHandler:nil];
```

## New AdRequest config Method

A new `loadAd` method that accepts a AdRequest method instead of a [String: Any] array.   
To migrate your code you need to migrate your [String: Any] dictionary to an instance of AdRequest object.  

See below for a sample migration for both Swift and Objective-C

### Swift

The deprecated dictionary format:

```
let config = [
            "userId": globalUserId,
            "sessionId": sessionId,
            "adUnits": [
                   [
                    "auId": "000000000006f450"  , "kv": ["version": ["6s", "X"]]
                   ]
            ],
            "useCookies": false
        ] as [String : Any]
```

Gets converted to AdRequest:

```
let adRequest = AdRequest("000000000006f450")
adRequest.sessionId(sessionId)
adRequest.userId(globalUserId)
adRequest.keyValue("version", "6s")
adRequest.keyValue("version", "X")
adRequest.useCookies(false)
```

### Objective-C

The deprecated dictionary format:

```
NSDictionary* config = @{
        @"adUnits" : @[
                @{
                    @"auId":adId, @"auH":@200, @"kv": @{@"version" : @[@"6s", @"X"]}
                }
        ],
        @"useCookies": @false,
        @"userId": globalUserId,
        @"sessionId": sessionId,
        @"consentString": @"some consent string"
    };
```

Gets converted to AdRequest:

```
AdRequest *adRequest = [[AdRequest alloc] init:@"000000000006f450"];
[adRequest height:@"480"];
[adRequest useCookies:true];
[adRequest userId:globalUserId];
[adRequest sessionId:sessionId];
[adRequest consentString:@"some consent string"];
[adRequest keyValue:@"version" :@"6s"];
[adRequest keyValue:@"version" :@"X"];
```

# 1.5.6 Breaking Change

Inadvertently a change was made to the loadAd interface which breaks Objective-C client code only.   

For XCode the default adnSdkHandler:nil is applied automatically, but unfortunately for Objective-C this did not work.  So you will need to change any calls to loadAd to add ` adnSdkHandler:nil`  

For those still using the old deprecated `loadFromConfig` and `loadFromApi` you don't actually need to change anything for your code to work against the new version of the SDK.

# Upgrading from 1.2.X to 1.4.X or 1.5.X

Between 1.2.X and 1.4.X we had to make some breaking api changes that were unavoidable in order to provide an improved experience and a more consistent use of the SDK

## Removed Api Calls

The loadFromScript and simplified loadFromConfig have been removed from the SDK.

The loadFromApi and loadFromConfig are deprecated in version 1.5.0 and will be removed in a future release.

## Updated Completion Handler

Between 1.3.0 and 1.4.X we made some changes to the completion handlers that are not backwards compatible.

The onFailure handler remains the same
The onComplete get replaces with two new functions:

- onNoAdResponse (which used to be onComplete with adCount == 0)
- onAdResponse

The reason for this, is we have added new arguments to the onAdResponse, including the calculated width and height that are used by the rendered div, so you can use that to
control any resizing of your views.

## Updating from UIWebView to WKWebView

Version 1.4.0 of the SDK is based on WkWebView instead of the deprecated UiWebView.    If you want to use the SDK with interface builder, your target iOS version must be 11, otherwise you will receive the
dreaded `WKWebView before iOS 11.0 (NSCoding support was broken in previous versions)` error message.   If you are constructing an instance of the AdnuntiusWebView programmatically this should not be an issue.

## Updating your storyboards.

If you have a fairly simple story board for your ad view, you can replace the `<webview>` with `<wkWebView>` and make sure to add a `<wkWebViewConfiguration>` section as a sub element, like so:

```xml
    <wkWebViewConfiguration key="configuration">
        <audiovisualMediaTypes key="mediaTypesRequiringUserActionForPlayback" none="YES"/>
        <wkPreferences key="preferences"/>
    </wkWebViewConfiguration>
```

# Upgrading from 1.1.4 and 1.1.5

Unfortunately 1.2.0 is not API compatible with 1.1.4 and 1.1.5.  Version 1.2.0 was released with fairly significant upgrades to allow it to work with Objective-C and to enable applications to configure more than one ad configuration in their application.  Before because the configuration was static this was pretty much impossible.

Unfortunately this does mean you will need to make changes to your app to use the new version.  Please refer to the Samples project to figure out what needs to be changed.

If you want to keep compiling your application with the earlier version of the SDK (1.1.4 or 1.1.5) you should adjust your cartfile as follows:

```
github "Adnuntius/ios_sdk" == 1.1.5
```
