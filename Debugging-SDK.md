## loadAd returns false

The only reason that loadAd is going to return false is because the config parameter is not correctly structured.   If loadAd returns false, no ad requests will have been made.   Its expected this is a developer only issue, so there is no logging of this occurence once your app + ios sdk is deployed to the app store or preflight.

If loadAd returns false an error will be output to the debug console, so you need to make sure you have activated the debug console:

![Activate_Console.png](Activate_Console.png)

If you want to see debug logging while using the SDK and you can enable debug logging by using the enableDebug function:

```swift
adView.enableDebug(true)
```

Or Objectice C:

```
[self.adView enableDebug:YES];
```

Where `adView` is whatever you have called the object reference for the adnuntius web view.