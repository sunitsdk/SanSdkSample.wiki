# Mopub Mediation Custom San SDK

## Step 1.Add the San Custom SDK
### 1. Download the [sunit-sdk.zip](https://github.com/sunitsdk/SanSdkSample/blob/master/sunit-sdk.zip). Create a sunit_sdk folder in your project's top-level directory, and place the entire contents of the zip in that folder. Your directory structure should look like <project_root_dir>/sunit_sdk/com/sunit/...., can refrence [SanSdkSample](https://github.com/sunitsdk/SanSdkSample/tree/master/sunit-sdk)
### 2. Open your app's project level b``uild.gradle file.
```
allprojects {
    repositories {
        maven {
            url "${project.rootDir}/sunit_sdk"
        }
        google()
        jcenter()

    }
}
```

### 3. Reference it as a dependency in your app-level build.gradle file: Open the app-level build.gradle file and add the line in bold below to the dependencies section.

```
//San open sdk
implementation "com.sunit:mopub-san:3.1.0.3"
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
### 3.1.0.3(5.21-2021)
    opt permission checker

### 3.1.0.2(5.11-2021)

### 3.0.1.8(1.27-2021)

