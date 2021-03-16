- [Cross promotion](#cross-promotion)
- Third party partners:  
[Google Ads](#google-ads), [Unity Ads](#unity-ads), [IronSource](#ironsource), [AdColony](#adcolony), [Vungle](#vungle), [AppLovin](#applovin), [InMobi](#inmobi), [Yandex Ads](#yandex-ads), [Start Io](#start-io), [MyTarget](#mytarget)  
- Third party mediation SDK in Beta:  
[Tapjoy](#tapjoy)
***

Although the GDPR and CCPA settings are used by all media adapters, you have the option to override these values for a specific network.  
The CAS mediation adapters provides the `CAS.MediationExtras` constant keys to customize parameters to be sent to networks SDK.  

The following sample code demonstrates how to pass these parameters to the networks adapter:
```c#
b = CAS.MobileAds.BuildManager();
```

## Google Ads
User GDPR consent "1" is accepted and "0" is rejected to Admob.  
User CCPA do not sell data "1" and "0" is use data in ad to Admob.
```c#
b.WithMediationExtras(MediationExtras.AdMobGDPRConsent, "0");
b.WithMediationExtras(MediationExtras.AdMobCCPAOptedOut, "1");
```

## AppLovin
```c#
// User GDPR consent "1" is accepted and "0" is rejected to AppLovin
b.WithMediationExtras(MediationExtras.AppLovinGDPRConsent, "0");
// User CCPA do not sell data "1" and "0" is use data in ad to AppLovin
b.WithMediationExtras(MediationExtras.AppLovinCCPAOptedOut, "1");
// Initialize AppLovin with MAX
b.WithMediationExtras(MediationExtras.AppLovinUseMAX, "1");
```

## AdColony
```c#
// User GDPR consent "1" is accepted and "0" is rejected to AdColony
b.WithMediationExtras(MediationExtras.AdColonyGDPRConsent, "0");
// User CCPA do not sell data "1" and "0" is use data in ad to AdColony
b .WithMediationExtras(MediationExtras.AdColonyCCPAOptedOut, "1");
```

## Vungle
```c#
// User GDPR consent "1" is accepted and "0" is rejected to Vungle
b.WithMediationExtras(MediationExtras.VungleGDPRConsent, "0");
// User CCPA do not sell data "1" and "0" is use data in ad to Vungle
b.WithMediationExtras(MediationExtras.VungleCCPAOptedOut, "1");
// Restrict Use of Android Device ID
b.WithMediationExtras(MediationExtras.vungleAndroidIdOptedOut, "1");
// Restrict Use of IDFV
b.WithMediationExtras(MediationExtras.vunglePublishIDFV, "0");
```

## IronSource
User GDPR consent "1" is accepted and "0" is rejected to IronSource.  
User CCPA do not sell data "1" and "0" is use data in ad to IronSource. 
```c#
b.WithMediationExtras(MediationExtras.ironSourceGDPRConsent, "0");
b.WithMediationExtras(MediationExtras.ironSourceCCPAOptedOut, "1");
```

## Unity Ads
User GDPR consent "1" is accepted and "0" is rejected. 
User CCPA do not sell data "1" and "0" is use data in ad. 
```c#
b.WithMediationExtras(MediationExtras.unityAdsGDPRConsent, "0");
b.WithMediationExtras(MediationExtras.unityAdsCCPAOptedOut, "1");
```

## InMobi
User GDPR consent "1" is accepted and "0" is rejected to InMobi
```c#
b.WithMediationExtras(MediationExtras.inMobiGDPRConsent, "0");
b.WithMediationExtras(MediationExtras.inMobiGDPRIAB, iab_string);
```

## Cross promotion
Enables/disables endless impression Cross promo creative when waterfall have no loaded ad.
```c#
b.WithMediationExtras(MediationExtras.crossPromoEndless, "1");
```

## MyTarget
User GDPR consent "1" is accepted and "0" is rejected to MyTarget
```c#
b.WithMediationExtras(MediationExtras.myTargetGDPRConsent, "0");
```
User CCPA do not sell data "1" and "0" is use data in ad to MyTarget
```c#
b.WithMediationExtras(MediationExtras.myTargetCCPAOptedOut, "1");
```

## Start Io
User GDPR consent "1" is accepted and "0" is rejected to Start.Io
```c#
b.WithMediationExtras(MediationExtras.startAppGDPRConsent, "0");
```

## Yandex Ads
User GDPR consent "1" is accepted and "0" is rejected to Yandex Ads
```c#
b.WithMediationExtras(MediationExtras.yandexAdsGDPRConsent, "0");
```

## Tapjoy
User GDPR consent "1" is accepted and "0" is rejected to Tapjoy.
```c#
b.WithMediationExtras(MediationExtras.tapjoyGDPRConsent, "0");
```