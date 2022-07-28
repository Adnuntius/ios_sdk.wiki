A known issue with the Adnuntius Android SDK is if you call loadAd on an AdnuntiusWebView which is not currently visible within the viewport, the ad will render and generate viewable and visible events.

This happens because the content within any WebView can only know if it is visible within the WebView, not whether the WebView itself is visible. So if the ad is visible within the WebView but the WebView is off-screen within the app, the ad registers a visible and/or viewable event.

We are considering ways we might make this better supported in the SDK itself, but at the moment this is something you will need to handle yourself. 

One option is implementing the UIScrollViewDelegate and assign it to the UIScrollView `delegate` field which has your AdnuntiusWebView(s) and not calling loadAd until the webview intersects with the visible scrollview.  You do this by implementing the UIScrollViewDelegate `func scrollViewDidScroll(_ scrollView: UIScrollView)`:

```
func scrollViewDidScroll(_ scrollView: UIScrollView) {
        let container = CGRect(origin: scrollView.contentOffset, size: scrollView.frame.size)
        if(adView.frame.intersects(container)) {
            let adRequest = AdRequest("000000000006f450")
            adRequest.keyValue("version", "X")
            adView.loadAd(adRequest2, completionHandler: self, adnSdkHandler: self)
        }
    }
```

We welcome PR for the Android and iOS SDKs which might improve support for this, currently we have no solution.