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

### Step 5: Set your delegate
Set your delegate to be notified of ad events any time after calling `initWithAppID`. For more information, see “Delegate Callbacks” below.
```
    [TremorVideoAd setDelegate:YourTremorVideoAdDelegate];
```

### Step 6: Fetching the ad
Fetch a video ad by calling
```
    [TremorVideoAd loadAd];
```

### Step 7: Check if an Ad is ready to be shown
Implement the `TremorVideoAdDelegate’s` adReady callback to be notified when an ad succeeded in loading. Additionally, you can call `[TremorVideoAd isAdReady]` to check if an ad is ready to be shown.
```
    - (void)adReady:(BOOL)success { 
      if (success){
        NSLog(@"Tremor Ad is ready"); 
      } else {
        NSLog(@"Tremor Ad did not load. Try again."); 
      }
   }
```

### Step 8: Show the ad
When your application is ready to show the ad, call showAd with the ad’s parent View Controller. 
```
    [TremorVideoAd showAd:self];
```

### Optional Steps:
**Delegate Callbacks**

If your application would like to be notified of ad status, loading, start or completion, you can implement the TremorVideoAd delegate. For example:
```
    @interface TremorVideoSampleViewController : UIViewController <TremorVideoAdDelegate>
```
Set the delegate:
```
    [TremorVideoAd setDelegate:self];
```
Then, implement the optional callbacks method.
```
    - (void)adReady:(BOOL)success { 
      if (success){
        NSLog(@"Tremor Ad is ready"); 
      } else {
        NSLog(@"Tremor Ad did not load. Try again."); 
      }
    }

    - (void)adStart {
      NSLog(@"Tremor Ad Started");
    }

    - (void)adComplete:(BOOL)success responseCode:(NSInteger)responseCode { 
      if (success) {
        NSLog(@"Tremor Ad shown successfully"); }
      else {
        if (responseCode == kTremorResponseCodeNoAd) {
          NSLog(@"Tremor Ad failed to show: No Ads available"); }
        else {
          NSLog(@"Tremor Ad failed to show: Error occurred");
        } 
      }
    }
```
**Pass in targeting and other optional information**
```
    TremorVideoSettings *settings = [TremorVideoAd getSettings]; 
    settings.userGender = GENDER_MALE;
```