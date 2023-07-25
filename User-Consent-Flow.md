> :zap: Before you start  
> Make sure you have correctly [Privacy Regulations](Privacy-Regulations). 

- [Add Apple User Tracking usage description](#add-apple-user-tracking-usage-description)
- [Automatic consent flow](#automatic-consent-flow)
  - [Privacy policy URL](#privacy-policy-url)
  - [Overview flow](#overview-flow)
  - [Disable flow](#disable-flow)
- [Manual consent flow](#manual-consent-flow)
- [CAS Unity Consent plugin](#cas-unity-consent-plugin)
- [Custom Consent Logic](#custom-consent-logic)
  - [Request Apple App Tracking Transparency framework](#request-apple-app-tracking-transparency-framework)
  - [Consent in GDPR and Other regions](#consent-in-gdpr-and-other-regions)
  - [Multi-State Consumer privacy laws](#multi-state-consumer-privacy-laws)
***
In order for CAS and our ad providers to deliver ads that are more relevant to your users, as a mobile app publisher, you need to collect explicit user consent.

### 1. Asking Apple's user permission to track them or access their device’s advertising identifier
With iOS 14.5 and later, you need to receive the user’s permission through the AppTrackingTransparency framework in order to track them or access their device’s advertising identifier. 

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> If an iOS App does not present this request, the IDFA will automatically be zeroed out, which may lead to a significant loss in ad revenue.

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Read more about Asking Permission to Track and AppTrackingTransparency Framework on [Apple developer page](https://developer.apple.com/app-store/user-privacy-and-data-use/)

### 2. Opt-in consent for the collection and use of personal data in the regions covered by GDPR, CCPA, LGPD, PIPEDA.
Any businesses established are required to comply with GDPR in Europe, CCPA in California, LGPD in Brazil, PIPEDA in Canada or risk facing heavy fines.

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Keep in mind that it’s best to contact qualified legal professionals, if you haven’t done so already, to get more information and be well-prepared for compliance.  
> 
> Read more about:
> - GDPR - [General Data Protection Regulation](https://gdpr-info.eu)
> - CCPA - [The California Consumer Privacy Act](https://theccpa.org)
> - LGPD - [General Personal Data Protection Act](https://lgpd-brazil.info)
> - PIPEDA - [The _Personal Information Protection and Electronic Documents Act](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/)

To provide users of your app with a consent dialog, review the possible solutions and select one for your app.
 - Standalone CAS [Automatic Consent Flow](#automatic-consent-flow). This means you don't need to add anything else.
 - [CAS Unity Consent plugin](#cas-unity-consent-plugin). You can customize the dialogue to match the look and feel of your game.
 - [Custom Consent Logic](#custom-consent-logic) if you are using your own or a third-party party consent mechanism. 

## Add Apple User Tracking usage description
To use the AppTrackingTransparency framework:
Set up a `NSUserTrackingUsageDescription` to display a system-permission alert request for your app installed on end-user devices.  
In Unity, use `Assets > Clever Ads Solutions > iOS Settings` menu to check:  
- [x] User Tracking Usage description  

And fill table for every language yon want with the [ISO-639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) in the first column and localized description in second column.  
If you want to use the description in English only, remove the rest of the languages.  

## Automatic consent flow
The automatic ask for consent from the user introduced in CAS 3.0. To get consent for collecting personal data of your users, we suggest you use a built-in Consent Flow, comes with a pre-made consent form that you can easily present to your users. That means you no longer need to create your own consent window.  

The user will see the consent flow when your app create CAS Manager. When the user completes the flow, the SDK calls your initialization-completion handler.
```c#
let builder = CAS.MobileAds.BuildManager();
builder.WithInitListener((success, error) => {
    // The user completes the flow here
    
    // Consent status can be checked via
    // var consent = CAS.MobileAds.settings.userConsent;

    // Initialize other 3rd-party SDKs
});
```
Don't forget to apply the configuration by calling the `builder.Build()` function.

> <img alt="Danger" src="https://github.com/cleveradssolutions/.github/blob/main/badge/danger.svg"><br>
>  You must wait until the user finishes the consent flow before you initialize third-party SDKs (such as MMPs or analytics SDKs). For this reason, initialize such SDKs from within your initialization-completion callback. If you were to initialize these third-party SDKs before the user completes the consent flow, these third-party SDKs would not be able to access relevant identifiers and you would suffer a material impact on measurement, reporting, and ad revenue.

### Privacy Policy URL
One requirement of the consent dialog is to provide the user with a link to the Privacy Policy.  
To add a link to the Privacy policy, create CAS Manager `WithConsentFlow()`:
```c#
builder.WithConsentFlow(
    new ConsentFlow()
        .WithPrivacyPolicy("https://url_to_privacy_policy")
);
```
> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> If you don't define a link to your application's policy, the user will follow the link to [Clever Ads Solutions policy](https://cleveradssolutions.com/privacy-policy).

### Overview flow
### Android Consent Flow

<img src="https://user-images.githubusercontent.com/22005013/218118535-3df0c988-93ab-435a-83e0-5f737f627a0b.jpg"  width="300" height="330">

#### iOS Consent Flow
![iOSConsentFlow](https://user-images.githubusercontent.com/22005013/218103785-ae6d0ad8-cc7a-41d6-9132-3dd2bfbdb8b1.jpg)

1. Pre-request user permission form for tracking.
2. System request from Apple App Tracking Transparency framework.
3. Opt-in consent for the collection and use of personal data in the regions covered by GDPR, CCPA, LGPD, PIPEDA.

#### Users will not see the ATT request if at least one of the following is true
- Users using iOS versions below 14.5
- Users who have indicated that they do not allow apps to ask to track them, by setting *Settings > Privacy, Allow Apps to Request to Track*
- Users with child accounts, or who are under age 18, who are signed in via their Apple ID
- Users who have already answered so far
- The app does not have a usage tracking description in **Info.plist** under `NSUserTrackingUsageDescription` key

#### Users will not see the Consent dialog if at least one of following is true
- Users located in regions that are not covered by information protection
- Users who are subject to COPPA restrictions.
- Users who have seen the Google User Messaging Platform form.
- Users for whom consent is defined in the `CAS.MobileAds.settings.userConsent`

### Disable flow
CAS consent flow is enabled by default. You can disable the consent flow by creating CAS Manager `WithConsentFlow()`:
```csharp
builder.WithConsentFlow(
    new ConsentFlow(isEnabled: false)
);
```

## Manual consent flow
You can use the `ShowConsentFlow()` method with the `ConsentFlow` instance to present the dialog.
```csharp
MobileAds.ShowConsentFlow(
  new ConsentFlow()
    .WithCompletionListener(() => {
        if (MobileAds.settings.userConsent == ConsentStatus.Accepted) {
            // any actions here
        }
    })
);
```
If you need to perform any actions after the user has made a choice the dialog, place that logic in the `CompletionListener`.  

## Meta Audience Network Data Processing Options for Users in California
The CAS does not support your handling of CCPA opt-out values for Meta Audience Network, you must work directly with the network to  purposes of your obligations for CCPA compliance.  

To learn how to implement Meta Audience Network’s “Limited Data Use” flag, read the [Additional Meta AudienceNetwork steps](Additional-Meta-AudienceNetwork-steps).

## Custom Consent Logic
The following instructions apply if you are using your own or a third-party party consent mechanism. 

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> You must set the privacy options before creating the CAS Manager to disable the automatic CAS consent flow and advertising SDKs are initialized respecting the user's consent.

### Request Apple App Tracking Transparency framework
Call `CAS.ATTrackingStatus.Request()` to present the app-tracking authorization request to the end user.  
We recommend waiting for the completion callback prior to initialize CAS SDK so that if the user grants the App Tracking Transparency permission, the CAS mediation can use the IDFA in ad requests.
```cs
CAS.ATTrackingStatus.Request( ( status ) =>
{
    // Tracking authorization completed. Start initialize here.
    CAS.MobileAds.BuildManager().Initialize();
    // Initialize other third-party SDKs such as MMPs or analytic
    // Do not initialize mediated advertising SDKs (CAS does that for you).
} );
```

For a better user experience, we recommend adding a **Pre permission pop-up** preceding the call to `CAS.ATTrackingStatus.Request()` to clarify the permission and data usage to users.  

### Consent in GDPR and Other regions
CAS shares these set consent values via adapters to supported mediation partners.  

If the user consents to interest-based advertising, set the user consent `Accepted` flag:
```c#
CAS.MobileAds.settings.userConsent = ConsentStatus.Accepted;
```
If the user does NOT consent to interest-based advertising, set the user consent `Denied` flag:
```c#
CAS.MobileAds.settings.userConsent = ConsentStatus.Denied;
```

Once you set the consent value, CAS will continue to respect that value for the lifetime of your application or until the user consents to interest-based advertising.

### Multi-State Consumer privacy laws
California and Virginia laws may require you to display a “Do Not Sell or Share My Personal Information” link or provide other options to users located in those states to opt out of interest-based advertising. You must set a flag that indicates whether users in those states opt out of interest-based advertising or the sale or share of personal information for interest-based advertising.

If a user does NOT opt out of interest-based advertising, set the `OptInSale` flag: 
```c#
CAS.MobileAds.settings.userCCPAStatus = CCPAStatus.OptInSale;
```
If a user does opt out of interest-based advertising, set the `OptOutSale` flag:
```c#
CAS.MobileAds.settings.userCCPAStatus = CCPAStatus.OptOutSale;
```
You do not need to set this flag for users who are outside California. If you do set this flag for such users, this will not impact how ads are served to them.

***
>  🔗 **Done! What’s Next?**  
> 
> - Initialize CAS before using ad formats using [UnityEditor](Manager-Ad-object) or [Script C#](Initialize-CAS)