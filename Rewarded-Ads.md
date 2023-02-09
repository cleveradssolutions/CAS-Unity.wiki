> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-CAS). 

Implementation by [UnityEditor](Rewarded-Ad-object) | **Script C#**
- [Load an Ad](#load-an-ad)
- [Ad Availability](#ad-availability)
- [Show the Ad](#display-the-ad)
- [Ad events](#ad-events)
- [Muted Ads Sounds](#muted-ads-sounds)
- [Allow Interstitial ads](#allow-interstitial-ads)
***

Rewarded ads are ads that users have the option of interacting with in exchange for in-app rewards. 

This guide shows you how to integrate rewarded ads into a Unity app.  

Enable Rewarded Ads (Fourth switch) for your game in `Assets > CleverAdsSolutions > Settings` menu:  
![image](https://user-images.githubusercontent.com/22005013/149313530-1687364f-911d-479d-bf2a-b7e80e5f0fa8.png)  

> ❕For easier ads integration using the Unity Editor, try the new [RewardedAdObject](Rewarded-Ad-object).

## Load an Ad
> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> By default, the **auto-load ads mode is used** and a load method does not need to be called.
> Call manual load ad before each show if you use `LoadingManagerMode.Manual only.

Manual load ad.
```cs
manager.LoadAd(AdType.Rewarded);
```

## Ad Availability
You can ask for the ad availability directly by calling the following function:
```cs
bool adLoaded = manager.IsReadyAd(AdType.Rewarded);
```
> <img alt="Issue" src="https://github.com/cleveradssolutions/.github/blob/main/badge/issue.svg"><br>
> We don’t recommend waiting for `IsReadyAd` to change in an Update or Coroutine. This method call the native SDK and can affect the performance of your game. Subscribe to the `OnRewardedAdLoaded` event instead.

## Show the Ad
Before displaying a rewarded ad to users, you must present the user with an explicit choice to view rewarded ad content in exchange for a reward. Rewarded ads must always be an opt-in experience.

To display the ad, call the following method with `AdType.Rewarded`:
```cs
manager.ShowAd(AdType.Rewarded);
```
When you show a rewarded ad, you will subscribe to `OnRewardedAdCompleted` event to handle reward.


## Ad events
To further customize the behavior of your ad, you can hook into a number of events in the ad's lifecycle: loading, opening, closing, and so on. Listen for these events by registering a delegate for the appropriate event, as shown below.

```cs
// Called when ad ready to shown.
manager.OnRewardedAdLoaded += () => Debug.Log("Rewarded loaded");
// Called when ad failed to load with error.
manager.OnRewardedAdFailedToLoad += (error) => Debug.Log("Rewarded failed to load: " + error.GetMessage());
// Called when the ad is displayed with `AdMetaData` about the impression. 
manager.OnRewardedAdOpening += (data) => Debug.Log("Rewarded ad " + data.ToString());
// Called when the ad is failed to display.
manager.OnRewardedAdFailedToShow += (error) => Debug.LogError(error);
// Called when the user clicks on the Ad.
manager.OnRewardedAdClicked += () => Debug.Log("Rewarded ad clicked");
// Called when the ad is completed.
manager.OnRewardedAdCompleted += () => Debug.Log("The user earned the reward.");
// Called when the ad is closed.
manager.OnRewardedAdClosed += () => Debug.Log("Rewarded ad closed");
```

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> When an error occurs during ad impression, executed the `OnRewardedAdFailedToShow` only.  
> `OnRewardedAdClosed` in this case will not be executed, since the impression is not considered successful.

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Read more about event `OnRewardedAdImpression` with [Impression Level Data](Impression-Level-Data) and `AdMetaData`.  

## Muted Ads Sounds
Sounds in Interstitial and Rewarded ads mute state. Disabled by default.  
```cs
CAS.MobileAds.settings.isMutedAdSounds = mute;
```

## Allow Interstitial ads
Sometimes a situation occurs when filling Rewarded ads is not enough, in this case, you can allow the display of Interstitial ads to receiving a reward in any case.  
This option will compare ad cost and serve regular interstitial ads when rewarded video ads are expected to generate less revenue.  
Interstitial Ads does not require to watch the video to the end, but the `OnRewardedAdCompleted` event will be invoked in any case.  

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