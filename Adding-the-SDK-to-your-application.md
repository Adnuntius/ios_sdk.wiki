# Swift Packages

For swift projects add the AdnuntiusSDK as a Swift package:

![Swift Package](images/SwiftPackage.png)

# Carthage

For Objective-C and legacy reasons, you can use carthage.

Use Carthage cli to build the AdnuntiusSDK.framework and import into your project.   Create or modify your Cartfile to include:

```
github "Adnuntius/ios_sdk" == 1.10.1
```

Run `carthage update --use-xcframeworks`

## Migrating from Framework bundles

Carthage should be upgraded to at least version 0.38.  Its pretty easy and carthage has the instructions you need.    All the samples have been migrated to use XCFrameworks, which also allows us to get rid of the Xcode 12 workaround

https://github.com/Carthage/Carthage#building-platform-independent-xcframeworks-xcode-12-and-above

Its important to note that the Run Script build step is no longer required and should be deleted when migrating to using XCFrameworks.

## Add to your Project

After carthage update is completed, the AdnuntiusSDK.xcframework must be added to your project as a embedded and signed framework.  
Drag and drop the Carthage/Build/AdnuntiusSDK.xcframework onto your project.

![Linked Framework](images/linked-framework.png)

### Objective C Only

![Always Embed Swift Standard Libraries](images/swift-libraries.png)

Because the SDK is Swift based, if you are including it as a framework into your objective c application, the Swift libraries must also be included, they are not by default.
