> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

- [Configure Gradle](#configure-gradle)
- [Configure EDM4U](#configure-edm4u)
- [Enable MultiDEX](#enable-multidex)
- [Update Gradle wrapper](#update-gradle-wrapper)
- [Proguard issue](#proguard-issue)
***
The Clever Ads Solutions Unity plugin is distributed with the [EDM4U](https://github.com/googlesamples/unity-jar-resolver) library. This library is intended for use by any Unity plugin that requires access to Android specific libraries (e.g., AARs) or iOS CocoaPods. It provides Unity plugins the ability to declare dependencies, which are then automatically resolved and copied into your Unity project.  

## Configure Gradle
Using [EDM4U](https://github.com/googlesamples/unity-jar-resolver), you will be able to avoid downloading the Android artifacts into your project. Instead, the artifacts will be added to your gradle file during the compilation. 
To enable this process, follow these steps:  
- Go to: `Player Settings > Publishing Settings > Build`
- [x] `Custom Main Gradle Template` to configure third party dependencies.
#### For Unity 2019.3+:
- [x] `Custom Launcher Gradle Template` to enable MultiDEX.  
You can read more about MuliDex on the [Android Deleveloper page](https://developer.android.com/studio/build/multidex).  
- [x] `Custom Base Gradle Template` to update Gradle plugin with fix support Android 11.  
You can read more about fix Gradle plugin with support Android 11 on the [Android Deleveloper page](https://android-developers.googleblog.com/2020/07/preparing-your-build-for-package-visibility-in-android-11.html).  
- [x] `Custom Gradle Properties Template` to use Jetfier by EDM4U.

![image](https://user-images.githubusercontent.com/22005013/118801877-2afb5e80-b8aa-11eb-8cbf-1a59499c5d5d.png)

## Configure EDM4U
- Go to: `Assets > External Dependency Manager > Android > Settings`  
- [x] `Patch mainTemplate.gradle`  
  The mainTemplate.gradle file will be patched with dependencies managed by the Android Resolver.
- [x] `Use Jetfier`  
  Legacy Android support libraries and references to them from other libraries will be rewritten to use Jetpack using the Jetifier tool.
- [x] `Patch gradleTemplate.properties`  
  For Unity 2019.3 and above, it is recommended to enable Jetfier and AndroidX via gradleTemplate.properties. This has no effect in older versions of Unity.
- Save your changes, by pressing `OK`

In the Unity editor, select `Assets > External Dependency Manager > Android Resolver > Resolve`. The Unity External Dependency Manager library will append dependencies to `mainTemplate.gradle` of your Unity app.

## Enable MultiDEX
At times, including the CAS SDK may cause the 64K limit on methods that can be packaged in an Android dex file to be breached. This can happen if, for example, your app packs a lot of features for your users and includes substantive code to realize this.  
If you would like to enable the MultiDEX support library, you can do so in the `Assets > CleverAdsSolutions > Android Settings` by following these instructions:
- [x] MultiDEX enabled

> You can read more about MultiDex on the [Android Deleveloper page](https://developer.android.com/studio/build/multidex).

## Update Gradle Wrapper
Gradle is a build system that automates a number of build processes and prevents many common build errors.  
The Unity Android build system is based on Gradle, and the Android Gradle plugin adds several features that are specific to building Android apps.   

The CAS Unity plugin automatically determines the optimal Gradle plugin version depending on the selected version of the Gradle Wrapper in `Unity->Preferences->External Tools` menu.  
You have the option to disable automatic `Update Gradle Plugin` in `Assets > CleverAdsSlutions > Android Settings`.

⚠️ In most cases, the Gradle Wrapper does not need to be updated.  

Although the Android Gradle Wrapper is typically updated in lock-step with Unity version, the wrapper can run independent of Unity and be updated separately:
1. Download [Gradle wrapper 6.5.1](https://gradle.org/next-steps/?version=6.5.1&format=bin)
2. Unzip the archive to any location.
3. Go to `Unity->Preferences->External Tools` menu.
4. Deselect option:
   - [ ] Gradle Installed with Unity(recommended)
5. Select a path to a `.../gradle-6.5.1` you have downloaded manually.
6. The CAS Unity plugin will do the rest of the configuration automatically.

## Proguard issue
If the Proguard is active, then you have `NoSuchMethodError` on device. Fix it by following steps:
1. Enable Custom Proguard file in Player Settings window.
2. Add keep line to the file:
```
-keep interface com.cleversolutions.ads.android.CAS$ManagerBuilder { *; }
``` 

***
> **What’s Next?**  
>
> - [Preparing Mediated Networks](Preparing-Mediated-Networks)
> - Make sure you are [Include iOS](Include-iOS) platform as well.
> - [Verify your integration](Verify-Integration)