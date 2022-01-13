> :zap: Before you start  
> Make sure you have correctly [Include iOS](Include-iOS).

- [SKAdNetwork](#skadnetwork)
- [Request App Tracking Transparency authorization](#request-app-tracking-transparency-authorization)
- [Authorization Status](#authorization-status)
- [Avoid Apple rejecting your build](#avoid-apple-rejecting-your-build)
- [Optional permissions](#optional-permissions)
***

In iOS 14, Apple introduced global privacy changes that you need to comply with. This section explains how to comply with these changes and thereby avoid a material drop in revenue.

## SKAdNetwork
SKAdNetwork is a privacy safe method provided by Apple for ad networks to track installs. Up until iOS 14, most ad network campaign attribution has been based on a user's IDFA, but on iOS 14 and beyond, IDFAs will be less usable as a way to attribute which users have installed based on which ads they have interacted with.

The CAS Unity Plugin **automatically updates** your app’s `Info.plist` with network-specific identifiers.

## Request App Tracking Transparency authorization
With iOS 14.5 and later, you need to receive the user’s permission through the [AppTrackingTransparency framework](https://developer.apple.com/documentation/apptrackingtransparency) in order to track them or access their device’s advertising identifier. Tracking refers to the act of linking user or device data collected from your app with user or device data collected from other companies’ apps, websites, or offline properties for targeted advertising or advertising measurement purposes. Tracking also refers to sharing user or device data with data brokers.  

To request permission to track the user and access the device’s advertising identifier, use the AppTrackingTransparency framework. You must also include a purpose string in the system prompt that explains why you’d like to track the user. Unless you receive permission from the user to enable tracking, the device’s advertising identifier value will be all zeros and you may not track them as described above.

> For more information, see: [Apple User Privacy and Data Use](https://developer.apple.com/app-store/user-privacy-and-data-use/).  

Starting with CAS Unity plugin version 2.6.0 is available feature to call AppTrackingTransparency framework by `CAS.ATTrackingStatus` class.
To use the AppTrackingTransparency framework:
1. Set up a `NSUserTrackingUsageDescription` to display a system-permission alert request for your app installed on end-user devices.  
   In Unity, use `Assets > Clever Ads Solutions > iOS Settings` menu to check:  
   - [x] Set user tracking usage description  

   And fill table for every language yon want with the [ISO-639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) in the first column and localized description in second column.
   > If you want to use the description in English only, remove the rest of the languages.  

2. Call `CAS.ATTrackingStatus.Request()` to present the app-tracking authorization request to the end user.  
We recommend waiting for the completion callback prior to initialize CAS SDK so that if the user grants the App Tracking Transparency permission, the CAS mediation can use the IDFA in ad requests.
```cs
CAS.ATTrackingStatus.Request( ( status ) =>
{
    // Tracking authorization completed. Start initialize here.
    CAS.MobileAds.BuildManager().Initialize();
    // Initialize other third-party SDKs such as MMPs or analytic
    // Do not initialize mediated advertising SDKs (CAS does that for you).
} );
```
⭐ Key Point: For a better user experience, we recommend adding a **Pre permission pop-up** preceding the call to `ATTrackingStatus.Request()` to clarify the permission and data usage to users.  
The pre permission pop-up is used to improve the likelihood of receiving tracking authorization from your app users. It is designed to appear before your app calls Apple’s App Tracking Transparency (ATT) prompt, and provides a soft-launch to Apple’s ATT prompt to help you to optimize your users permissions opt-in.

3. Use `CAS.ATTrackingStatus.GetStatus()` to determine the app-tracking permission status. See `CAS.ATTrackingStatus.AuthorizationStatus` for status enums.

## Authorization Status
- NotDetermined - The value that returns when the app can’t determine the user’s authorization status for access to app-related data for tracking the user or the device.
- Restricted - The value that returns if authorization to access app-related data for tracking the user or the device has a restricted status.
- Denied - The value that returns if the user denies authorization to access app-related data for tracking the user or the device.
- Authorized - The value that returns if the user authorizes access to app-related data for tracking the user or the device.

## Avoid Apple rejecting your build
When submitting for review, please include one of the following information in the Review Notes section for each version of your app on App Store Connect.
- My app have enabled the AppTrackingTransparency framework permission request for iOS 14.5+ only. 
- My app does not include AppTrackingTransparency framework.

## Optional permissions
In order to unlock rich, immersive experiences in the SDK that take advantage of these services, please add the following entry to your apps plist:
```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>Some ad content may require access to the photo library.</string>
<key>NSCameraUsageDescription</key>
<string>Some ad content may access camera to take picture.</string>
<key>NSMotionUsageDescription</key>
<string>Some ad content may require access to accelerometer for interactive ad experience.</string>
```
You can also use the settings provided by the Unity `Player Settings > Other Settings > Usage Description`.  

***
> **What’s Next?**  
>
> - Add [iOS solutions](iOS-solutions) to project dependencies.
> - Make sure you are [Include Android](Include-Android) platform as well.