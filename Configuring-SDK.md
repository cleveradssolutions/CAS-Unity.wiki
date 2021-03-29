> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).  

[Settings to initialize mediation managers](#settings-to-initialize-mediation-managers)
- [Test Ad Mode](#test-ad-mode)
- [Manager Ids](#manager-ids)
- [Allowed ads types in app](#allowed-ads-types-in-app)
- [Audience Tagged](#audience-tagged)

[General Ads settings](#general-ads-settings)
- [Banner Size](#banner-size)
- [Banner Refresh rate](#banner-refresh-rate)
- [Interstitial impression interval](#interstitial-impression-interval)
- [Allow Interstitial Ad when the cost of the Rewarded Ad is lower](#allow-interstitial-ad-when-the-cost-of-the-rewarded-ad-is-lower)
- [Loading mode](#loading-mode)
- [Debug log mode](#debug-log-mode)
- [Analytics collection](#analytics-collection)

[Runtime Ads settings](#runtime-ads-settings)
- [Targeting Options](#targeting-options)
- [Test Device IDs](#test-device-ids)
- [Execute events on Unity Thread](#execute-events-on-unity-thread)
- [Muted Ad sounds](#muted-ads-sounds)
***

In your Unity project, navigate to `Assets > CleverAdsSolutions > Settings` to create and modify default settings for each native platform.  
Also you can change some settings at runtime using `CAS.MobileAds.settings` singleton.

# Settings to initialize mediation managers
## Test Ad Mode
The quickest way to testing is to enable Test Ad Mode. These ad are not associated with your account, so there's no risk of your account generating invalid traffic when using these ad units.

## Manager Ids
A `manager ID` is a unique ID number assigned to each of your ad placements when they're created in CAS.  
The manager ID is added to your app's code and used to identify ad requests.  
If you haven't created an CAS account and registered an app yet, now's a great time to do so at [cleveradssolutions.com](https://cleveradssolutions.com).  
In a real app, it is important that you use your actual CAS manager ID.  

⭐ To work properly, you must define all identifiers that will be used in the application for a specific platform.

> If you're just looking to experiment with the SDK, though, you can use the **Test Ad Mode** above with any manager ID.  

## Allowed ads types in app
To improve the performance of your application, we recommend that you only allow ad types that will actually be used in the application.  
For example: `AdFlags.Banner | AdFlags.Interstitial` ad.  

The processes of ad types can be disabled/enabled at any time using following method:
```c#
CAS.MobileAds.manager.SetEnableAd(adType, enabled);
```

## Audience Tagged
Choose the audience your game is targeting.  
The changing audience will change the availability of the mediation network dependency. Please follow the instructions provided in the settings window.  

# General Ads settings
## Banner Size
Select the [Banner Ad size](Banner-Ads#ad-size) to initialize.  

## Banner Refresh rate
An ad unit’s [automatic refresh rate](Banner-Ads##ad-refresh-rate) (in seconds) determines how often a new ad request is generated for that ad unit.  
We recomended using refresh rate 30 seconds. However, you can choose any value you want longer than 10 seconds.  

## Interstitial impression interval
You can limit the posting of an interstitial ad to a period of time in seconds after the ad is closed, during which display attempts will fail. More about [Interstitial impression interval](Interstitial-Ads#interstitial-impression-interval).

## Allow Interstitial Ad when the cost of the Rewarded Ad is lower
The option will compare ad cost and serve regular interstitial ads when rewarded video ads are expected to generate less revenue or not ready. More about [Redirect to Interstitial Ad](Rewarded-Ads#allow-interstitial-ads).

## Loading mode
Managing ad availability is not easy. Keeping a balance between maximum ad availability while minimizing waste (network calls - which may affect user experience and data usage - and calls to mediated networks APIs - which may negatively impact eCPM if their inventory never gets to be shown to a user) can turn out to be harder than expected. In fact, often, it is simply guess work as you cannot predict ahead of time when a user will reach a moment in your application or game where it makes sense to show an Interstitial or offer the possibility to watch a Rewarded ad.

When you try to time your ad requests, this often results in not having a fill when you need it or having wasted fills that are never shown.  
The CAS SDK provides an “auto-request” feature to address this problem.  
By default, CAS SDK starts with auto-request enabled for all managers.  

This means two things:
- When a user finishes watching an ad, CAS immediately tries to replace that ad.
- When a certain placement has trouble obtaining a fill (no traditional mediated network has available inventory and no programmatic demand is bidding within a predetermined amount of time), CAS continues trying to ensure that placement gets a fill by restarting the entire ad request process. This is performed in exponentially increasing time intervals to optimize the chances of getting a fill while minimizing usage of device resources.  

However, you can choose to disable auto-request when you set `Manual` loading mode.

|        Mode        |  Load<sup>[*1](#load-f-1)</sup>  | Impact on App performance | Memory usage |        Actual ads<sup>[*2](#actual-f-2)</sup>       |
|:------------------:|:------:|:-------------------------:|:------------:|:------------------------:|
|   FastestRequests  |  Auto  |         Very high         |     High     |       Most relevant      |
|    FastRequests    |  Auto  |            High           |    Balance   |      High relevance      |
|  Optimal *(Default)*  |  Auto  |          Balance          |    Balance   |          Balance         |
|   HighPerformance  |  Auto  |            Low            |      Low     |       Possible loss      |
| HighestPerformance |  Auto  |          Very low         |      Low     |       Possible loss      |
|       Manual      | Manual<sup>[*3](#manual-f-3)</sup> |          Very low         |      Low     | Depends on the frequency |

<b id="load-f-1">^1</b>: Auto control load mediation ads starts immediately after initialization and will prepare displays automatically.  

<b id="actual-f-2">^2</b>: Potential increase in revenue by increasing the frequency of ad requests. At the same time, it greatly affects the performance of the application.  

<b id="manual-f-3">^3</b>: Manual control loading mediation ads requires manual preparation of advertising content for display. Use ad loading methods before trying to show: `CAS.MobileAds.manager.LoadAd()`. 

Change the Waterfall loading mode using the following method:
```c#
CAS.MobileAds.settings.loadingMode = mode;
```

## Debug log mode
The enabled Debug Mode will display a lot of useful information for debugging about the states of the sdk with tag `CAS`.   
Disabling the Debug Mode may improve application performance.  
Change the Debug Mode flag at any time using the following method:
```c#
CAS.MobileAds.settings.isDebugMode = enabled;
```

## Analytics collection
If your application uses [Google Analytics (Firebase)](https://firebase.google.com/docs/analytics) then Clever Ads Solutions collects ad impressions and states to analytic.  
Disabling analytics collection may save internet traffic and improve application performance.   
> The Analytics collection has no effect on ad revenue.  

Change the analytics collection flag at any time using the following method:
```c#
CAS.MobileAds.settings.analyticsCollectionEnabled = enabled;
```

# Runtime Ads settings
## Targeting Options
You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according to the segment the user belongs to.

Set user gender using the following method:
```c#
CAS.MobileAds.targetingOptions.gender = CAS.Gender.Male;
```
Set user age with limitation 1-99 and 0 is 'unknown' using the following method:
```c#
CAS.MobileAds.targetingOptions.age = 12;
```

## Test Device Ids
Identifiers corresponding to test devices which will always request test ads.
The test device identifier for the current device is logged to the console when the first ad request is made.
```c#
CAS.MobileAds.settings.SetTestDeviceIds(testDeviceIds);
```

## Execute events on Unity Thread
Callbacks from CleverAdsSolutions are not guaranteed to be called on Unity thread.
You can use EventExecutor to schedule each calls on the next `Update()` loop:
```c#
CAS.EventExecutor.Initialize();
CAS.EventExecutor.Add(callback);
```
OR enable `isExecuteEventsOnUnityThread` property to automatically schedule all calls on the next `Update()` loop.
```c#
CAS.MobileAds.settings.isExecuteEventsOnUnityThread = enable;
```
Disabled by default.  

## Muted Ads Sounds
Sounds in ads mute state.  
Disabled by default.  
```c#
CAS.MobileAds.settings.isMutedAdSounds = mute;
```

***
> **What’s Next?**  
>
> - Please see the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.
> - Initialize SDK via [Script](Initialize-SDK) or [Unity Editor](Manager-Ad-object).
> - Follow our integration guides and implement our Ad Units:
>   - Banner Ads via [Script](Banner-Ads) or [Unity Editor](Banner-Ad-object).
>   - Interstitial Ads via [Script](Interstitial-Ads) or [Unity Editor](Interstitial-Ad-object).
>   - Rewarded Ads via [Script](Rwarded-Ads) or [Unity Editor](Rewarded-Ad-object).