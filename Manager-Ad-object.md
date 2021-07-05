> :zap: Before you start  
> Make sure you have correctly [configure SDK](Configuring-SDK).

Implementation by **UnityEditor** | [Script C#](Initialize-SDK)
***
To display ads, you must initialize the mediation manager with a unique Manager ID.   
This needs to be done only once for each manager, ideally on first scene.  

1. Add an GameObject to your scene using `GameObject > Create Empty` in the Unity Editor.
2. Add Component `CleverAdsSolutions/Initialize Manager Ad Object` in the inspector to new GameObject.
3. Select [Manager ID](Configuring-SDK#manager-ids) from settings asset for each runtime platform.  
4. Invoke a `Initialize()` method to begin initialization.

![image](https://user-images.githubusercontent.com/22005013/111319757-03e89c80-866f-11eb-878e-fefcb3842ccf.png)

- **Initialize On Awake**  
Automatically invoke the `Initialize()` method on the component awake.
- **OnInitialized**  
The Unity event will be invoked when the Mediation Manager is initialized and ready.

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ad-object)
>   - [Interstitial Ads](Interstitial-Ad-object)
>   - [Rewarded Ads](Rewarded-Ad-object)