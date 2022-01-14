> :zap: Before you start  
> Make sure you have correctly [configure SDK](Configuring-SDK).

Implementation by [UnityEditor](Manager-Ad-object) | **Script C#**
- [Initialize MediationManager](#initialize-mediationmanager)
- [Always test with test ads](#always-test-with-test-ads)
- [Subscribe to Ad Loading response](#subscribe-to-ad-loading-response)
- [Retrieve the Version Number](#retrieve-the-version-number)
***

# Initialize MediationManager
To display ads, you must initialize the mediation manager with a unique `managerID`.   
This needs to be done only once for each manager, ideally at app launch.  

If you haven't created an CAS account and registered an app yet, now's a great time to do so at [cleveradssolutions.com](https://cleveradssolutions.com). In a real app, it is important that you use your actual CAS manager ID.  

The settings for initializing the mediation manager are contained in a `CASInitSettings` asset.  
The CASInitSettings is unique for each supported runtime platform and can be created and modified using the editor `Assets > CleverAdsSolutions > Settings` menu.  
Also you can change any properties of the asset using `CAS.MobileAds.BuildManager()`.  

Here's an example of how to call `Initialize()` within the `Start()` method of a script attached to a GameObject:
```c#
using CAS;

class CleverAdsSolutionsDemoScript : MonoBehaviour
{
    IMediationManager manager;
    void Start()
    {
        // Configure AdsSettings before initialize
        CASInitSettings builder = MobileAds.BuildManager();
        // Any changes CASInitSettings properties
        // Select first Manager Id from list in settings asset
        builder.WithManagerIdAtIndex(0); 
        // Add initialize listener
        builder.WithInitListener((success, error) => {
            // CAS manager initialization done
        });
        // Call Initialize method in any case to get IMediationManager instance
        manager = builder.Initialize();
    }
}
```
> ⚠️ Do not initialize mediated advertising SDKs (CAS does that for you).  
> Not following this step will result in noticeable integration issues.

## Subscribe to Ad Loading response
The CAS Unity Plugin fires several events to inform you of ad availability and states.
```c#
void OnEnable () {
    ...
    // Executed when AdType load ad response
    manager.OnLoadedAd += CASLoaded;
    // Executed when AdType failed to load ad response with error message
    manager.OnFailedToLoadAd += CASFailedToLoad;
}
```

## Retrieve the Version Number
To programmatically retrieve the Unity Plugin and the native SDK version number at runtime, CAS provides the following strings:
```cs
string pluginVersion = CAS.MobileAds.wrapperVersion;
string nativeSDKVersion = CAS.MobileAds.GetSDKVersion();
```

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
> - Please see the [Privacy page](Privacy-laws) to learn how to ensure that your application complies with privacy regulations.