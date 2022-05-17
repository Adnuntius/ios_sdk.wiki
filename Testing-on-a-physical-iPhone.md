Its important that XCode is updated to a version which supports the version of iOS you have running on your i device.

If you get the dreaded _Failed to prepare device for development_ its probable that your version of XCode is either too new (your i device has not been updated for a while), or XCode is out of date.

Before you can test your app on a physical device you will need to trust your app in the **Settings -> General -> VPN & Device Management -> DEVELOPER APP** section.

And if you want to debug your app using the web inspector there is more you need to do on your iPhone

Go to **Settings -> Safari -> Advanced -> Web Inspector** and enable it.

You should now be able to use the Develop menu on your MacOS machine to debug your app.


