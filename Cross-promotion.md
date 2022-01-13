> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

Cross promotion is an app marketing strategy in which app developers promote one of their titles on another one of their titles. Cross promoting is especially effective for developers with large portfolios of games as a means to move users across titles and use the opportunity to scale each of their apps. This is most commonly used by hyper-casual publishers who have relatively low retention, and use cross promotion to keep users within their app portfolio.  

Start your cross promotion campaign with CAS [here](https://cleveradssolutions.com).  

CrossPromotion dependency can be installed/removed using `Solutions` section in `Assets > CleverAdsSolutions > Settings` window for each native platform.

![image](https://user-images.githubusercontent.com/22005013/118802420-c68ccf00-b8aa-11eb-9419-a6d4a9c6d79a.png)

### Do not advertise installed apps to the user
For users with Android 10 and below, the application will never be promoted if it is already installed.  

[Android 11 changes](https://developer.android.com/about/versions/11/privacy/package-visibility) how apps can query and interact with other apps that the user has installed on a device.
Using the `<queries>` element, apps can define the set of other packages that they can access. This element helps encourage the principle of least privilege by telling the system which other packages to make visible to your app, and it helps app stores like Google Play assess the privacy and security that your app provides for users.

**:start:** Starting from CAS version 2.6.1 Unity plugin can detect other applications with same CAS version without the `<queries>` description.

**:start:** The CAS Unity plugin will set `<queries>` automatically for active companies at the build time.  
You can check the auto-generated `<queries>` after build in `Assets/Plugins/Android/CASPlugin.androidlib/AndroidManifest.xml` file.  

⚠️ If the companies were not active at the time of building the application, then you need to write all your applications that may be in promotion to the main `Assets/Plugins/Android/AndroidManifest.xml` file.
```xml
<manifest>
  <queries>
      <!-- Specific your apps in promotion: -->
      <package android:name="com.example.app1" />
      <package android:name="com.example.app2" />
  </queries>
  ...
</manifest>
```

***
> **What’s Next?**  
> 
> - Follow [Advanced integration](Advanced-integration) to add more ad partners to your project dependencies.
> - [Verify your integration](Verify-Integration)
> - Please see the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.
> - Initialize SDK via [Script](Initialize-SDK) or [Unity Editor](Manager-Ad-object).