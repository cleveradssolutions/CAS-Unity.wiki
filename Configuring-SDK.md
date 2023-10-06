[Apple Kids Category]: https://github.com/cleveradssolutions/CAS-iOS/wiki/Apple-Kids-Category

[CAS Base]: https://cleveradssolutions.com
[Google Ads]: https://admob.google.com/home
[Unity Ads]: https://unity.com/solutions/unity-ads
[IronSource]: https://www.ironsrc.com
[AdColony]: https://www.adcolony.com
[Kidoz]: https://kidoz.net
[SuperAwesome]: https://www.superawesome.com
[Vungle]: https://vungle.com
[AppLovin]: https://www.applovin.com
[InMobi]: https://www.inmobi.com
[Meta AN]: https://www.facebook.com/business/marketing/audience-network
[MyTarget]: https://target.my.com
[Mintegral]: https://www.mintegral.com
[Pangle]: https://www.pangleglobal.com
[Yandex Ads]: https://yandex.com/dev/mobile-ads
[Chartboost]: https://www.chartboost.com
[DigitalTurbine]: https://www.digitalturbine.com

> :zap: Before you start  
> Make sure you have correctly [setup project](Home).  

1. [Set Manager Ids](#manager-ids)
2. [Select ad formats to use](#select-ad-formats-to-use)
3. [Select target audience](#select-target-audience)
4. [Add Ads Solution](#add-ads-solution)
5. [Advanced Integration](#advanced-integration)
6. [Cross-promotion](#cross-promotion)
***
In your Unity project, navigate to `Assets > CleverAdsSolutions > Settings` to create and modify default settings for each native platform.  
> ⭐ Repeat the following steps for each platform in Android Settings and iOS Settings windows.

## Manager Ids
In most cases, a CAS Manager Id is the same as the Android App's package name, and the iOS App's store Id.
- A [package name](https://developer.android.com/studio/build/application-id) uniquely identifies your app on the device and in the Google Play Store.
- The store ID of an iOS app uniquely identifies your app in the Apple App Store.
- You can find an app's store ID in the URL of your app’s Apple App Store listing. For example, the URL of an app page is `apps.apple.com/us/app/id123456789`. The app's store ID is `123456789`.
-  If you haven't created an CAS account and registered an app yet, now's a great time to do so at [cleveradssolutions.com](https://cleveradssolutions.com). 
- In a real app, it is important that you use your actual CAS manager ID.  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> You must define all identifiers that will be used in the application for each platform.

## Select ad formats to use
To improve the performance of your application, we recommend that you only allow ad types that will actually be used in the application.  
![image](https://user-images.githubusercontent.com/22005013/149309079-a3f93150-fb13-422e-9b31-961eedcf7429.png)  

Your choice helps us configuring mediation in the most effective way for you, depending on the chosen ad formats.  
> ❕Read more about [Ads processing](Initialize-CAS#ads-processing) with Clever Ads Solutions.

## Select target audience
Select the audience your game is targeting.  
The changing audience will change the availability of the mediation network dependency.  
- Mixed - The app is intended for audiences of all ages.
- Children - Children restrictions and Google Families Ads Program participation apply to this app. Audience under 12 years old.
- NotChildren - Audience over 12 years old only. There are no restrictions on ad filling.  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Follow the instructions provided in the settings window.   
> Read more about [COPPA compliance](Privacy-Regulations).

## Add Ads Solution
Clever Ads Solutions provide ready-made solutions for you to choose from.
- An **Optimal Ads Solutions** contains a number of stable partner networks that are recommended for use in most applications.  
- A **Families Ads Solutions** designed for applications tagged at a children's audience.  
  - For Android, solution is fully compatible with apps in the [Google Plays Families Policy](Google-Plays-Families-Policy).
  - For iOS, solution is NOT intended for apps in [Apple Kids Category].

In the following table, you can see all the ad networks supported by Clever Ads Solutions. And a list of partners that are included in the Optimal and Families Ads solutions.  

| Network | Banner | Interstitial | Rewarded | Optimal | Families |
|:-------:|:------:|:------------:|:--------:|:-------:|:---------:|
| [CAS Base] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [Google Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [Unity Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [IronSource] | :heavy_minus_sign: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [AdColony] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [Vungle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [InMobi] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [Chartboost] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [DigitalTurbine] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [MyTarget] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | iOS Only |
| [Mintegral] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | iOS Only |
| [Pangle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: |
| [Yandex Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | iOS Only |
| [AppLovin] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | iOS Only |
| [Meta AN] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: |
| [Kidoz] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: |
| [SuperAwesome] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: |

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> Some ad networks require you to do Additional integration steps: [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)

> <img alt="Issue" src="https://github.com/cleveradssolutions/.github/blob/main/badge/issue.svg"><br>
> Changing dependencies will change the Android project setting. Use Android Resolver at bottom of the window after the dependencies changed.

## Advanced Integration
Advanced integration makes it possible to choose any variations of mediation networks.
Feel free not to use ready-made solutions, and choose which mediated ad networks you want to integrate by checking the boxes in `Mediation Adapters` section of settings window.

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> Access to the monetization of the beta ad sources is closed.  
> If you would like to monetize by one of these ad sources, please contact your account manager.

## Cross-promotion
Cross-promotion is an app marketing strategy in which app developers promote one of their titles on another one of their titles. Cross promoting is especially effective for developers with large portfolios of games as a means to move users across titles and use the opportunity to scale each of their apps. This is most commonly used by hyper-casual publishers who have relatively low retention, and use cross promotion to keep users within their app portfolio.  

Start your cross promotion campaign with CAS [here](https://cleveradssolutions.com).  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
>  CrossPromotion can be installed/removed using `Mediation Adapters` section.

***
> 🔗 **Done! What’s Next?**  
>
> - Include [Android](Include-Android) and [iOS](Include-iOS) platforms.