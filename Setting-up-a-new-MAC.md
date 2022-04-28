# Setup on a new Mac

Install Xcode, and its possible when you try to Use Carthage you get this issue:

```
[pellcorp@macmini Example3 (master)]$ carthage update --use-xcframeworks
*** Fetching ios_sdk
*** Checking out ios_sdk at "1.5.1"
*** xcodebuild output can be found in /var/folders/w7/ryv3srcx5_b_b8g23q8zx76w0000gn/T/carthage-xcodebuild.MGoyKy.log
A shell task (/usr/bin/xcrun xcodebuild -project /Users/pellcorp/Development/ios_sdk_examples/Example3/Carthage/Checkouts/ios_sdk/AdnuntiusSDK.xcodeproj CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY= CARTHAGE=YES -list) failed with exit code 72:
xcrun: error: unable to find utility "xcodebuild", not a developer tool or in PATH
```

A solution is to switch to the Xcode app path like so:

xcode-select -s /Applications/Xcode.app/Contents/Developer
