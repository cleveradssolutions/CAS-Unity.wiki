> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-SDK).  

Implementation by [UnityEditor](Return-To-Play-Ad-Object) | **Script C#**
- [Enable the ad](#enable-the-ad)
- [Ad events](#ad-events)
- [Skip next return](#skip-next-return)
- [Disable the ad](#disable-the-ad)
***

The Return Ads which is displayed once the user returns to your application after a certain period of time.  
To minimize the intrusiveness, short time periods are ignored.  
Return ads are disabled by default.

### Enable the ad
If you want to enable the Return Ads, simply invoke the following method.
```c#
manager.SetAppReturnAdsEnabled(true);
```

### Ad events
To further customize the behavior of your ad, you can hook into a number of events in the ad's lifecycle: opening, closing, and so on. Listen for these events by registering a delegate for the appropriate event, as shown below.
```c#
void OnEnable () {
    ...
    // Executed when the ad is displayed.
    manager.OnAppReturnAdShown += () => Debug.Log("App return ad shown");
    // Executed when the ad is failed to display.
    manager.OnAppReturnAdFailedToShow += (error) => Debug.LogError(error);
    // Executed when the user clicks on an Ad.
    manager.OnAppReturnAdClicked += () => Debug.Log("App return ad clicked");
    // Executed when the ad is closed.
    manager.OnAppReturnAdClosed += () => Debug.Log("App return ad closed");
}
```
> ⚠️ Callbacks from CleverAdsSolutions are not guaranteed to be called on Unity thread. Read more about [Execute events on Unity Thread](Configuring-SDK#execute-events-on-unity-thread).

### Skip next return
You can call this method when you intentionally redirect the user to another application (for example Google Play) and do not want them to see ads when they return to your application.
```c#
manager.SkipNextAppReturnAds()
```

### Disable the ad
When you no longer want to show ads to users after they return to the app, invoke the following method.
```c#
manager.SetAppReturnAdsEnabled(false);
```

***
> **What’s Next?**  
> 
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
> - Please see the [Privacy page](Privacy-laws) to learn how to ensure that your application complies with privacy regulations.