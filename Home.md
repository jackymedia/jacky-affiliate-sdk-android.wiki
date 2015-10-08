Welcome to the jacky-affiliate-sdk-android wiki!

# Getting Started
## Table of Contents
* [Install the SDK](#install-the-sdk)
* [Integrate into your project](#integrate)
* [Test mode](#test-mode)
* [Loading interstitials](#loading-interstitials)
* [Showing interstitials](#showing-interstitials)
* [Customizing interstitial appearance](#customizing-interstitial-appearance)
* [Loading overlay](#loading-overlay)
* [Showing overlay](#showing-overlay)
* [Loading banner](#loading-banner)
* [further information](#further-information)

## Install the SDK
### Manual

### Step 1: Download
Download the latest [SDK archive ZIP](https://github.com/jackymedia/jacky-affiliate-sdk-android/archive/2.0.0.zip) and unzip it to an arbitrary location.

### Step 2: Add Jacky Affiliate AAR to project
Open the folder that was unzipped and drag and drop the ```jackyaffiliatesdk.aar``` into the ```libs``` directory of your project.
![Affiliate AAR](wiki/images/affiliate_aar_drag_drop.png)


## Integrate
### Add dependencies setting

```
repositories {
    flatDir {
        dirs 'libs'
    }
}

dependencies {
    compile 'com.android.support:appcompat-v7:22.2.0'
    compile 'com.google.android.gms:play-services-ads:7.8.0'
    compile(name:'jackyaffiliatesdk-2.0.0', ext:'aar')
}
```

## Add permission settings
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

### Modify proguard.cfg (if your app has proguard enabled.)
```
-dontwarn com.jackymedia.affiliate.**

-keep class com.jackymedia.affiliate.** { *; }
-keep interface com.jackymedia.affiliate.** { *; }
```

## Test mode
To make initial testing easier for you, we provide a test mode, which allows you to test all features of the SDK without further configuration in the Jacky Affiliate Dashboard. When test mode is active, the SDK shows only demo ads.

You can toggle test mode via the ```setTestModeEnabled``` method on ```AffiliateManager```

```java
// TestMode
AffiliateManager.getInstance().setTestModeEnabled(true);
```
By default, test mode is **disabled**.

**Please note:** Even with test mode enabled, you still need a Jacky affiliate account and call ```AffiliateManager.initialize()``` with your API key and API secret!

## Loading interstitials
To ensure a good user experience, we require you to always preload advertisements before showing them. This way, your users won't see any loading delay after you decide that it's a good time to show an interstitial.

When you foresee that you might want to show an interstitial in the near future, trigger preloading via the ```AffiliateManager.preloadInterstitial()``` method:
```java
AffiliateManager.getInstance().preloadInterstitial(new PreloadEventListener() {
    @Override
    public void onPreloaded() {
        // everything went fine
    }

    @Override
    public void onError(JackyException e) {
        // there was some issue
    }
});
```
The (optional) completion block will be called if preloading has either succeeded, or if an error has occurred. Alternatively, you can always check if there is a preloaded interstitial available via the hasPreloadedInterstitial method:
```java
if (AffiliateManager.getInstance().hasPreloadedInterstitial()) {
    // do something (e.g. show the interstitial)
}
```

#### Important:
To not cause unnecessary (mobile) traffic for your users, you should only preload an interstitial if you know that you will show it shortly after! Moreover, **preloaded interstitials will expire** after some time (the exact time should be considered an implementation detail, but expect "a few minutes").

Also, please note that you can only have one cached interstitial at a time. Calling ```preloadInterstitialWith()``` if there already is a preloaded interstitial won't have any effect.

## Showing interstitials
Once you have successfully preloaded an interstitial, you can show that interstitial in your app whenever you want. Showing an interstitial is a synchronous operation. In the most simple case, this is as easy as:
```java
try {
    AffiliateManager.getInstance().showInterstitial(mFragmentManager, interstitialAppearance, advertisementAnimation);
} catch (NoAdvertisementPreloadedException e) {
    // You have no preloaded interstitial.
}
```
This will show a fullscreen interstitial with the default style:
![interstitial default appearance](wiki/images/interstitial_default.png)

## Customizing interstitial appearance
If you want, you can customize certain aspects of the interstitial appearance, like the border color, border width, close button color and the kind of animation used when presenting/dismissing the interstitial. Interstitial appearances are represented by instances of ```InterstitialAppearance``` and can be used as a method argument of ```AffiliateManager.showInterstitial()```.

```java
// Appearance
InterstitialAppearance interstitialAppearance = new InterstitialAppearance();
interstitialAppearance.borderWidth = 12;
interstitialAppearance.borderColor = Color.RED;
interstitialAppearance.closeButtonCircleFillColor = Color.BLACK;
interstitialAppearance.closeButtonCrossColor = Color.RED;

// Animation
AdvertisementAnimation advertisementAnimation = AdvertisementAnimation.SLIDE_LEFT;
try {
    AffiliateManager.getInstance().showInterstitial(mFragmentManager, interstitialAppearance, advertisementAnimation);
} catch (NoAdvertisementPreloadedException e) {
    // You have no preloaded interstitial.
}
```
![interstitial custom appearance](wiki/images/interstitial_custom.png)

**Important: Please use custom appearances carefully. They are meant to improve the visual integration of interstitials into your app design, rather than to excessively style them.**

## Loading overlay
The same as interstitial, you can also show overlay advertisement.

```java
// Overlay
AffiliateManager.getInstance().preloadOverlay(new PreloadEventListener() {
    @Override
    public void onPreloaded() {
        // everything went fine
    }

    @Override
    public void onError(JackyException e) {
        // there was some issue
    }
});
```
## Showing overlay
```java
AdvertisementAnimation advertisementAnimation = AdvertisementAnimation.SLIDE_RIGHT;
try {
    AffiliateManager.getInstance().showOverlay(activity, advertisementAnimation);
} catch (NoAdvertisementPreloadedException e) {
    // You have no overlay advertisement.
}
```

This will show an overlay.

![interstitial custom appearance](wiki/images/overlay.png)

## Loading banner
You can show banner by using ```BannerLayout```.
```xml
<com.jackymedia.affiliate.views.BannerLayout
    android:id="@+id/bottom_banner_layout"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_alignParentBottom="true" />
```

```java
BannerLayout bannerLayout = (BannerLayout) findViewById(R.id.banner_layout);
AffiliateManager.getInstance().preloadBanner(bannerLayout, new PreloadEventListener() {
    @Override
    public void onPreloaded() {
        // everything went fine
    }

    @Override
    public void onError(JackyException e) {
        // there was some issue
    }
});
```

This will show a banner.

![interstitial custom appearance](wiki/images/banner.png)

## Further information
we also have a **[full API reference](http://jackymedia.github.io/jacky-affiliate-sdk-android)**.