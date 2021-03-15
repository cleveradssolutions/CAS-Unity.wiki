> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

Clever Ads Solutions support partial integration of the third party mediation sdk you really need.  
To do this, use any combination of third-party SDK partial dependencies and one of the ads solutions.    
No additional code is required for each partner network.  

For each dependency can be installed/removed using Advanced Integration in `Assets > CleverAdsSolutions > Settings` window.

|      Network     |       Banner       |    Interstitial    |      Rewarded      | [COPPA](https://www.ftc.gov/enforcement/rules/rulemaking-regulatory-reform-proceedings/childrens-online-privacy-protection-rule) | Privacy Policy |       Home       |
|:----------------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|:----------------:|
|    [CAS Base](#cas-core)    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://cleveradssolutions.com/privacy-policy) | [cleveradssolutions.com](https://cleveradssolutions.com) |
|    [Google Ads](#google-ads)    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://policies.google.com/technologies/ads) | [admob.google.com](https://admob.google.com/home) |
|     [Unity Ads](#unity-ads)    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://unity3d.com/legal/privacy-policy) |     [unity.com](https://unity.com/solutions/unity-ads)    |
|    [IronSource](#ironsource)    | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) |    [ironsrc.com](https://www.ironsrc.com)   |
|     [AdColony](#adcolony)     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.adcolony.com/privacy-policy/) |   [adcolony.com](https://www.adcolony.com)   |
|       [Kidoz](#kidoz)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://kidoz.net/privacy-policy/) |     [kidoz.net](https://kidoz.net)    |
|       [SuperAwesome](#superawesome)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.superawesome.com/privacy-hub/privacy-policy/) |     [superawesome.com](https://www.superawesome.com)    |
|      [Vungle](#vungle)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://vungle.com/privacy/) |    [vungle.com](https://vungle.com)    |
|     [AppLovin](#applovin)     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.applovin.com/privacy/) |   [applovin.com](https://www.applovin.com)   |
|     [Start.io](#start-io)     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.start.io/policy/privacy-policy/) |   [star.io](https://www.start.io)   |
|      [InMobi](#inmobi)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.inmobi.com/privacy-policy/) |    [inmobi.com](https://www.inmobi.com)    |
| [Audience Network](#facebook-audience-network) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.facebook.com/docs/audience-network/policy/) |   [facebook.com](https://www.facebook.com/business/marketing/audience-network)   |
|    [Yandex Ads](#yandex-ads)    | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :white_check_mark: | [Privacy Policy](https://yandex.com/legal/mobileads_sdk_agreement/) |    [yandex.com](https://yandex.com/dev/mobile-ads/)    |
|       [MoPub](#mopub)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [Privacy Policy](https://www.mopub.com/en/legal/privacy) |     [mopub.com](https://www.mopub.com/)    |
|       [MyTarget](#mytarget)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://legal.my.com/us/mytarget/privacy/) |     [target.my.com](https://target.my.com/)    |
|       [Chartboost](#chartboost)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://answers.chartboost.com/en-us/articles/200780269) |     [chartboost.com](https://www.chartboost.com)    |
|       [Tapjoy](#tapjoy)(beta)      | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.tapjoy.com/legal/players/privacy-policy/) |     [tapjoy.com](https://www.tapjoy.com)    |
|       [Amazon Ads](#amazon-ads)(beta)      | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | [Privacy Policy](https://advertising.amazon.com/legal/privacy-notice) |     [advertising.amazon.com](https://advertising.amazon.com)    |
|       [Verizon Media](#verizon-media)(beta)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [Privacy Policy](https://www.verizonmedia.com/policies/us/en/verizonmedia/privacy/) |     [verizonmedia.com](https://www.verizonmedia.com/advertising/solutions#/mobile)    |
|       [MobFox](#mobfox)(beta)      | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | :white_check_mark: | [Privacy Policy](https://www.mobfox.com/privacy-policy/) |     [mobfox.com](https://www.mobfox.com)    |

⚠️ Changing dependencies will change the Android project setting. Please use Android Resolver after the change complete at bottom of the window.

> **(beta)** - Third party mediation SDK in closed beta and available upon invite only. If you would like to be considered for the beta, please contact to Support.

***
> **What’s Next?**  
> 
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - Follow our integration guides and configure our sdk:
>   - [Configuring SDK](Configuring-SDK)
> - [Verify your integration](Verify-Integration)