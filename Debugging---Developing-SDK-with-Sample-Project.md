Testing AdnuntiusSDK within a test application would be a pain if you kept on having to make changes to the AdnuntiusSDK, rerun Carthage update in the test app and go from there.  For one thing it would be very difficult to debug.

Based on information from:
https://www.raywenderlich.com/5109-creating-a-framework-for-ios

1. Make sure to remove any reference to the AdnuntiusSDK.framework which is referenced from Carthage.
2. Right click on Project, choose Add Files to "My Project" (whatever its called)
3. Navigate the the ios_sdk directory and choose the AdnuntiusSDK.xcodeproj
4. Expand the AdnuntiusSDK.xcodeproj and find the Products folder
5. Drag and drop the AdnuntiusSDK.framework file to the General tab (Frameworks, Libraries, and Embedded Content section) of the sample project Target(s) you want to
be able to test.

These changes will make changes to your sample project but not the the AdnuntiusSDK, however if you change AdnuntiusSDK files those changes will affect the source on disk.

To restore, remove the AdnuniusSDK.xcodeproj reference and drag the Carthage framework back
