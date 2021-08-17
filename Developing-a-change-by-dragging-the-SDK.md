Rather than make the change in isolation, push a change to gitlab, then in the examples, change the cart file, run `carthage update --use-xcframeworks`, its easier to actually drag the SDK project into an example project and then you can develop and test / debug the SDK from that example project.

Its vitally important that the SDK is not loaded into Xcode, weird stuff will happen and Xcode won't necessarily tell you what's wrong, other than some random and useless error message when build fails.

Use the finder to select the AdnuntiusSDK.xcodeproj, and drag it onto the Frameworks section of the example project. Delete the existing AdnuntiusSDK.framework file.

Click on the root project name (for example SwiftExample)

![Screen_Shot_2021-05-25_at_11.30.37_am](Screen_Shot_2021-05-25_at_11.30.37_am.png)

Then select the target in the right screen

![Screen_Shot_2021-05-25_at_11.31.08_am](Screen_Shot_2021-05-25_at_11.31.08_am.png)

Click the + button in the Frameworks, Libraries, and Embedded Content section, and choose the AdnuntiusSDK -> AdnuntiusSDK.framework.

![Screen_Shot_2021-05-25_at_11.31.27_am](Screen_Shot_2021-05-25_at_11.31.27_am.png)

Leave the Embed & Sign as default (I think this is really important!)

Now goto to the Project menu, and click Clean Build Folder, and then Build, and if all goes well you will have a clean build, and be running the latest SDK source in the sample project.

If it fails, the first time, try crossing your fingers, closing one eye and try again. If that fails, try restarting the laptop, honestly, I've no clue why it sometimes does not work!!! That's Macs for you, the worst development platform I've ever encountered.
