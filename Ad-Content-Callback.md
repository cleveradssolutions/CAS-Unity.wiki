- [General Ad availability events](#general-ad-availability-events)
- [Banner Ad state events](#banner-ad-state-events)
- [Interstitial Ad state events](#interstitial-ad-state-events)
- [Rewarded Ad state events](#rewarded-ad-state-events)
***
The CAS Unity Plugin fires several events to inform you of ad availability and states.

## General Ad availability events
```c#
void OnEnable () {
    ...
    // Executed when AdType load ad response
    manager.OnLoadedAd += CASLoaded;
    // Executed when AdType failed to load ad response with error message
    manager.OnFailedToLoadAd += CASFailedToLoad;
}
```
## Banner Ad state events
```c#
void OnEnable () {
    ...
    // Executed when the ad is displayed.
    manager.OnBannerAdShown += CASBannerShown;
    // Executed when the ad is failed to display.
    // The Banner may automatically appear when the Ad is ready again.
    // This will trigger the OnBannerAdShown callback again.
    manager.OnBannerAdFailedToShow += CASBannerFailedToShow;
    // Executed when the user clicks on an Ad.
    manager.OnBannerAdClicked += CASBannerClicked;
    // Executed when the ad is hidden from screen.
    manager.OnBannerAdHidden += CASBannerAdHidden;
}
```

## Interstitial Ad state events
```c#
void OnEnable () {
    ...
    // Executed when the ad is displayed.
    manager.OnInterstitialAdShown += CASInterstitialShown;
    // Executed when the ad is failed to display.
    manager.OnInterstitialAdFailedToShow += CASInterstitialFailedToShow;
    // Executed when the user clicks on an Ad.
    manager.OnInterstitialAdClicked += CASInterstitialClicked;
    // Executed when the ad is closed.
    manager.OnInterstitialAdClosed += CASInterstitialClosed;
}
```
## Rewarded Ad state events
```c#
void OnEnable () {
    ...
    // Executed when the ad is displayed.
    manager.OnRewardedAdShown += CASRewardedShown;
    // Executed when the ad is failed to display.
    manager.OnRewardedAdFailedToShow += CASRewardedFailedToShow;
    // Executed when the user clicks on an Ad.
    manager.OnRewardedAdClicked += CASRewardedClicked;
    // Executed when the ad is completed.
    manager.OnRewardedAdCompleted += CASRewardedCompleted;
    // Executed when the ad is closed.
    manager.OnRewardedAdClosed += CASRewardedClosed;
}
```
