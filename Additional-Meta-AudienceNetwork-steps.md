> :zap: Before you start  
> Make sure you have correctly [Configuring SDK](Configuring-SDK).
***

## Data Processing Options for US Users
Meta Audience Network Data Processing Options for US Users Limited Data Use is a data processing option that gives you more control over how your data is used in Meta’s systems and better supports your compliance efforts with various US state privacy regulations. To utilize this feature, you must proactively enable Limited Data Use.  
Visit [Meta’s developer documentation](https://developers.facebook.com/docs/marketing-apis/data-processing-options) for details.

CAS provide an alternative way of pass `FBAdSettings.setDataProcessingOptions` flags using `MediationExtras.facebookDataProcessing` with values:
- `""` to explicitly not enable Limited Data Use (LDU) mode
- `"LDU"` to enable LDU mode using geolocation
- `"LDU_1_1000"` to enable LDU for users and specify user geography  

Define LDU flag in CAS manager builder before initialization:
```cs
CAS.MobileAds.BuildManager()
    .WithMediationExtras(MediationExtras.facebookDataProcessing, "LDU")
    ... //Other parameters
    .Initialize();
```
## iOS Advertising Tracking Enabled for Audience Network
Implement the [setAdvertiserTrackingEnabled](https://developers.facebook.com/docs/audience-network/setting-up/platform-setup/ios/advertising-tracking-enabled) flag, irrespective of the use of mediation, to inform Meta whether to use the data to deliver personalized ads.  
CAS provide an alternative way of pass `FBAdSettings.setAdvertiserTrackingEnabled` flags using `MediationExtras.facebookAdvertiserTracking`.  
- Value `"1"` flag to inform Audience Network to use the data to deliver personalized ads in line with your own legal obligations, platform terms, and commitments you’ve made to your users.
- Value `"0"` flag to inform Audience Network to not be able to deliver personalized ads.
```cs
CAS.ATTrackingStatus.Request((status) => {
  CAS.MobileAds.BuildManager()
    .WithMediationExtras(MediationExtras.facebookAdvertiserTracking, isTrack ? "1" : "0")
    ... //Other parameters
    .Initialize();
});
```
> [!NOTE]  
> This functionality is for iOS only and will not have any effect on Android.


## Facebook SDK Migration
If your project uses the [Facebook Unity SDK](https://developers.facebook.com/docs/unity/change-log), you must be on version 11.0 or later for the MAX Facebook Audience Network adapter to function. To migrate from an older version of Facebook Unity SDK, delete the `Assets/FacebookSDK` directory, then download and re-import the latest version [here](https://developers.facebook.com/docs/unity/downloads).❕

## Network security configuration
The Audience Network Android SDK use `127.0.0.1` (localhost) as a caching proxy to cache media files in the SDK. Since Android 9, cleartext traffic (unencrypted HTTP) will be blocked by default, which will affect the functionality of media caching of the SDK and could affect user experience and ads revenue.  
> Read more on [Meta developers documentation](https://developers.facebook.com/docs/audience-network/android-network-security-config/)  

Starting from version 2.7.2 CAS plugin generate a `CASPlugin.androidlib/res/xml/meta_network_security_config.xml` file.  
You can use it or create your own config file.  
Add the `android:networkSecurityConfig` tag to your `Assets/Plugins/Android/AndroidManifest.xml`:
```xml
<manifest>
    <application 
		...
        android:networkSecurityConfig="@xml/meta_network_security_config">
    </application>
</manifest>
```

***
> 🔗 **Done! What’s Next?**  
> 
> - Include [Android](Include-Android) and [iOS](Include-iOS) platforms.