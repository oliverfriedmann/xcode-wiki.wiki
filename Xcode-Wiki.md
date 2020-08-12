# Compile Errors

* `xcode-select: error: tool 'xcodebuild' requires Xcode, but active developer directory '/Library/Developer/CommandLineTools' is a command line tools instance`: `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer`


* `XXX has conflicting provisioning settings. XXX is automatically signed for development, but a conflicting code signing identity iPhone Distribution has been manually specified. Set the code signing identity value to "iPhone Developer" in the build settings editor, or switch to manual signing in the project editor.`

  **Solution**

  - Uncheck automatic signing
  - Check automatic signing
  - Select your signing profile
  - Recompile


* Push Notification Entitlements

  **Solution**

  Make sure to edit `platforms/ios/XXX/Entitlements-Release.plist` and add `<key>aps-environment</key><string>production</string>`.

  Also make sure that is checked under `Capabilities`.


* `System content for IBCocoaTouchFramework-XXX scaleFactor=2x'. These intermediate objects were non-nil`.
  
  **Solution**

  Execute `sudo killall -9 com.apple.CoreSimulator.CoreSimulatorService` on console while Xcode is running and re-compile.

  **Source**

  https://stackoverflow.com/a/57156005/1411040

  
* `No accounts with iTunes Connect access have been found for the team.`
  
  **Solution**

  Restart Xcode and try again.



# Cordova Errors


* Issue with installing `onesignal-cordova-plugin`.

  **Solution**

  Run `sudo gem install cocoapods` and `pod repo update`.


* Issue with compiling `cordova-plugin-qrscanner` and `UIApplication.openSettingsURLString`.

  **Solution**

  Replace `UIApplication.openSettingsURLString` with `UIApplicationOpenSettingsURLString` in code.


* Cordova build fails with `Cannot read property 'toLowerCase' of undefined`.

  **Solution**

  Replace the `availableDevices` function in `platforms/ios/cordova/lib/list-emulator-build-targets`
  with the following:
  ```
  var availableDevices = Object.keys(devices).reduce(function (availAcc, deviceCategory) {
    var availableDevicesInCategory = devices[deviceCategory];
    availableDevicesInCategory.forEach(function (device) {
        if (device && device.name === deviceType.name.replace(/\-inch/g, ' inch') && device.isAvailable == true) {
            availAcc.push(device);
        }
    });
    return availAcc;
  }, []);
  ```


* Xcode linking fails because particular symbols are not found for architecture, e.g. for arm64.

  **Solution**

  Add (if not already existing) `libc++.tbd`, `libz.tbd`, `Security.framework` and `SystemConfiguration.framework` to `Frameworks, Libraries, and Embedded Content`.



* Not finding symbols `FBSDKShareOpenGraphObject`.

  **Solution**

  Just comment out the paragraph using it. Not important.


* iOS Submission error with Sentry plugin because of unsupported architectures.

  **Solution**

  Go to `Build Phases` and add the two scripts from: https://docs.sentry.io/platforms/javascript/cordova/#installation


* Setup of `onesignal-cordova-plugin`.

  **Solution**

  1. Select File > New > Target...
  2. Select Notification Service Extension then press Next.
  3. Enter the product name as OneSignalNotificationServiceExtension and press Finish.
  4. Press Cancel on the Activate scheme prompt.
  5. Select the new OneSignalNotificationServiceExtension Target, select "Build Settings" then search for Code Signing Entitlements.
  6. Delete both Debug and Release entries so they are blank.
  7. Select Build Phases and expanded the"Link Binary With Libraries" section.
  8. Press the + and add SystemConfiguration.framework and UIKit.framework.
  9. Press the + and click Add Other...
  10. Navigate to Pods > OneSignalSDK > Framework > Select OneSignal.framework and press Open


# Apply Pay

- Use Xcode to enable the Apple Pay capability and create a merchant identifier.
- In Certificates, Identifiers & Profiles, select Identifiers from the sidebar.
  Under Identifiers, select Merchant IDs using the filter in the top-right.
  Select your merchant identifier.
  Under Apple Pay Payment Processing Certificate, click Create Certificate.
- Keychain Access
  Ensure you are in the "Certificates" section and you select "Apple Worldwide Developer Relations Certification Authority" before requesting a certificate.
  Keychain Access > Certificate Assistant > Request a Certificate from a Certificate Authority.
  In the Certificate Assistant dialog, enter an email address in the User Email Address field.
  In the Common Name field, enter a name for the key (for example, Gita Kumar Dev Key).
  Leave the CA Email Address field empty.
  Select let me specify key pair information.
  Select EEC + Key Size 256.
  Save to disk.
- Click Choose File.
- Download Certificate.
- Import to KeyChain.


# Certificate Generation

- Identifiers: App IDs
	- Create App
	- Push Notifications
	- Also Certificate for Development APN
- Certificates:All
	- Add iOS Certificate
	- Production: App Store
	- Import to KeyChain
- Certificates:All
	- Add Apple Push Certificate
	- Select $APP_ID
	- Import to KeyChain
- Provisioning Profiles:All
	- Add Provisioning Profile
	- Distribution: App Store
	- Select $APP_ID
	- Select iOS Distribution
	- Remove old profiles in `~/Library/MobileDevice/Provisioning Profiles`
	- Import to Xcode


# Cordova Compile + Submit Flow

- Disable automatic signing
- Enable automatic signing
- Select your signing profile
- Set deployment target to iPhone only
- Set Generic iOS Device
- Set File, Workspace Settings, Legacy Build System
- Capabilities, Push Notifications
- Archive
- Upload

- AppStore Connect, My Apps, XXX, Testflight, Provide Export Compliance, ..., 

# Apple Pay
- Import Merchant ID Certificate to KeyChain
- Export from KeyChain to .p12 file (if not possible, you might be missing the private key or your not selecting the correct category in KeyChain)
- Run:
```
openssl pkcs12 -in ApplePayMerchantIdentity_and_privatekey.p12 -out ApplePay.key.pem -nocerts -nodes
openssl pkcs12 -in ApplePayMerchantIdentity_and_privatekey.p12 -out ApplePay.crt.pem -clcerts -nokeys
```
