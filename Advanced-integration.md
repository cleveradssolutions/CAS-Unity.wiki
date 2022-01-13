> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

Clever Ads Solutions support partial integration of the third party mediation sdk you really need.  
To do this, use any combination of third-party SDK partial dependencies and one of the ads solutions.    
No additional code is required for each partner network.  

For each dependency can be installed/removed using Advanced Integration in `Assets > CleverAdsSolutions > Settings` window.

|      Network     |       Banner       |    Interstitial    |      Rewarded      | Privacy Policy |       Home       |
|:----------------:|:------------------:|:------------------:|:------------------:|:------------------:|:----------------:|
|    CAS Base    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://cleveradssolutions.com/privacy-policy) | [cleveradssolutions.com](https://cleveradssolutions.com) |
|    Google Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://policies.google.com/technologies/ads) | [admob.google.com](https://admob.google.com/home) |
|     Unity Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://unity3d.com/legal/privacy-policy) |     [unity.com](https://unity.com/solutions/unity-ads)    |
|    IronSource    | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) |    [ironsrc.com](https://www.ironsrc.com)   |
|     AdColony    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.adcolony.com/privacy-policy/) |   [adcolony.com](https://www.adcolony.com)   |
|       Kidoz      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://kidoz.net/privacy-policy/) |     [kidoz.net](https://kidoz.net)    |
|       SuperAwesome      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.superawesome.com/privacy-hub/privacy-policy/) |     [superawesome.com](https://www.superawesome.com)    |
|      Vungle      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://vungle.com/privacy/) |    [vungle.com](https://vungle.com)    |
|     AppLovin     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.applovin.com/privacy/) |   [applovin.com](https://www.applovin.com)   |
|      InMobi     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.inmobi.com/privacy-policy/) |    [inmobi.com](https://www.inmobi.com)    |
| FB Audience Network | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.facebook.com/docs/audience-network/policy/) |   [facebook.com](https://www.facebook.com/business/marketing/audience-network)   |
|    Yandex Ads    | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | [Privacy Policy](https://yandex.com/legal/mobileads_sdk_agreement/) |    [yandex.com](https://yandex.com/dev/mobile-ads/)    |
|       MyTarget      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://legal.my.com/us/mytarget/privacy/) |     [target.my.com](https://target.my.com/)    |
|       Mintegral      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.mintegral.com/en/privacy/) |     [mintegral.com](https://www.mintegral.com/)    |
|       Pangle      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.pangleglobal.com/privacy/enduser-en) |     [pangleglobal.com](https://www.pangleglobal.com/)    |
|    Tapjoy    | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.tapjoy.com/legal/players/privacy-policy/) |    [tapjoy.com](https://www.tapjoy.com/)    |

⚠️ Changing dependencies will change the Android project setting. Please use Android Resolver after the change complete at bottom of the window.


## Vungle Android
[WRITE_EXTERNAL_STORAGE permission issue](https://support.vungle.com/hc/en-us/articles/360031895992).  
"WRITE_EXTERNAL_STORAGE" is a permission we recommend to apply for, but it is not required. If there is any conflict with your application, you can choose to remove or modify it.  

Please add the following code in Androidmanifest.xml according to your project requirements:
Remove permission:
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" tools:node="remove"/>
```
Modify permission:
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" tools:node="replace"/>
```

***
> **What’s Next?**  
> 
> - [Verify your integration](Verify-Integration)
> - Please see the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.
> - Initialize SDK via [Script](Initialize-SDK) or [Unity Editor](Manager-Ad-object).