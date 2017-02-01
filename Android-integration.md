Add missing to your AndroidManifest.xml:
-----------------------
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

<!--for MRAID store picture-->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<!--for MRAID store picture end-->

<uses-feature
    android:name="android.hardware.location"
    android:required="false" />
<uses-feature
    android:name="android.hardware.location.gps"
    android:required="false" />

<!--override facebook min sdk version 11 to our min sdk version-->
<uses-sdk tools:overrideLibrary="com.facebook.ads" />

<application>
    <activity
        android:name="com.flymob.sdk.common.ads.interstitial.activity.FlyMobActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
    <!--MRAID video-->
    <activity
        android:name="com.flymob.sdk.common.ads.interstitial.activity.FlyMobVideoActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
    <!--MRAID video end-->
    <service
        android:name="com.flymob.sdk.common.server.FlyMobService"
        android:exported="false" />
    <meta-data
        android:name="com.google.android.gms.version"
        android:value="8487000" />

    <!--AdMob-->
    <activity
        android:name="com.google.android.gms.ads.AdActivity"
        android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
        android:theme="@android:style/Theme.Translucent" />
    <!--AdMob end-->

    <!--Facebook-->
    <activity
        android:name="com.facebook.ads.InterstitialAdActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
    <!--Facebook end-->

    <!--AppLovin-->
    <activity android:name="com.applovin.adview.AppLovinInterstitialActivity" />
    <activity android:name="com.applovin.adview.AppLovinConfirmationActivity" />
    <!--AppLovin end-->

    <!--UnityAds-->
    <activity
        android:name="com.unity3d.ads.adunit.AdUnitActivity"
        android:configChanges="fontScale|keyboard|keyboardHidden|locale|mnc|mcc|navigation|orientation|screenLayout|screenSize|smallestScreenSize|uiMode|touchscreen"
        android:hardwareAccelerated="true"
        android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />
    <activity
        android:name="com.unity3d.ads.adunit.AdUnitSoftwareActivity"
        android:configChanges="fontScale|keyboard|keyboardHidden|locale|mnc|mcc|navigation|orientation|screenLayout|screenSize|smallestScreenSize|uiMode|touchscreen"
        android:hardwareAccelerated="false"
        android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />
    <!--UnityAds end-->

    <!--Adcolony-->

    <activity
        android:name="com.adcolony.sdk.AdColonyInterstitialActivity"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:hardwareAccelerated="true" />

    <activity
        android:name="com.adcolony.sdk.AdColonyAdViewActivity"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:hardwareAccelerated="true" />
    <!--Adcolony end-->

    <!--Vungle-->
    <activity
        android:name="com.vungle.publisher.VideoFullScreenAdActivity"

        android:configChanges="keyboardHidden|orientation|screenSize"

        android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />

    <activity
        android:name="com.vungle.publisher.MraidFullScreenAdActivity"

        android:configChanges="keyboardHidden|orientation|screenSize"

        android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />

    <!--Vungle end-->
</application>
```