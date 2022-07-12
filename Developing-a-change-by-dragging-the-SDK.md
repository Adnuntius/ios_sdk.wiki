# Swift 

For Swift, just add a local swift package dependency to the ios_sdk you have checked out locally.

# Carthage Only

Rather than this workflow:

1. Change in isolation
2. Push a change to github
3. Change the cart file
4. run `carthage update --use-xcframeworks`

Its just easier to drag the SDK project into your project (for example an example project from ios_sdk_examples) and then you can develop and test / debug the SDK from that project.

Its vitally important that the SDK is not also open in another window of Xcode!!!  Weird stuff will happen and Xcode won't necessarily tell you what's wrong, other than some random and useless error message when build fails.

Use the finder to select the AdnuntiusSDK.xcodeproj, and drag it onto the Frameworks section of the project. Delete the existing AdnuntiusSDK.framework file.

Click on the root project name (for example SwiftExample)

![Screen_Shot_2021-05-25_at_11.30.37_am](images/Screen_Shot_2021-05-25_at_11.30.37_am.png)

Then select the target in the right screen

![Screen_Shot_2021-05-25_at_11.31.08_am](images/Screen_Shot_2021-05-25_at_11.31.08_am.png)

Click the + button in the Frameworks, Libraries, and Embedded Content section, and choose the AdnuntiusSDK -> AdnuntiusSDK.framework.

![Screen_Shot_2021-05-25_at_11.31.27_am](images/Screen_Shot_2021-05-25_at_11.31.27_am.png)

Change to Embed setting to Do Not Embed

![Frameworks Libraries_Embedded Content](images/Frameworks_Libraries_Embedded_Content.png)

Now goto to the Project menu, and click Clean Build Folder, and then Build, and if all goes well you will have a clean build, and be running the latest SDK source in your project.

If it fails, the first time, try crossing your fingers, closing one eye and try again.  If that fails, try restarting your computer!  Honestly, I've no clue why it sometimes does not work.  That's XCode for you, the worst IDE I've ever encountered!

Good luck!
