Getting started
====

Adobe Air extension for FlyMob SDK.  
Supports Android and iOS platforms.

Requirements and Dependencies
-----------------------
* iOS 8.0 and up
* Android 2.3.1 (API Version 9) and up 

Integration
-----------------------
FlyMob SDK distributed as a compiled *.ane binary. 
* [Android integration](https://github.com/Flymob/AdobeAirExtension/wiki/Android-integration)

Interstitial
-----------------------

To display interstitial ad first of all you should initialize FlyMob SDK with following method:
```actionscript
FlyMobANE.getInstance().interstitialInitialize(605778);
``` 

Use `FlyMobANE.getInstance().interstitialLoad()` method to load interstitial ad and `FlyMobANE.getInstance().interstitialShow()` to show it. You could check if your ad was successfully loaded with the following method `FlyMobANE.getInstance().interstitialIsReady():Boolean`.

Also extension provides several ad lifecycle callbacks:
* interstitialDidLoadAd
* interstitialDidFailToLoadAd
* interstitialDidShow
* interstitialDidClick
* interstitialDidClose
* interstitialDidExpire


For example:
```actionscript
FlyMobANE.getInstance().addEventListener("interstitialDidLoadAd", callback);
```

Note that interstitial ad should be fully loaded before showing. 

Rewarded Video
-----------------------

Initialize FlyMob SDK with following method:
```actionscript
FlyMobANE.getInstance().rewardedVideoInitialize(759265);
``` 

Use `FlyMobANE.getInstance().rewardedVideoLoad()` method to load rewarded video and `FlyMobANE.getInstance().rewardedVideoShow()` to show it. You could check if your ad was successfully loaded with the following method `FlyMobANE.getInstance().rewardedVideoIsReady():Boolean`.

Also extension provides several ad lifecycle callbacks:
* rewardedVideoDidLoadAd
* rewardedVideoDidFailToLoadAd
* rewardedVideoDidShow
* rewardedVideoDidComplete
* rewardedVideoDidStart
* rewardedVideoDidClose
* rewardedVideoDidExpire


For example:
```actionscript
FlyMobANE.getInstance().addEventListener("rewardedVideoDidLoadAd", callback);
```

Note that rewarded video should be fully loaded before showing. 