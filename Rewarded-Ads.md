> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-CAS). 

Implementation by [UnityEditor](Rewarded-Ad-object) | **Script C#**
- [Ad events](#ad-events)
- [Load an Ad](#load-an-ad)
- [Check the ad availability](#check-the-ad-availability)
- [Show the Ad](#display-the-ad)
- [Muted Ads Sounds](#muted-ads-sounds)
- [Allow Interstitial ads](#allow-interstitial-ads)
***

Rewarded ads are ads that users have the option of interacting with in exchange for in-app rewards. 

This guide shows you how to integrate rewarded ads into a Unity app.  

Enable Rewarded Ads for your game in `Assets > CleverAdsSolutions > Settings` menu:  
<img width="250" alt="image" src="https://github.com/cleveradssolutions/CAS-Unity/assets/22005013/86b89e4f-5fba-4335-a0e5-5eca18b2b6e5">

> ❕For easier ads integration using the Unity Editor, try the new [RewardedAdObject](Rewarded-Ad-object).

## Ad events
To further customize the behavior of your ad, you can hook into a number of events in the ad's lifecycle: loading, opening, closing, and so on. Listen for these events by registering a delegate for the appropriate event, as shown below.

```cs
// Called when ad ready to shown.
manager.OnRewardedAdLoaded += () => Debug.Log("Rewarded ad loaded");
// Called when ad failed to load with error.
manager.OnRewardedAdFailedToLoad += (error) => Debug.Log("Rewarded ad failed to load: " + error.GetMessage());
// Called when the ad is displayed with `AdMetaData` about the impression. 
manager.OnRewardedAdShown += () => Debug.Log("Rewarded ad shown");
// Called when the ad is failed to display.
manager.OnRewardedAdFailedToShow += (error) => Debug.LogError(error);
// Called when the user clicks on the Ad.
manager.OnRewardedAdClicked += () => Debug.Log("Rewarded ad clicked");
// Called when the ad is completed.
manager.OnRewardedAdCompleted += () => Debug.Log("The user earned the reward.");
// Called when the ad is closed.
manager.OnRewardedAdClosed += () => Debug.Log("Rewarded ad closed");
```

> [!NOTE]  
> - When an error occurs during ad impression, executed the `OnRewardedAdFailedToShow` only.  In this case the `OnRewardedAdClosed` will not be executed, since the impression is not considered successful.

Read more about event `OnRewardedAdImpression` with [Impression Level Data](Impression-Level-Data) and `AdMetaData`.  
## Load an Ad
By default, the **auto-load ads mode is used** and a load method does not need to be called.  
Call manual load ad before each show if you use `LoadingManagerMode.Manual` only.  

Use `AdType.Rewarded` parameter for load ad:
```csharp
manager.LoadAd(AdType.Rewarded);
```

## Check the ad availability
You can ask for the ad availability directly by calling the following function:
```cs
bool adLoaded = manager.IsReadyAd(AdType.Rewarded);
```

Avoid using `IsReadyAd` every frame in `Update` or `Coroutine`; instead, subscribe to the `OnRewardedAdLoaded` event. This method call the native SDK and can affect the performance of your game. 

You don't have to check `IsReadyAd` before showing an ad; instead, subscribe to the `OnRewardedAdFailedToShow` event, which will be triggered if the ad isn't ready to show.

## Show the Ad
Before displaying a rewarded ad to users, you must present the user with an explicit choice to view rewarded ad content in exchange for a reward. Rewarded ads must always be an opt-in experience.  

Subscribe to `OnRewardedAdCompleted` event to reward the user.

Use `AdType.Rewarded` parameter to show ad:
```cs
manager.ShowAd(AdType.Rewarded);
```

## Muted Ads Sounds
Sounds in Interstitial and Rewarded ads mute state. Disabled by default.  
```cs
CAS.MobileAds.settings.isMutedAdSounds = mute;
```

## Allow Interstitial ads
Sometimes a situation occurs when filling Rewarded ads is not enough, in this case, you can allow the display of Interstitial ads to receiving a reward in any case.  
This option will compare ad cost and serve regular interstitial ads when rewarded video ads are expected to generate less revenue.  
Interstitial Ads does not require to watch the video to the end, but the `OnRewardedAdCompleted` event will be invoked in any case.  
Enabled by default.

Change the flag at any time using the following method:
```c#
CAS.MobileAds.settings.allowInterstitialAdsWhenVideoCostAreLower = allow;
```

> <img alt="Example" src="https://github.com/cleveradssolutions/.github/blob/main/badge/example.svg"><br>
> - [HelloWorld example](https://github.com/cleveradssolutions/CAS-Unity-Sample/blob/master/Assets/SampleCSharp/CSharpSampleController.cs) — a minimal implementation of all ad formats 

***
>  🔗 **Done! What’s Next?**  
>
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
> - Read more about [Impression level data](Impression-Level-Data).