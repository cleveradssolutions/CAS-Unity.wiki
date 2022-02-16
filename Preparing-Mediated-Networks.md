> :zap: Before you start  
> Make sure you have correctly [Configuring Plugin](Configuring-SDK).

- [Audience Tagged](#audience-tagged)
- [Solutions](#solutions)
- [Google Families Ads Program](#google-families-ads-program)
  - [Advertising ID](#advertising-id)
- [Apple Kids Category](#apple-kids-category)
- [Advanced Integration](#advanced-integration)
- [Additional instructions](#additional-instructions)
  - [Meta Audience Network](#meta-audience-network)
  - [Vungle Android Issue](#vungle-android-issue) 
  - [Yandex Metrica](#yandex-metrica)
***
This page shows you how to integrate CAS mediation network adapters in your app.  

First step, open the settings window using the `Assets > CleverAdsSolutions > Settings` menu.  
CAS settings are different for Android and iOS, so they are not related.  

## Audience Tagged
Choose the audience your game is targeting.  
The changing audience will change the availability of the mediation network dependency.  
- Mixed - The app is intended for audiences of all ages and complying with COPPA.
- Children - Children restrictions and Google Families Ads Program participation apply to this app. Audience under 12 years old.
- NotChildren - Audience over 12 years old only. There are no restrictions on ad filling.  

Please follow the instructions provided in the settings window. 

> Read more about [COPPA and EEA compliance](Privacy-Laws#coppa-and-eea-compliance).

## Solutions
Clever Ads Solutions provide ready-made solutions for you to choose from.
- **An Optimal Ads Solutions** contains a number of stable partner networks that are recommended for use in most applications.  
⚠️ The Optimal ads solution includes Facebook Audience Network and you should to implement [Facebook Data Processing Options](#facebook-audience-network).
- **A Families Ads Solutions** designed for applications tagged at a children's audience.  
  - For Android (**A**), solution is fully compatible with apps in the [Google Families Ads Program](#google-families-ads-program), read more below.
  - For iOS (****), solution is not intended for apps in [Apple Kids Category](#apple-kids-category), read more below.
Below in the table you can see which partners are included in the solutions.

| Network | Banner | Interstitial | Rewarded | Optimal | Families  | Privacy Policy |
|:-------:|:------:|:------------:|:--------:|:-------:|:---------:|:--------------:|
| [CAS Base](https://cleveradssolutions.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://cleveradssolutions.com/privacy-policy) |
| [Google Ads](https://admob.google.com/home) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://policies.google.com/technologies/ads) |
| [Unity Ads](https://unity.com/solutions/unity-ads) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://unity3d.com/legal/privacy-policy) |
| [IronSource](https://www.ironsrc.com) | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) |
| [AdColony](https://www.adcolony.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.adcolony.com/privacy-policy/) |
| [Kidoz](https://kidoz.net) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :white_check_mark: | [Privacy Policy](https://kidoz.net/privacy-policy/) |
| [SuperAwesome](https://www.superawesome.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :white_check_mark: | [Privacy Policy](https://www.superawesome.com/privacy-hub/privacy-policy/) |
| [Vungle](https://vungle.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://vungle.com/privacy/) |
| [AppLovin](https://www.applovin.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.applovin.com/privacy/) |
| [InMobi](https://www.inmobi.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.inmobi.com/privacy-policy/) |
| [MyTarget](https://target.my.com/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | **A** :heavy_minus_sign: / **** :white_check_mark: | [Privacy Policy](https://legal.my.com/us/mytarget/privacy/) |
| [Mintegral](https://www.mintegral.com/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | **A** :heavy_minus_sign: / **** :white_check_mark: | [Privacy Policy](https://www.mintegral.com/en/privacy/) |
| [Pangle](https://www.pangleglobal.com/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | **A** :heavy_minus_sign: / **** :white_check_mark: | [Privacy Policy](https://www.pangleglobal.com/privacy/enduser-en) |
| [Tapjoy](https://www.tapjoy.com/) | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | **A** :heavy_minus_sign: / **** :white_check_mark: | [Privacy Policy](https://www.tapjoy.com/legal/players/privacy-policy/) |
| [Meta AN](https://www.facebook.com/business/marketing/audience-network) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [Privacy Policy](https://developers.facebook.com/docs/audience-network/policy/) |
| [Yandex Ads](https://yandex.com/dev/mobile-ads/) | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | [Privacy Policy](https://yandex.com/legal/mobileads_sdk_agreement/) |

⚠️ Changing dependencies will change the Android project setting. Please use Android Resolver after the change complete at bottom of the window.

## Google Families Ads Program
> 🌟 If your application does not participate in Families Ads program, then you can safely skip steps Advertising ID and App set ID.  

Google is focused on providing a great experience for families on Google Play and wants to help make sure that any ads served to children are appropriate and compliant with our policies. Review google ads and monetization policy in the [Developer Policy Center](https://play.google.com/about/families/ads-monetization/).  

If your app's target audience includes children and serves ads using an ad SDK, you must use one of the ad SDKs below. The following ad SDKs have self-certified that their compliance with Play’s хFamilies Ads Program](https://play.google.com/about/monetization-ads/families-ads-program/) requirements.

> Quote from the [Google Families Ads program page](https://support.google.com/googleplay/android-developer/answer/9283445?hl=en).

### Advertising ID
The [advertising ID](https://support.google.com/googleplay/android-developer/answer/6048248?hl=en) is a unique, user-resettable ID for advertising, provided by Google Play services.  

With Android 12 many mediation partners are starting to include the `com.google.android.gms.permission.AD_ID` permission in the SDK’s library manifest but Families Policy, require that apps not use the Ad ID.  
You must prevent the permission from getting merged into your app by including the following element in your manifest.  
To do this, just check `Remove permission to use Advertising ID` option in `Android Settings` window to remove the permission for all manifests.

## Apple Kids Category
[The Kids category](https://developer.apple.com/app-store/kids-apps/) on the App Store is a great way for people to easily find apps specifically designed for children ages 11 and under on iPhone, iPod touch, and iPad.  
But the limits for advertising are too critical and only specialized ad networks for children, such as Kidoz and SuperAwesome, are allowed.  

CAS do not support a ready solution for Kids Category, but feel free to add Kidoz and SuperAwesome networks if you wish in `Advanced Integration` section.

## Advanced Integration
Advanced integration makes it possible to choose any variations of mediation networks.
Feel free not to use ready-made solutions, and choose which mediated ad networks you want to integrate by checking the boxes in `Advanced Integration` section of settings window.

# Additional instructions
Some networks require additional steps to comply with policies or to correct known issues.

## Meta Audience Network
### Meta Data Processing Options for Users in California
For information about how to implement Meta Limited Data Use flag in California, visit [Meta developer documentation](https://developers.facebook.com/docs/marketing-apis/data-processing-options).  
CAS provide an alternative way of pass `FBAdSettings.setDataProcessingOptions` flags using `MediationExtras.facebookDataProcessing` with values:
- `""` to explicitly not enable Limited Data Use (LDU) mode
- `"LDU"` to enable LDU mode using geolocation
- `"LDU_1_1000"` to enable LDU for users and specify user geography  

Define LDU flag in CAS manager builder before initialization:
```cs
CAS.MobileAds.BuildManager()
    .WithMediationExtras(MediationExtras.facebookDataProcessing, LDU)
    ... //Other parameters
    .Initialize();
```
### iOS Advertising Tracking Enabled for Audience Network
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
> ⭐ This functionality is for iOS only and will not have any effect on Android.

### Facebook SDK Migration
If your project uses the [Facebook Unity SDK](https://developers.facebook.com/docs/unity/change-log), you must be on version 11.0 or later for the MAX Facebook Audience Network adapter to function. To migrate from an older version of Facebook Unity SDK, delete the `Assets/FacebookSDK` directory, then download and re-import the latest version [here](https://developers.facebook.com/docs/unity/downloads).

### Network security configuration
The Audience Network Android SDK use `127.0.0.1` (localhost) as a caching proxy to cache media files in the SDK. Since Android 9, cleartext traffic (unencrypted HTTP) will be blocked by default, which will affect the functionality of media caching of the SDK and could affect user experience and ads revenue.  
> Read more on [Meta developers documentation](https://developers.facebook.com/docs/audience-network/android-network-security-config/)  

1. Create `Plugins/Android/res/xml/network_security_config.xml` file, add `base-config` tag with sets `cleartextTrafficPermitted` attribute to `true`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">127.0.0.1</domain>
    </domain-config>
</network-security-config>
```
2. Add the `network_security_config.xml` file to your `Assets/Plugins/Android/AndroidManifest.xml`:
```xml
<manifest>
    <application 
		...
        android:networkSecurityConfig="@xml/network_security_config">
    </application>
</manifest>
```

## Vungle Android Issue
[WRITE_EXTERNAL_STORAGE permission issue](https://support.vungle.com/hc/en-us/articles/360031895992).  
"WRITE_EXTERNAL_STORAGE" is a permission we recommend to apply for, but it is not required.  
If there is any conflict with your application, you can choose to remove or modify in `Assets/Plugins/Android/Androidmanifest.xml`.  
Add line to remove permission:
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" tools:node="remove"/>
```
Add line to modify permission if you need:
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" tools:node="replace"/>
```
## Yandex Metrica
Yandex App Metrics will be added along with Yandex Ads SDK.  
See more about [High power consumption by App Metrica library](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-errors.html#android-errors__energy-consumption).

***
> **What’s Next?**  
> 
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - [Verify your integration](Verify-Integration)
> - Please see the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.
> - Initialize SDK via [Script](Initialize-SDK) or [Unity Editor](Manager-Ad-object).