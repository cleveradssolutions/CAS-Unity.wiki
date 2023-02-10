> :zap: Before you start  
> Make sure you have correctly [Configuring SDK](Configuring-SDK).

- [Install Cocoapods](#install-cocoapods)
- [Link frameworks statically](#link-frameworks-statically)
- [Track Location Enabled](#track-location-enabled)
- [Application pause on background](#application-pause-on-background)
- [SKAdNetwork](#skadnetwork)
- [iOS 15 Global SKAdNetwork Reporting](#ios-15-global-skadnetwork-reporting)
- [Mute Other Audio Sources](#mute-other-audio-sources)
***
The Clever Ads Solutions Unity plugin is distributed with the [EDM4U](https://github.com/googlesamples/unity-jar-resolver) library. This library is intended for use by any Unity plugin that requires access to iOS CocoaPods. It provides Unity plugins the ability to declare dependencies, which are then automatically resolved and copied into your Unity project.  

## Install Cocoapods
iOS dependencies are identified using  [Cocoapods](https://cocoapods.org). CocoaPods resolve is run as a post build process step.  
Make sure that Cocoapods is installed: 
In the Unity editor, select: `Assets > External Dependency Manager > iOS Resolver > Install Cocoapods`  

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> Use the generated `.xcworkspace` instead of the standard Xcode project. An xcworkspace is generated that includes the required dependency libraries. 

## Link frameworks statically
In the Unity editor, open `Assets > External Dependency Manager > iOS Resolver > Settings` menu. 
- [x] `Add use_frameworks!`
- [x] `Link frameworks statically`  

The Unity External Dependency Manager will add `use_frameworks! :linkage => :static` to your Podfile.  
Failing to do this step may result in undefined behavior of the plugin.

## Track Location Enabled
The SDK are not collects location data automatically if the user allowed the app to track the location.  
Check mark `Track Location Enabled` in `Assets > CleverAdsSolutions > iOS Settings` window to collects location data by default.  
Or change the flag at any time using the following method:
```c#
CAS.MobileAds.settings.trackLocationEnabled = true;
```

## Application pause on background
Indicates if the Unity app should be automatically paused when a full screen ad (Interstitial or Rewarded video ad) is displayed.  
Enabled by default.  
Change the flag at any time using the following method:
```c#
CAS.MobileAds.settings.iOSAppPauseOnBackground = false;
```

## SKAdNetwork
SKAdNetwork is a privacy safe method provided by Apple for ad networks to track installs. Up until iOS 14, most ad network campaign attribution has been based on a user's IDFA, but on iOS 14 and beyond, IDFAs will be less usable as a way to attribute which users have installed based on which ads they have interacted with.

The CAS Unity Plugin **automatically updates** your app’s `Info.plist` with network-specific identifiers.

## iOS 15 Global SKAdNetwork Reporting
Starting with iOS 15, Apple allows developers to send a copy of their SKAdNetwork install postbacks to an endpoint of their choice.  
This feature is available to you in the CAS Unity plugin, starting with version 2.6.0. If you would like to enable this feature, you can do so in the `Assets > CleverAdsSolution > iOS Settings` by following these instructions:
- [x] Set Attribution Report endpoint

> More about [Configuring an Advertised App](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_an_advertised_app)

## Mute Other Audio Sources
⚠️ Known issue when the **sounds is disabled in the application** after closing advertising with enabled "Mute Other Audio Sources" option. 
We will continue to look for ways to solve the conflict. 
Please turn off the option `Mute Other Audio Source` in `Edit > Project Settings > Player > iOS > Other Settings` menu.  
- [ ] Mute Other Audio Source  

***
> 🔗 **Done! What’s Next?**  
>
> - Implement [App Tracking Transparency](App-Tracking-Transparency) request.
> - Read about compliance with the [Apple Kids Category](https://github.com/cleveradssolutions/CAS-iOS/wiki/Apple-Kids-Category).
> - Make sure you are [Include Android](Include-Android) platform as well.