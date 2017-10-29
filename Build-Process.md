## TestFlight
### Prerequisites
- [iTunes Connect for `[App]`](#)
  - [Adding users](https://itunesconnect.apple.com/WebObjects/iTunesConnect.woa/ra/ng/users_roles)
- [Certs for `live.[org].[app]`](https://developer.apple.com/account/ios/certificate/)
- [Provisioning profile for `live.[org].[app]`](https://developer.apple.com/account/ios/profile/)
-[]()
- [Device UUIDs for `live.[org].[App]`](https://developer.apple.com/account/ios/device/)
- [Maintaining Certificates](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/MaintainingCertificates/MaintainingCertificates.html)
- [What Developers Should Know About Apple’s TestFlight](http://www.neglectedpotential.com/2014/06/testflight/)
- [Coming soon...**Fastlane**](https://fastlane.tools/)

### Step 1: Compile the project

#### For `Test` build

```
$ npm run build:dev
```

#### For `Production` build

```
$ npm run build
```

This will compile the project and copy the assets and setup connections for the correct environment.

### Step 2: Build the iOS project

```
$ ionic build ios
```

This takes the ionic project and builds it into an Xcode project located in `$PROJECT_ROOT/platforms/ios`

### Step 3: Launch the project in Xcode

Open Xcode and open the `[App].xcodeproj` found in the iOS output directory above.

### Step 4: Set up configs

In the Xcode project, you need to make sure the correct configurations are set. These are as follows:

- Version
- Team (Should be set to `Canso Inc.`)
- Bundle ID (should be set to `live.[org].[App]`)
- Provisioning Profile (should be set to [`[App] App Store Distribution`](https://developer.apple.com/services-account/QH65B2/account/ios/profile/downloadProfileContent?teamId=[ID])
- Code Signing Identity (Should be set to `iPhone Distribution: [Developer Name]`)

The AdHoc prov profile includes all the UDID's of everyones phones on the team this allows the app to be installed outside the AppStore for those devices.

> Test devices are now managed using email addresses, rather than UDIDs

### Step 5: Archive the project

Select `Generic iOS Device` from the build target list. Then in the `Product` menu select the archive option.

When this has finished building and archiving the app, it should present the Archives within the Organiser. You will also see that the Fabric plugin is asking of you would like to Ignore or Distribute.

### Step 6: Distribute via TestFlight

Follow through the iTunes Connect TestFlight screen to distribute the app. This is pretty straight forward, select the users you want to test the app, fill in the release notes and then upload.

### Step 7: Notify via slack

Lets the peeps know the app has been pushed by sending an `@channel` message with the same release notes that you wrote in the Fabric plugin. This is so that everyone is clear on what was pushed.

### Step 8: Move the tickets

Move the tickets from the `Dev Done` column to the `Ready for testing` for all the changes that were included in the build