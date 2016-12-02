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

### Flash Builder
Include the ANE file for the native extension in your library path. Then you can use Flash Builder to compile your ActionScript code. Do the following steps, which use Flash Builder 4.5:

1. Change the filename extension of the ANE file from .ane to .swc. This step is necessary so that Flash Builder can find the file.
2. Select Project > Properties on your Flash Builder project.
3. Select the Flex Build Path in the Properties dialog box.
4. In the Library Path tab, select Add SWC....
5. Browse to the SWC file and select Open.
6. Select OK in the Add SWC... dialog box.
7. The ANE file now appears in the Library Path tab in the Properties dialog box.
8. Expand the SWC file entry. Double-click Link Type to open the Library Path Item Options dialog box.
9. In the Library Path Item Options dialog box, change the Link Type to External.

Now you can compile your application using, for example, Project > Build Project.

### Flash Professional

1. Change the filename extension of the ANE file from .ane to .swc. This step is necessary so that Flash Professional can find the file.
2. Select File > ActionScript Settings on your FLA file.
3. Select the Library Path tab in the Advanced ActionScript 3.0 Settings dialog box.
4. Select the Browse To SWC File button.
5. Browse to the SWC file and select Open. 
6. The SWC file now appears in the Library Path tab in the Advanced ActionScript 3.0 Settings dialog box
7. With the SWC file selected, select the button Select Linkage Options For A Library.
8. In the Library Path Item Options dialog box, change the Link Type to External. 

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