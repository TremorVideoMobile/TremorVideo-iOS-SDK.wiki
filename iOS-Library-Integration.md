Follow the follow steps to Integrate Tremor SDK into your application.

### Step 1: Include the TremorvideoAd.framework
Include the “TremorVideoAd.framework” in the Xcode project and add it to your targets under “Link Binary with Libraries”. Make sure “Framework Search Paths” includes the path to this framework.

### Step 2: Include iOS frameworks
Include these frameworks in the Xcode project:
* Accounts.framework
* AdSupport.framework
* AssetsLibrary.framework
* AudioToolbox.framework
* AVFoundation.framework
* CoreGraphics.framework
* CoreLocation.framework
* CoreMedia.framework
* CoreTelephony.framework
* libz.tbd
* libSystem.tbd
* MapKit.framework
* MediaPlayer.framework
* MessageUI.framework
* QuartzCore.framework
* SystemConfiguration.framework
* Twitter.framework

Note that although these frameworks must be included in the project, they can be set as “optional” to provide compatibility with older iOS versions.

### Step 3: Import the TremorVideo header file
```
    #import <TremorVideoAd/TremorVideoAd.h>
```

### Step 4 Initialization
Initialize Tremor Video with your unique app ID. We recommend calling this in your main application delegate’s `didFinishLaunchingWithOptions`.
``` 
    [TremorVideoAd initWithAppID:@"test"];
```
Pass in targeting and other optional information.
```
    TremorVideoSettings *settings = [TremorVideoAd getSettings]; 
    settings.userGender = GENDER_MALE;
```

### Step 5: Set your delegate
Set your delegate to be notified of ad events any time after calling `initWithAppID`. For more information, see “Delegate Callbacks” below.
```
    [TremorVideoAd setDelegate:YourTremorVideoAdDelegate];
```