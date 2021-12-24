### Dependencies
- [Android] Wraps [2.6.0 SDK](https://github.com/cleveradssolutions/CAS-Android/releases)
- [iOS] Wraps [2.6.0 SDK](https://github.com/cleveradssolutions/CAS-iOS/releases)
## Features
- Improved calculation of the `AdSize.AdaptiveBanner`.
- [Android] Improved Proguard compatibility. Reduced the SDK size.
- Added support for Android 12 devices for apps targeting API 31.
- Added `CAS.ATTrackingStatus.Request(callback)`, which provides a Tracking Authorization request and the Tracking Authorization status of the iOS application.

## Changes
- The CAS no longer affects to Facebook Audience network [Data processing options for Users in California](https://developers.facebook.com/docs/marketing-apis/data-processing-options/) and [iOS Advertising Tracking Enabled](https://developers.facebook.com/docs/audience-network/setting-up/platform-setup/ios/advertising-tracking-enabled)
⚠️ You will need to implement the flag irrespective of the use of mediation.  
```cs
CAS.MobileAds.BuildManager()
   .WithMediationExtras(MediationExtras.facebookDataProcessing, "LDU_1_1000")
   .WithMediationExtras(MediationExtras.facebookAdvertiserTracking, "0")
   .Initialize();
```
- [Android] Mediation partners includes the `com.google.android.gms.permission.AD_ID` permission in the SDK's manifest that is automatically merged into the app manifest by Android build tools. 
  > To learn more about the AD_ID permission declaration, including how to disable it, refer to this [Play Console Help article](https://support.google.com/googleplay/android-developer/answer/6048248).

## Banner Ads update
- We had to rethink the structure of banners and banner sizes to make their work clearer and more efficient.
- Each a `AdSize` has its own unique ad view. ~~Single `AdSize` instance for `IMediationManager`~~.
- Added a new `IAdView` interface to manage the single `AdSize` instance.
```cs
IMediationManager manager = MobileAds.BuildManager().Initialize();
IAdView adView = manager.GetAdView( AdSize.MediumRectangle );
```
- Separated the `AdSize.MediumRectangle` from `AdFlags.Banner` format to new `AdFlags.MediumRectangle` format to better configuration of the mediation manager.


## Update Cross promotion
- Improved stability and performance.
- [Android] Improved detection of installed applications that have cross-promo SDK version 2.6+ on Android 11+. 
- Added load error "Impression cap" when ad creative has reached its daily cap for user.
- Added option of creative to lock rotation of full-screen ads.
- Added option of creative to disable background for full-screen ads.
- Added option of creative to disable banner for full-screen ads.
## Mediation partners update
- The composition of the `Optimal` solution has been changed: + Pangle, + TapJoy, + MyTarget, ~~Kidoz~~, ~~FairBid~~
- [iOS] Create new a Families solution designed for applications aimed at a children's audience.
- Removed support for the following networks: FairBid, Start.IO, Smaato, MoPub 