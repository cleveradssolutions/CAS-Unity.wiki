
> [!NOTE]  
> Please note that the new CAS 4.0.0-beta1 version is available as an early release and may have issues.

## Integration

Add package from git URL
```
https://github.com/cleveradssolutions/CAS-Unity.git#4.0.0-beta1
```

Or import `CleverAdsSolutions.unitypackage` from releases.

## Changes beta1
- `AdError` is now a struct instead of an enum, and its message field provides more detailed error information. There can be multiple detailed messages for a single error code. New errors have been added: AdError.Timeout and AdError.NotInitialized.
- A new method `IMediationManager.DisposeAd(AdType)` has been introduced for freeing up memory from loaded ads. After calling this method, use `IMediationManager.LoadAd(AdType)` to reload ads or to continue automatic ad loading.
- `AdType.AppOpen` can now be disabled like other formats. It is disabled by default, so make sure to enable it if you plan to use it.