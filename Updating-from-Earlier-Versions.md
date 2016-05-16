# Updating your SDK to v3.12.x from earlier version
## Upgrading to SDK 3.12.x from SDK 3.10.x and 3.11.x
In SDK 3.11 below, Tremor iOS SDK was provided as a static library. In SDK v3.12.0, Tremor Video’s SDK is provided as a framework. Here are two steps for you the upgrade to SDK 3.12.x to use the new framework.

1. Remove the static libary libTremorVideoAd.a and header file TremorVideoAd.h
2. Include the “TremorVideoAd.framework” in the Xcode project and add it to your targets under “Link Binary with Libraries”. Make sure “Framework Search Paths” includes the path to this framework.

## Additional Steps for upgrading from earlier SDK (v3.9.1 and below)
Replace the TremorVideo folder in your existing project with the TremorVideo framework included in the Tremor Video 3.12 SDK. Most of previous API functions are preserved. However, if you’re upgrading from v3.9.1 or below, the following code changes are required:

- Remove the call ```[TremorVideoAd start];```
- Every time you want to show an ad:
  - Fetch an ad by calling ```[TremorVideoAd loadAd]```;
  - Call```[TremorVideoAd showAd];``` to show a video ad

From SDK v3.10, the application should call ```loadAd``` to make an ad request, then ```showAd``` to display and ad. After an ad is displayed, another ```loadAd``` needs to be called in order to show the next ad. Because there is an expiration time for each ad, we recommend you call showAd shortly after the ad is ready. Implement ```TremorVideoAdDelegate```’s adReady callback to be notified when an ad is ready.