## Build for Android 12
Apps targeting SDK 31 require Gradle Wrapper 6.1.1 or later.  
See compatibility between Gradle version and Unity version in table on [Unity Manual page](https://docs.unity3d.com/Manual/android-gradle-overview.html).  
If you are using Unity version with Gradle Wrapper version lower than 6.1.1 then need [Update Gradle Wrapper](Include-Android#update-gradle-wrapper) manually.

## Update AndroidManifest for Android 12
If your app targets Android 12, then you must explicitly declare the `android:exported` attribute. For all changes in Android 12, see [Behavior changes in Android 12](https://developer.android.com/about/versions/12/behavior-changes-12#exported)  
Add the `android:exported="true"` attribute to the `<activity>` tag to `Assets/Plugins/Android/AndroidManifest.xml`:
```xml
<application>
  <activity android:name="com.unity3d.player.UnityPlayerActivity"
            android:theme="@style/UnityThemeSelector"
            android:exported="true">
    <intent-filter>
      <action android:name="android.intent.action.MAIN" />
       <category android:name="android.intent.category.LAUNCHER" />
     </intent-filter>
     <meta-data android:name="unityplayer.UnityActivity" android:value="true" />
   </activity>
</application>
```

## Android Build Tools 31.0.0 issue
> Unity 2020.3.19f or newer uses SDK Build Tools 30.0.2 by default.  

When building Unity project with Android SDK Build Tools version 31.0.0, you may encounter the following error:
```
Could not determine the dependencies of task ':launcher:compileDebugJavaWithJavac'.
> Installed Build Tools revision 31.0.0 is corrupted. Remove and install again using the SDK Manager.
> Configure project :launcher
WARNING: The option 'android.enableR8' is deprecated and should not be used anymore.
It will be removed in a future version of the Android Gradle plugin, and will no longer allow you to disable R8.
Build-tool 31.0.0 is missing DX at <android-sdk-path>/sdk/build-tools/31.0.0/dx
File ~/.android/repositories.cfg could not be loaded.
Build-tool 31.0.0 is missing DX at <android-sdk-path>/sdk/build-tools/31.0.0/dx
```
This is caused by an incompatibility between Android Build Tools version 31.0.0 and the Unity build system. As of Android Build Tools version 31.0.0, [DX has been removed in favor of D8](https://android-developers.googleblog.com/2020/02/the-path-to-dx-deprecation.html), leading to breakage in Unity builds for Android.  

To solve the issue use Build-Tools version 30.0.2 by doing one of the following.
- Open SDK Manager and remove all versions of `Android SDK Build-Tools 30.0.3` and higher.
- OR Set `buildToolsVersion '30.0.2'` in `mainTemplate.gradle` and (If Unity 2019.3+) `launcherTemplate.gradle` files. 