> :zap: Before you start  
> Make sure you have correctly [Include Android](Include-Android).

- [AndroidManifest template](#androidmanifest-template)
- [Optional permissions](#optional-permissions)
- [Included permissions in SDK](#included-permissions-in-sdk)
***

## AndroidManifest template
If you do not find the manifest file [Plugins/Android/AndroidManifest.xml](https://github.com/cleveradssolutions/CAS-Unity-Sample/blob/master/Assets/Plugins/Android/AndroidManifest.xml), you can take it from the example.  
Or Unity 2019.3+ makes it possible to activate in `Player Settings > Publishing Settings > Build > Custom Main Manifest` checkmark.  

## Optional permissions
Add the optional permissions to your `Assets/Plugins/Android/AndroidManifest.xml` file inside the `<manifest>` tag but outside the `<application>` tag.  
`VIBRATE` permission is used for certain ads that vibrate during play. This is a normal level permission, so this permission just needs to be defined in the manifest to enable this ad feature.
```xml
<manifest>
 <uses-permission android:name="android.permission.VIBRATE" />
</manifest>
```
`ACCESS_COARSE_LOCATION` or `ACCESS_FINE_LOCATION` permissions is not a mandatory permission, however, including it will enable accurate ad targeting.
```xml
<manifest>
 <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
 <!-- OR -->
 <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
</manifest>
```
`WRITE_EXTERNAL_STORAGE` permission is used for certain ads that allow the user to save a screenshot to their phone. 
Note that with this permission on devices running Android 6.0 (API 23) or higher, this permission must be requested from the user. 
See [Requesting Permissions](https://developer.android.com/training/permissions/requesting) for more details. 
```xml
<manifest>
 <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
</manifest>
```
### Included permissions in SDK
Sometimes permissions are included in the partner SDK’s internal AndroidManifest.  
To remove a specific embedded permission (for example, ACCESS_COARSE_LOCATION), add the following tag to your top level AndroidManifest during integration:
```xml
<manifest>
  <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" tools:node="remove" />
  <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" tools:node="remove"/>
</manifest>
```

***
> **What’s Next?**  
>
> - [Preparing Mediated Networks](Preparing-Mediated-Networks)
> - Make sure you are [Include iOS](Include-iOS) platform as well.
> - [Verify your integration](Verify-Integration)