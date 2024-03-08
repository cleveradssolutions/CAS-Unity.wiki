- [Verbose Debug logging](#verbose-debug-logging)
- [Execute events on Unity Thread](#execute-events-on-unity-thread)
- [Loading mode](#loading-mode)
- [Impression Analytics collection](#impression-analytics-collection)
- [Delay measurement of the Google SDK initialization](#delay-measurement-of-the-google-sdk-initialization)
- [Auto check for CAS updates](#auto-check-for-cas-updates)
- [Most popular country of users](#most-popular-country-of-users)
***

## Verbose Debug logging
The enabled Debug Mode will display a lot of useful information for debugging about the states of the SDK with tag `CAS.AI`.  
Disabled by default. Disabling Debug Mode may improve application performance.  
You can enable logging in `Assets > CleverAdsSolutions > Settings` menu or change the flag at any time using the following method:
```cs
CAS.MobileAds.settings.isDebugMode = enabled;
```

> [!NOTE]  
> If you have discovered the problem in the work of the SDK, please provide us with a description of the problem along with the full log of your device.

## Trial ad-free interval

Set the time interval during which users can enjoy an ad-free experience while retaining access
to Rewarded Ads and App Open Ads formats. This interval is defined from the moment of the initial
app installation, in seconds. Within this interval, users enjoy privileged access to the
application's features without intrusive advertisements.

```csharp
int secondsIn7Days = 604800;
CAS.MobileAds.settings.trialAdFreeInterval = secondsIn7Days;
```

## Execute events on Unity Thread
Callbacks from CleverAdsSolutions are not guaranteed to be called on Unity thread. Enabled by default.  
You can use EventExecutor to schedule each calls on the next `Update()` loop:
```c#
CAS.EventExecutor.Initialize();
CAS.EventExecutor.Add(callback);
```
OR enable `isExecuteEventsOnUnityThread` property to automatically schedule all calls on the next `Update()` loop.
```c#
CAS.MobileAds.settings.isExecuteEventsOnUnityThread = enable;
```

## Loading mode
Managing ad availability is not easy. Keeping a balance between maximum ad availability while minimizing waste (network calls - which may affect user experience and data usage - and calls to mediated networks APIs - which may negatively impact eCPM if their inventory never gets to be shown to a user) can turn out to be harder than expected. In fact, often, it is simply guess work as you cannot predict ahead of time when a user will reach a moment in your application or game where it makes sense to show an Interstitial or offer the possibility to watch a Rewarded ad.

When you try to time your ad requests, this often results in not having a fill when you need it or having wasted fills that are never shown.  
> [!NOTE]  
> The CAS SDK provides an “auto-request” feature to address this problem.   
> By default, CAS SDK starts with auto-request enabled for all managers.  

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
> [!NOTE]  
> You can set this option using the `Assets > CleverAdsSolutions > Settings > Other Settings`  window.

## Delay measurement of the Google SDK initialization
By default, the Google Mobile Ads SDK initializes app measurement and begins sending user-level event data to Google immediately when the app starts. This initialization behavior ensures you can enable AdMob user metrics without making additional code changes.

However, if your app requires user consent before these events can be sent or you want increase start app performance, you can delay app measurement until CAS explicitly initialize the Mobile Ads SDK.

To delay app measurement, just check option in `Assets > CleverAdsSolutions > Settings > Other Settings` 
> [!NOTE]  
> CAS Unity plugin will add the `<meta-data>` tag with `com.google.android.gms.ads.DELAY_APP_MEASUREMENT_INIT` to `AndroidManifest.xml`.

## Auto check for CAS updates
CAS check for new versions of the unity plugin when opening the settings window. If a new version is found then you will be prompted to update the plugin.  
You can disable the auto check update and use the `Check for Updated` button at the top of the settings window.
> [!NOTE]  
> You can set this option using the `Assets > CleverAdsSolutions > Settings > Other Settings`  window.
