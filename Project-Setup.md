## Add the CAS package to Your Project
If you are using Unity 2018.4 or newer then you can add CAS SDK to your Unity project using the [Unity Package Manager](https://docs.unity3d.com/Manual/upm-ui.html), or you can import the package manually.  

### Option 1 Unity Package Manager
1. Add the **Game Package Registry by Google**  and CAS dependency to your Unity project.  
Modify `Packages/manifest.json`  to the following form:
```json
{
"scopedRegistries": [
  {
    "name": "Game Package Registry by Google",
    "url": "https://unityregistry-pa.googleapis.com",
    "scopes": [
      "com.google"
    ]
  }
],
"dependencies": {
"com.cleversolutions.ads.unity": "https://github.com/cleveradssolutions/CAS-Unity.git#2.2.2"
}
}
```

> ⭐ To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Unity?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Unity/subscription)

2. Add the External Dependency Manager for Unity  
The CAS Unity plugin is distributed with the [External Dependency Manager for Unity](https://github.com/googlesamples/unity-jar-resolver#external-dependency-manager-for-unity) library. This library is intended for use by any Unity plugin that requires access to Android specific libraries (e.g., AARs) or iOS CocoaPods. It provides Unity plugins the ability to declare dependencies, which are then automatically resolved and copied into your Unity project.
   1. Download latest [external-dependency-manager.unitypackage](https://github.com/googlesamples/unity-jar-resolver/releases).
   2. Import .unitypackage to your project.

### Option 2 Manual import package
1. Download latest [CleverAdsSolutions.unitypackage](https://github.com/cleveradssolutions/CAS-Unity/releases/latest)
2. In your open Unity project, navigate to `Assets > Import Package > Custom Package`.
3. In the `Import Unity Package` window, make sure all of the files are selected and click **Import**.

***
> **What’s Next?**  
> 
> - Follow our integration guides:
>   - [Android solutions](Android-solutions)
>   - [iOS solutions](iOS-solutions)
>   - [Advanced integration](Advanced-integration)
>   - [Include Android](Include-Android)
>   - [Include iOS](Include-iOS)