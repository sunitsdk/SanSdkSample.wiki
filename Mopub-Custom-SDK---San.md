# Mopub Mediation Custom San SDK

## Step 1.Add the San Custom SDK

open your project and update the app module’s build.gradle to have the following repositories and dependencies:

```
repositories {
    // ... other project repositories
    maven {url "https://dl.bintray.com/sunitsdk/SUnit"}
}
//...

dependencies {
    // ... other project dependencies
    api "com.sunit:mopub-san:3.0.1.8"// San open sdk
}
```

## Step 2.Manage Custom Native Network

**Note**: **"xxx"** needs to be replaced with the Midas ad placement id of your App

| AD Type      | Custom event class                   | Custom event class data                                      |
| ------------ | ------------------------------------ | ------------------------------------------------------------ |
| Native       | com.mopub.nativeads.SanNative        | {"placement_id":"xxx"}              |
| Banner       | com.mopub.mobileads.SanBanner        | {"placement_id":"xxx","banner_size":"banner-320x50"}<br />or<br />{"placement_id":"xxx","banner_size":"banner-300x250"} |
| Interstitial | com.mopub.mobileads.SanInterstitial  | {"placement_id":"xxx”}        |
| Rewarded     | com.mopub.mobileads.SanRewardedVideo | {"placement_id":"xxx”}      |



## Step 3.Native Ad
Don't forget registerAdRenderer

```
SanAdRender sanAdRenderer = new SanAdRender(new SanAdRender.SanViewBinder.Builder(xxx).build());
MoPubNative.registerAdRenderer(sanAdRenderer);
```



## Change Log

### 3.0.1.8(1.27-2021)

