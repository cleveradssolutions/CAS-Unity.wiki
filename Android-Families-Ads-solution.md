> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).
***

The Families solution designed for applications tagged at a children's audience.

Solution dependency can be installed/removed using  
`Solutions` section in `Assets > CleverAdsSolutions > Android Settings` window.

## Google Families Ads Program
Google is focused on providing a great experience for families on Google Play and wants to help make sure that any ads served to children are appropriate and compliant with our policies. Review our ads and monetization policy in the Developer Policy Center.

If your app's target audience includes children and serves ads using an ad SDK, you must use one of the ad SDKs below. The following ad SDKs have self-certified that their compliance with Play’s [Families Ads Program](https://play.google.com/about/monetization-ads/families-ads-program/) requirements.

> Quote from the Google [Families Ads program](https://support.google.com/googleplay/android-developer/answer/9283445) page.

## Advertising ID
The [advertising ID](https://support.google.com/googleplay/android-developer/answer/6048248?hl=en) is a unique, user-resettable ID for advertising, provided by Google Play services.  

With Android 12 many mediation partners are starting to include the `com.google.android.gms.permission.AD_ID` permission in the SDK’s library manifest but Families Policy, require that apps not use the Ad ID.  
You must prevent the permission from getting merged into your app by including the following element in your manifest.
To do this, just check `Remove permission to use Advertising ID` option in `Android Settings` window to remove the permission for all manifests.

## App set ID
Add dependency for [App set ID](https://developer.android.com/training/articles/app-set-id) for use cases such as reporting and fraud prevention instead of the Advertising ID.

You can add App set ID dependency to your game in the `Android Settings > Advanced Integration` section.

## The Families Solution includes the following partner networks:
|      Network     |       Banner       |    Interstitial    |      Rewarded      | Privacy Policy |       Home       |
|:----------------:|:------------------:|:------------------:|:------------------:|----------------|:----------------:|
|    Google Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://policies.google.com/technologies/ads) | [admob.google.com](https://admob.google.com/home) |
|     Unity Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://unity3d.com/legal/privacy-policy) |     [unity.com](https://unity.com/solutions/unity-ads)    |
|    IronSource    | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) |    [ironsrc.com](https://www.ironsrc.com)   |
|     AdColony     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.adcolony.com/privacy-policy/) |   [adcolony.com](https://www.adcolony.com)   |
|       Kidoz      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://kidoz.net/privacy-policy/) |     [kidoz.net](https://kidoz.net)    |
|      Vungle      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://vungle.com/privacy/) |    [vungle.com](https://vungle.com)    |
|     AppLovin     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.applovin.com/privacy/) |   [applovin.com](https://www.applovin.com)   |
|      InMobi      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.inmobi.com/privacy-policy/) |    [inmobi.com](https://www.inmobi.com)    |
| SuperAwesome | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.superawesome.com/privacy-hub/privacy-policy/) |    [superawesome.com](https://www.superawesome.com)    |

⚠️ Changing dependencies will change the Android project setting. Please use Android Resolver after the change complete at bottom of the window.

***
> **What’s Next?**  
> 
> - Follow [Advanced integration](Advanced-integration) to add more ad partners to your project dependencies.
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - [Verify your integration](Verify-Integration)
> - Please see the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.
> - Initialize SDK via [Script](Initialize-SDK) or [Unity Editor](Manager-Ad-object).