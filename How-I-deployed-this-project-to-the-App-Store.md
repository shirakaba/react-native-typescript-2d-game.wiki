# References

With reference to the following instructions from the Expo documentation:

* [Building Standalone Apps](https://docs.expo.io/versions/v26.0.0/distribution/building-standalone-apps)

* [Deploying to App Stores](https://docs.expo.io/versions/v26.0.0/distribution/app-stores)

## Building Standalone apps (summary)

First I followed these steps:

* Ensure you have `exp` installed, via `npm install -g exp` or `yarn global add exp`.

* Set up your `app.json` as specified in Building Standalone Apps [step 2](https://docs.expo.io/versions/v26.0.0/distribution/building-standalone-apps); or reference [my own](https://github.com/shirakaba/react-native-typescript-2d-game/blob/master/app.json).

* Begin a build of the project's `.ipa` file via `exp build:ios`. This will fully establish the App on the Apple Developer portal for you.

* Download it from the link they send to you.

* Upload the App to iTunes connect via the [Application Loader](https://stackoverflow.com/a/8094349/5951226).

* Go to iTunes Connect and create a new app. Expo's generated id should be available to select.

## Deploying to App Stores (summary)

Next, I just followed the [iOS-specific guidelines](https://docs.expo.io/versions/v26.0.0/distribution/app-stores#ios-specific-guidelines) section in Deploying to App Stores:

> * All apps in the iTunes Store must abide by the [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).
> * Apple will ask you whether your app uses the IDFA. Because Expo depends on Segment Analytics, the answer is yes, and you'll need to check a couple boxes on the Apple submission form. See [Segment's Guide](https://segment.com/docs/sources/mobile/ios/quickstart/#step-5-submitting-to-the-app-store) for which specific boxes to fill in.

Good luck!