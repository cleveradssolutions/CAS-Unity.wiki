> :zap: Before you start  
> Make sure you have correctly [configure SDK](Configuring-SDK).
- [GDPR Managing Consent](#GDPR-Managing-Consent)
- [CCPA Compliance](#CCPA-Compliance)
- [COPPA and EEA Compliance](#COPPA-and-EEA-Compliance)
- [Unity User Consent module](#user-consent-module)
***

This documentation is provided for compliance with various privacy laws. If you are collecting consent from your users, you can make use of APIs discussed below to inform CAS and all downstream consumers of this information.  

A detailed article on the use of user data can be found in the [Privacy Policy](https://cleveradssolutions.com/privacy-policy).

> ⭐ We recommend to set Privacy API before initializing CAS SDK.

## GDPR Managing Consent
This documentation is provided for compliance with the European Union's [General Data Protection Regulation (GDPR)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679). In order to pass GDPR consent from your users, you should make use of the APIs and methods discussed below to inform CAS and all downstream consumers of this information.  

**Passing Consent** to CAS API, use this functions:  
When the user **provide consent** use:
```c#
CAS.MobileAds.settings.userConsent = ConsentStatus.Accepted;
```
When the user **did not consent** use:
```c#
CAS.MobileAds.settings.userConsent = ConsentStatus.Denied;
```
By default, user consent management is passed on to media networks:
```c#
CAS.MobileAds.settings.userConsent = ConsentStatus.Undefined;
```

## CCPA Compliance
This documentation is provided for compliance with the California Consumer Privacy Act (CCPA). In order to pass CCPA opt-outs from your users, you should make use of the APIs discussed below to inform CAS and all downstream consumers of this information.  

**Passing Opt-outs**
In the Android SDK v1.4, we added privacy methods to our AdsSettings API for additional support in CCPA compliance. To successfully pass us an opt-out signal, the publisher will need to provide CAS a signal to indicate whether CCPA legislation is applicable to the user in addition to the actual consent value.  

When user has **opted-in** to the sale of their data, as defined by the CCPA, and CAS should continue with our standard processing of user information.  
```c#
CAS.MobileAds.settings.userCCPAStatus = CCPAStatus.OptInSale;
```
When user has **opted-out** to the sale of their data use:  
```c#
CAS.MobileAds.settings.userCCPAStatus = CCPAStatus.OptOutSale;
```
By default, user consent management is passed on to media networks. For reset state:
```c#
CAS.MobileAds.settings.userCCPAStatus = CCPAStatus.Undefined;
```

##  COPPA and EEA Compliance
This documentation is provided for additional compliance with the [Children’s Online Privacy Protection Act (COPPA)](https://www.ftc.gov/tips-advice/business-center/privacy-and-security/children%27s-privacy). Publishers may designate all inventory within their applications as being child-directed or as COPPA-applicable though our UI. Publishers who have knowledge of specific individuals as being COPPA-applicable should make use of the API discussed below to inform CAS and all downstream consumers of this information.  

### Audience.Children
Audiences under the age of 13 who subject of COPPA.  
```c#
CAS.MobileAds.settings.taggedAudience = Audience.Children;
```
When using this feature, a Tag For Users under the Age of Consent in Europe (TFUA) parameter will be included in the ad request.  
Also the state of GDPR and CCPA will be overridden automatically to `ConsentStatus.Denied` and `CCPAStatus.OptOutSale`.  

It also allows application to comply with the Google Play Families Policy requirements:
 - Ads displayed to those users do not involve interest-based advertising or remarketing;
 - Ads displayed to those users present content that is appropriate for children;
 - Ads displayed to those users follow the Families ad format requirements;
 - Compliance with all applicable legal regulations and industry standards relating to advertising to children.

### Audience.NotChildren
Audiences over the age of 13 NOT subject to the restrictions of child protection laws.
```c#
CAS.MobileAds.settings.taggedAudience = Audience.NotChildren;
```

### Audience.Mixed
The user's age has not been determined.
```c#
CAS.MobileAds.settings.taggedAudience = Audience.Mixed;
```
If your app's target age groups include both children and older audiences, any ads that may be shown to children must comply with Google Play's Families Ads Program.  
A neutral age screen must be implemented so that any ads not suitable for children are only shown to older audiences.  
A neutral age screen is a mechanism to verify a user's age in a way that doesn't encourage them to falsify their age and gain access to areas of your app that aren't designed for children, for example, an age gate.

## User Consent module
Every application, except for children, must make certain disclosures to users in the European Economic Area (EEA) along with the UK and obtain their consent to use cookies or other local storage, where legally required, and to use personal data (such as AdID) to serve ads. This policy reflects the requirements of the EU ePrivacy Directive and the General Data Protection Regulation (GDPR).  

The [CAS Unity Consent](https://github.com/cleveradssolutions/CAS-Unity-Consent) provides tools for publishers to request consent for personalized ads as well as to handle [Apple's App Tracking Transparency (ATT)](https://developer.apple.com/documentation/apptrackingtransparency) requirements. Publishers can use the SDK to handle either or both of these requests by showing a single a form, as all of the configuration happens in the unity inspector.

***
> **What’s Next?**  
> 
> - [Initialize SDK](Initialize-SDK)
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)