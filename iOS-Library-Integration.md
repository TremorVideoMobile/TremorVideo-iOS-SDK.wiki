Follow the follow steps to Integrate Tremor SDK into your application.

### Step 1: Include the framework 333
Include the “TremorVideoAd.framework” in the Xcode project and add it to your targets under “Link Binary with Libraries”. Make sure “Framework Search Paths” includes the path to this framework.

### Step 2: Include frameworks ###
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

### Step 3: Import the TremorVideo header file. ### 
```
    #import <TremorVideoAd/TremorVideoAd.h>
```