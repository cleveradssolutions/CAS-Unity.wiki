CleverAdsSolutions enables you to access detailed information for each impression through the impressions callback APIs. The information includes, for example, which demand source served the ad, the expected or exact revenue associated with it. In addition, it contains granular details to allow you to analyze and, ultimately, optimize user acquisition strategies. 

### Measure ad revenue
Measuring your revenue sources helps you understand the lifetime value of your users and grow your app business.  
Started from CAS 2.8.0 SDK have feature to automatic measurement of ad revenue. 
You can contact support to link your CAS app to Google Analytics.  
The Firebase SDK for Google Analytics automatically logs the [ad_impression](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Event#public-static-final-string-ad_impression) event whenever your users see an ad impression. The alternative event name can be `CAS_Impression`.

### Glossary Table
| Property Name | Type | Description | Examples |
|---|---|---|---|
|type|AdType|The Placement Type for the impression.|AdType.Banner|
|network|AdNetwork|Demand Source name is the name of the mediation-side entity that purchased the impression.|AdNetwork.Vungle|
|cpm|double|The Cost Per Mille estimated impressions of the ad in USD. The value accuracy is returned in the priceAccuracy property.|1.55|
|priceAccuracy|PriceAccuracy|Accuracy of the CPM value. May return one of the following: <br>- Floor as minimum eCPMs;<br>- Bid is the exact and committed value per 1000 impressions;<br>- Undisclosed - When the demand source does not agree to disclose the payout of every impression.|PriceAccuracy.Floor|
|creativeIdentifier|string|The creative id tied to the ad, if any. May be null.<br>You can report creative issues to our Ad review team using this id.|Any identifier string|
|identifier|string|Internal demand source name in CAS database|"Vungle_11"|

### Example
The example below showcases how you can access these data on an Interstitial integration.  
(The integration for Rewarded and Banners is similar)
```csharp
manager.OnInterstitialAdOpening += ( metadata ) =>
{
    if (metadata.priceAccuracy == PriceAccuracy.Undisclosed)
    {
        Debug.Log( "Begin impression " + metadata.type + " ads with undisclosed cost from " + metadata.network );
    }
    else
    {
        string accuracy = metadata.priceAccuracy == PriceAccuracy.Floor ? "a floor" : "an average";
        Debug.Log( "Begin impression " + metadata.type + " ads with " + accuracy + 
                   " cost of " + metadata.cpm + " CPM from " + metadata.network );
    }
};
```