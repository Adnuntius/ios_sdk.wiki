A known issue with the Adnuntius Android SDK, is if you call loadAd on an AdnuntiusWebView which is not currently visible in the viewport, the ad renders and will generate viewable and visible events.

Unfortunately this is a product of using the WkWebView android component and the IntersectionObserver registering the ad as being visible even though it is not.

We are considering ways we might make this better supported in the SDK itself, but at the moment this is something you will need to handle yourself.  

One option is implementing a TODO:

```
TODO
```

We welcome PR for the Android and iOS SDKs which might improve support for this, currently we have no solution.