# Mopub Mediation——Custom San SDK

## Step 1.Add the San SDK and Custom SDK

open your project and update the app module’s build.gradle to have the following repositories and dependencies:

```
repositories {
    // ... other project repositories
    maven {url "https://dl.bintray.com/sunitsdk/SUnit"}// // San open sdk
    maven {url "https://dl.bintray.com/sunitsdk/mediation"}// San mediation sdk
}
//...

dependencies {
    // ... other project dependencies
    api "com.sunit:san-sdk:3.0.1.+"// San open sdk
    implementation "com.sunit.mediation:mpub-san:3.0.1.2"// Mopub mediation Custom San SDK
}
```



## Step 2.Manage Custom Native Network

| AD Type      | Custom event class                   | Custom event class data                                      |
| ------------ | ------------------------------------ | ------------------------------------------------------------ |
| Native       | com.mopub.nativeads.SanNative        | {"placement_id":"your san placement of native"}              |
| Banner       | com.mopub.mobileads.SanBanner        | {"placement_id":"your san placement of banner_320x50","banner_size":"banner-320x50"}<br />or<br />{"placement_id":"your san placement of banner_300x250","banner_size":"banner-300x250"} |
| Interstitial | com.mopub.mobileads.SanInterstitial  | {"placement_id":"your san placement of interstitial”}        |
| Rewarded     | com.mopub.mobileads.SanRewardedVideo | {"placement_id":"your san placement of rewarded video”}      |



## Step 3.Native Ad
Don't forget registerAdRenderer

```
SanAdRender sanAdRenderer = new SanAdRender(new SanAdRender.SanViewBinder.Builder(xxx).build());
MoPubNative.registerAdRenderer(sanAdRenderer);
```



## Change Log

### 3.0.1.1(1.27-2021)

