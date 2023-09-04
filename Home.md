:zap: Prerequisites:
- Unity Editor 2018.4+
- Android Minimum API Level: 21
- Android Target API Level: 33
- iOS Target version: 12
- XCode 14.3 or higher

## Add the CAS package to Your Project
If you are using Unity 2018.4 or newer then you can add CAS SDK to your Unity project using the [Unity Package Manager](https://docs.unity3d.com/Manual/upm-ui.html), or you can import the package manually.  

### Option 1 Unity Package Manager window
In your open Unity project, navigate to `Window -> Package Manager -> + -> Add package from Git URL` and add url:   

![image](https://user-images.githubusercontent.com/22005013/135641554-c38422fa-995e-4e56-9c3a-a89a72172081.png)

Enter the CAS Git URL in the text box and click `Add`:
```
https://github.com/cleveradssolutions/CAS-Unity.git#3.2.4
```

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Check Prerequisites and Troubleshooting on [Install a package from a Git URL](https://docs.unity3d.com/Manual/upm-ui-giturl.html) page of Unity Documentation.  
> To receive release updates, please [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Unity?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Unity/subscription)

### Option 2 Modify manifest.json
Open `YourProject/Packages/manifest.json` file in any text editor and add line in `dependencies` scope:
```json
{ 
"dependencies": {
"com.cleversolutions.ads.unity": "https://github.com/cleveradssolutions/CAS-Unity.git#3.2.4",
} 
}
```

### Option 3 Manual import unity package
1. Download latest [CleverAdsSolutions.unitypackage](https://github.com/cleveradssolutions/CAS-Unity/releases/latest)
2. In your open Unity project, navigate to `Assets > Import Package > Custom Package`.
3. In the `Import Unity Package` window, make sure all of the files are selected and click **Import**.

## Add the External Dependency Manager for Unity  
The CAS Unity plugin is distributed with the [External Dependency Manager for Unity](https://github.com/googlesamples/unity-jar-resolver#external-dependency-manager-for-unity) library. This library is intended for use by any Unity plugin that requires access to Android specific libraries (e.g., AARs) or iOS CocoaPods. It provides Unity plugins the ability to declare dependencies, which are then automatically resolved and copied into your Unity project.
1. Download latest [external-dependency-manager.unitypackage](https://github.com/googlesamples/unity-jar-resolver/blob/master/external-dependency-manager-latest.unitypackage).
2. In your open Unity project, navigate to `Assets > Import Package > Custom Package`.
3. In the `Import Unity Package` window, make sure all of the files are selected and click **Import**.

***
> 🔗 **Done! What’s Next?**  
> 
> - [Configuring native SDK](Configuring-SDK)