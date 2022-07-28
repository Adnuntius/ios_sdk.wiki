## Visible and Viewable event changes in 1.10.0

The way the SDK generates visible and viewable events is changing starting with SDK version 1.10.0

https://github.com/Adnuntius/ios_sdk/wiki/Visible-and-Viewable-Event-Handling

## loadAd format

Starting with 1.8.0 of the SDK there is a new AdRequest object that needs to be passed  to the loadAd method.

The AdRequest object is constructed with the [auId](https://docs.adnuntius.com/adnuntius-advertising/requesting-ads/intro/adn-request#auid):

```
let adRequest = AdRequest("000000000006f450")
```

### Parameters

The following setter methods are available:

#### Width and Height

- `width(_ width: String)`
- `height(_ height: String)`

[Width and Height Docs](https://docs.adnuntius.com/adnuntius-advertising/requesting-ads/intro/adn-request#auw-and-auh)

#### Key Values

- `keyValue(_ key: String, _ value: String)`

To ad more than one value for a key, just call `keyValue` for each value with the same key.

[Key Value Docs](https://docs.adnuntius.com/adnuntius-advertising/requesting-ads/intro/adn-request#kv)

#### Categories

- `category(_ category: String)`

If you want to pass more than one category, just call the category method more than once.

[Categories Docs](https://docs.adnuntius.com/adnuntius-advertising/requesting-ads/intro/adn-request#c)

#### Use Cookies

- `useCookies(_ useCookies: Bool)`

[Use Cookies Docs](https://docs.adnuntius.com/adnuntius-advertising/requesting-ads/intro/adn-request#usecookies)

#### User ID

- `userId(_ userId: String)`

[UserId Docs](https://docs.adnuntius.com/adnuntius-advertising/requesting-ads/intro/adn-request#userid)

#### Session ID

- `sessionId(_ sessionId: String)`

[Session ID Docs](https://docs.adnuntius.com/adnuntius-advertising/requesting-ads/intro/adn-request#sessionid)

#### Consent String

- `consentString(_ constentString: String)`

[Consent String Docs](https://docs.adnuntius.com/adnuntius-advertising/requesting-ads/intro/adn-request#consentstring)

#### Other Global Parameters

You can also specify any other parent request parameters, such as gdpr

- `globalParameter(_ key: String, _ value: String)`

#### Live Preview

- livePreview(_ lineItemId: String, _ creativeId: String) 

## Close View from Layout

Its now possible to close a iOS web view from an adnuntius layout via javascript.

If you want to be able to close ad view from javascript, we have added a new javascript object and method you can call from javascript which provides this functionality:

```javascript
if (typeof parent.adnSdkHandler != "undefined") {
    parent.adnSdkHandler.closeView();
}
```

You need to implement the `LoadAdHandler` `onLayoutCloseView` function:

```swift
func onLayoutCloseView(_ view: AdnuntiusAdWebView) {
    Logger.debug("Here is close")
    // add code here to close the view
}
```

## No Cookies support

We support specifying noCookies: true or useCookies: false at the global level (not under the adUnits config)

```swift
let adRequest = AdRequest("000000000006f450")
adRequest.useCookies(false)
```

## Live Preview support

This is probably mostly useful for development, but if you want to force a line item / creative combo to appear in your web view, you can specify lpl and lpc parameters
at global level (not under the adUnits config).   

```swift
let adRequest = AdRequest("000000000006f450")
adRequest.livePreview("line item id", "creative id")
```

## Swift

- Add WkWebView to your storyboard and create outlet
- Configure each AdnuntiusAdWebView
- Load the ad into the view via loadAd
- Implement LoadAdHandler

In your `ViewController` file add header and implement the viewDidLoad method:

```swift
import AdnuntiusSDK
```

Reference the AdnuntiusAdWebView:

```swift
@IBOutlet weak var adView: AdnuntiusAdWebView!
```

And then load the ad of your choice using loadAd:

```swift
    override func viewDidLoad() {
        super.viewDidLoad() 
        adView.logger.debug = true
        let globalUserId = UserDefaults.standard.string(forKey: "globalUserId")!
        let sessionId = UUID().uuidString

        let adRequest = AdRequest("000000000006f450")
        adRequest.keyValue("version", "6s")
        adRequest.keyValue("other", "value")
        adRequest.keyValue("other", "value2")
        adRequest.useCookies(false)
        adRequest.sessionId(sessionId)
        adRequest.userId(globalUserId)
        adRequest.width("200")
        adView.loadAd(adRequest, self)
    }
    
    func onNoAdResponse(_ view: AdnuntiusAdWebView) {
        print("No Ad Found!")
        self.adView.isHidden = true
    }
    
    func onFailure(_ view: AdnuntiusAdWebView, _ message: String) {
	self.adView.isHidden = true
    }
    
    func onAdResponse(_ view: AdnuntiusAdWebView, _ response: AdResponseInfo) {
        print("onAdResponse: width: \(response.definedWidth), height: \(response.definedHeight)")
	var frame = view.frame
        if (response.definedHeight > 0) {
            frame.size.height = CGFloat(response.definedHeight)
        }
        view.frame = frame
    }
```

The onNoAdResponse, onFailure and onAdResponse LoadAdHandler functions are where you can add logic to react to various outcomes of loading an ad.  For instance if there are no matched ads, the onNoAdResponse will be called, and you could hide the ad view for instance.

## Objective C

- Add WkWebView to your storyboard and create outlet
- Declare a @property referencing the AdnuntiusAdWebView declared in the story board
- Load the ad into the view via the loadAd
- Implement the LoadAdHandler 

In the ViewController header file import the AdnuntiusSDK swift header:

```swift
    #import <AdnuntiusSDK/AdnuntiusSDK-Swift.h>

    @property (weak, nonatomic) IBOutlet AdnuntiusAdWebView *adView;
```

In the ViewController m file, implement the viewDidLoad method:

```swift
    [super viewDidLoad];

    NSString* globalUserId = [[NSUserDefaults standardUserDefaults] stringForKey:@"globalUserId"];
    NSLog(@"global user is %@", globalUserId);
    
    [self.adView enableDebug:YES];
    NSString *sessionId = [[NSUUID UUID] UUIDString];

    AdRequest *adRequest = [[AdRequest alloc] init:@"000000000006f450"];
    [adRequest height:@"200"];
    [adRequest useCookies:false];
    [adRequest userId:globalUserId];
    [adRequest sessionId:sessionId];
    [adRequest consentString:@"some consent string"];
    [adRequest keyValue:@"version" :@"X"];
    [self.adView loadAd:adRequest :self delayViewEvents:NO];

- (void)onNoAdResponse:(AdnuntiusAdWebView * _Nonnull)view {
    NSLog(@"No add found");
    self.adView.hidden = true;
}

- (void)onFailure:(AdnuntiusAdWebView * _Nonnull)view :(NSString * _Nonnull)message {
    NSLog(@"Failure: %@", message);
    self.adView.hidden = true;
}

- (void)onAdResponse:(AdnuntiusAdWebView * _Nonnull)view :(AdResponseInfo * _Nonnull)response {
    NSLog(@"ad found, height: %1ld, width: %1ld", response.definedHeight, response.definedWidth);
    
    if (response.definedHeight > 0) {
        CGRect frame = view.frame;
        frame.size.height = response.definedHeight;
        view.frame = frame;
    }
}
```

- Change Info.plist

```xml
    <key>NSAppTransportSecurity</key>
    <dict>
      <key>NSAllowsArbitraryLoads</key>
      <true/>
    </dict>
```

### Code Only (No Interface Builder!) consideration

If not using the interface builder its important to init the adnuntius web view before calling loadAd, something like the following is required:

```
self.adView=[[AdnuntiusAdWebView alloc] init];
```

## Examples

Refer to https://github.com/Adnuntius/ios_sdk_examples/blob/master/ObjectiveCExample/ObjectiveCExample/ViewController.m for an example of using the SDK without story boards for Objective-C.
