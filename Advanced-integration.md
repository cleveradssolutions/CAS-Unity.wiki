> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

Clever Ads Solutions support partial integration of the third party mediation sdk you really need.  
To do this, use any combination of third-party SDK partial dependencies and one of the ads solutions.    
No additional code is required for each partner network.  

For each dependency can be installed/removed using Advanced Integration in `Assets > CleverAdsSolutions > Settings` window.

|      Network     |       Banner       |    Interstitial    |      Rewarded      | [COPPA](https://www.ftc.gov/enforcement/rules/rulemaking-regulatory-reform-proceedings/childrens-online-privacy-protection-rule) | Privacy Policy |       Home       |
|:----------------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|:----------------:|
|    CAS Base    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://cleveradssolutions.com/privacy-policy) | [cleveradssolutions.com](https://cleveradssolutions.com) |
|    Google Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://policies.google.com/technologies/ads) | [admob.google.com](https://admob.google.com/home) |
|     Unity Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://unity3d.com/legal/privacy-policy) |     [unity.com](https://unity.com/solutions/unity-ads)    |
|    IronSource    | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) |    [ironsrc.com](https://www.ironsrc.com)   |
|     AdColony    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.adcolony.com/privacy-policy/) |   [adcolony.com](https://www.adcolony.com)   |
|       Kidoz      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://kidoz.net/privacy-policy/) |     [kidoz.net](https://kidoz.net)    |
|       SuperAwesome      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.superawesome.com/privacy-hub/privacy-policy/) |     [superawesome.com](https://www.superawesome.com)    |
|      Vungle      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://vungle.com/privacy/) |    [vungle.com](https://vungle.com)    |
|     AppLovin     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.applovin.com/privacy/) |   [applovin.com](https://www.applovin.com)   |
|     Start.io(StartApp)    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.start.io/policy/privacy-policy/) |   [star.io](https://www.start.io)   |
|      InMobi     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.inmobi.com/privacy-policy/) |    [inmobi.com](https://www.inmobi.com)    |
| FB Audience Network | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.facebook.com/docs/audience-network/policy/) |   [facebook.com](https://www.facebook.com/business/marketing/audience-network)   |
|    Yandex Ads    | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :white_check_mark: | [Privacy Policy](https://yandex.com/legal/mobileads_sdk_agreement/) |    [yandex.com](https://yandex.com/dev/mobile-ads/)    |
|       MoPub      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [Privacy Policy](https://www.mopub.com/en/legal/privacy) |     [mopub.com](https://www.mopub.com/)    |
|       MyTarget      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://legal.my.com/us/mytarget/privacy/) |     [target.my.com](https://target.my.com/)    |
|       Chartboost      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://answers.chartboost.com/en-us/articles/200780269) |     [chartboost.com](https://www.chartboost.com)    |
|       Fyber FairBid      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.fyber.com/privacy-policy/) |     [fyber.com](https://www.fyber.com/)    |
|       Mintegral      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.mintegral.com/en/privacy/) |     [mintegral.com](https://www.mintegral.com/)    |
|       Tapjoy(beta)      | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.tapjoy.com/legal/players/privacy-policy/) |     [tapjoy.com](https://www.tapjoy.com)    |


⚠️ Changing dependencies will change the Android project setting. Please use Android Resolver after the change complete at bottom of the window.

> **(beta)** - Third party mediation SDK in closed beta and available upon invite only. If you would like to be considered for the beta, please contact to Support.

## MoPub warnings
### MoPub do not comply with COPPA
Publisher may not provide MoPub with data from end users under age 13. Publisher Partners must not register for MoPub’s services using this website if any of their apps are either: (1) directed to children under age 13 (even if children are not the app’s primary audience), or (2) collect information from children that Publisher Partners know are under age 13. Learn more about [MoPub and COPPA](https://developers.mopub.com/publishers/get-started/).

CAS SDK will limit the use of MoPub if it is clearly not specified like `NotChildren` audience.  
Learn more about [COPPA and EEA Compliance](Privacy-Laws#coppa-and-eea-compliance).

### ACCESS_COARSE_LOCATION permission are included in the MoPub SDK internal AndroidManifest
To remove the embedded permission, add the following tag to your top level `AndroidManifest.xml` during integration: 
```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" tools:node="remove" />
```
> `ACCESS_COARSE_LOCATION` are only required if you want the device to automatically send the user’s location for targeting.

***
> **What’s Next?**  
> 
> - [Verify your integration](Verify-Integration)
> - Please see the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.
> - Initialize SDK via [Script](Initialize-SDK) or [Unity Editor](Manager-Ad-object).