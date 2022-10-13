- [Add the CAS package to Your Project](#add-the-cas-package-to-your-project)
- [Add the External Dependency Manager for Unity](#add-the-external-dependency-manager-for-unity)
- [Documentation comments issue with Assembly Definition](#documentation-comments-issue-with-assembly-definition)
***

## Add the CAS package to Your Project
If you are using Unity 2018.4 or newer then you can add CAS SDK to your Unity project using the [Unity Package Manager](https://docs.unity3d.com/Manual/upm-ui.html), or you can import the package manually.  

### Option 1 Unity Package Manager window
In your open Unity project, navigate to `Window -> Package Manager -> + -> Add package from Git URL` and add url:  

![image](https://user-images.githubusercontent.com/22005013/135641554-c38422fa-995e-4e56-9c3a-a89a72172081.png)

```
https://github.com/cleveradssolutions/CAS-Unity.git#2.9.3
```

> ⭐ To receive release updates, please [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Unity?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Unity/subscription)

### Option 2 Modify `manifest.json`
Open `YourProject/Packages/manifest.json` file in any text editor and add line in `dependencies` scope:
```json
{ 
"dependencies": {
"com.cleversolutions.ads.unity": "https://github.com/cleveradssolutions/CAS-Unity.git#2.9.3",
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

## Documentation comments issue with Assembly Definition
Unity still does not generate XML documentation for compiled assemblies in packages. It does however provide options to reference the package sources instead of the compiled assemblies, in which case the documentation will be picked up (and your editor will have to index more files).
1. Go to `Preferences > External Tools`
2. Check the Generate `.csproj` files for:
   - [x] Git packages
3. Press Regenerate project files button.  

![image](https://user-images.githubusercontent.com/22005013/166686831-4f1d8440-7b96-4498-9147-4339eae8f745.png)

***
> **What’s Next?**  
> 
> - Follow our integration guides:
>   - [Configuring SDK](Configuring-SDK)
>   - [Preparing Mediated Networks](Preparing-Mediated-Networks)
>   - [Include Android](Include-Android)
>   - [Include iOS](Include-iOS)