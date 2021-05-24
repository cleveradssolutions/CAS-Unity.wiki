> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

Solution dependency can be installed/removed using `Solutions` section in `Assets > CleverAdsSolutions > iOS Settings` window.

## Recommended solution (Optimal)
The solution contains all the recommended mediation networks that will be used for the mixed audience of the application.  
> ⭐ You can change the target audience for a specific user at runtime and this will limit the behavior of the media networks.

|      Network     |       Banner       |    Interstitial    |      Rewarded      | [COPPA](https://www.ftc.gov/enforcement/rules/rulemaking-regulatory-reform-proceedings/childrens-online-privacy-protection-rule) | Privacy Policy |       Home       |
|:----------------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|:----------------:|
|    Google Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://policies.google.com/technologies/ads) | [admob.google.com](https://admob.google.com/home) |
|     Unity Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://unity3d.com/legal/privacy-policy) |     [unity.com](https://unity.com/solutions/unity-ads)    |
|    IronSource   | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) |    [ironsrc.com](https://www.ironsrc.com)   |
|     AdColony     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.adcolony.com/privacy-policy/) |   [adcolony.com](https://www.adcolony.com)   |
|       Kidoz      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://kidoz.net/privacy-policy/) |     [kidoz.net](https://kidoz.net)    |
|       SuperAwesome      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.superawesome.com/privacy-hub/privacy-policy/) |     [superawesome.com](https://www.superawesome.com)    |
|      Vungle      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://vungle.com/privacy/) |    [vungle.com](https://vungle.com)    |
|     AppLovin     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.applovin.com/privacy/) |   [applovin.com](https://www.applovin.com)   |
|     Start.io(StartApp)     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.start.io/policy/privacy-policy/) |   [star.io](https://www.start.io)   |
|      InMobi      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.inmobi.com/privacy-policy/) |    [inmobi.com](https://www.inmobi.com)    |
| Audience Network | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.facebook.com/docs/audience-network/policy/) |   [facebook.com](https://www.facebook.com/business/marketing/audience-network)   |
|    Yandex Ads    | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :white_check_mark: | [Privacy Policy](https://yandex.com/legal/mobileads_sdk_agreement/) |    [yandex.com](https://yandex.com/dev/mobile-ads/)    |
|    FairBid    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.fyber.com/privacy-policy/) |    [fyber.com](https://www.fyber.com/)    |

***
> **What’s Next?**  
> 
> - Follow [Advanced integration](Advanced-integration) to add more ad partners to your project dependencies.
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - [Verify your integration](Verify-Integration)
> - Please see the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.
> - Initialize SDK via [Script](Initialize-SDK) or [Unity Editor](Manager-Ad-object).