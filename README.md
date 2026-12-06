# JAI FINGER FX

A full-screen Android fingerprint-themed visual interface with animated fingerprint contours, a moving laser scan line, four colour themes, and real Android biometric authentication.

## Requirements
- Android Studio (current stable recommended)
- JDK 17 (Android Studio's bundled JDK is suitable)
- Internet connection on first Gradle sync
- Android phone with a fingerprint enrolled for the system authentication test

## Open and build
1. Extract `JAI_FINGER_FX.zip`.
2. In Android Studio choose **Open**, then select the extracted `JAI_FINGER_FX` folder (the folder containing `settings.gradle.kts`).
3. Allow Gradle sync to finish. If prompted, use JDK 17.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will show a notification with **locate**. The APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.

## Install on your OnePlus Nord CE 3 Lite 5G
1. Transfer `app-debug.apk` to your phone, or connect the phone by USB with USB debugging enabled.
2. Open the APK on the phone and allow installation from that file manager/browser if Android asks.
3. Tap **Install**, then open **JAI FINGER FX**.
4. If Android blocks the install, use Settings to allow that source to install unknown apps, then retry. Turn that permission off again afterward if you prefer.

## Using the app
- The fingerprint artwork and laser animate while the app is open.
- Tap the theme panel to cycle Cyan, Purple, Red, and Gold.
- Tap **AUTHENTICATE WITH FINGERPRINT** to open Android's genuine system biometric prompt.
- Enrol a fingerprint in the phone's Settings first if none is registered.

## Important notes
- The fingerprint graphic is a visual animation, not a sensor readout and does not scan or store fingerprint data.
- Authentication is performed by Android's BiometricPrompt. The app receives only the authentication result, not the fingerprint image or biometric template.
- This app works on-screen. Android does not allow an ordinary third-party app to keep showing a custom animation while the display is completely off.
- The project does not include a Gradle wrapper JAR. Open it in Android Studio and let Android Studio use its configured Gradle installation; Android Studio may offer to generate wrapper files if needed.
