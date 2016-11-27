# Development Environment Installation

## Environment

The project uses Unity 3D Game Engine to develop a Google Daydream VR app for Android.

## Installation Instructions

1. Install the Java [JRE and JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

2. Install the Android SDK.

  2.1. Download the stand-alone [Android SDK or Android Studio](https://developer.android.com/studio/index.html).

  2.2. Run the SDK installer, and take note of the SDK path.

  2.3. Run the SDK Manager, and add at least one Android platform with API level equal to or higher than 24 (Platform 7.0 or greater is required for Daydream apps), the Platform Tools, and the USB drivers if you’re using Windows.

  2.4. Add the SDK to the system's PATH variable. Now, you should be able to run ADB from a terminal, i.e.:

  ```bash
  $ adb
  ```

2. Set up the [Controller Emulator phone](https://developers.google.com/vr/daydream/controller-emulator). A phone is needed to use the remote in the Unity editor.

  2.1. Install the Controller Emulator on your controller phone, available from the Android SDK repo on [GitHub](https://github.com/googlevr/gvr-android-sdk/blob/master/apks/controller_emulator.apk?raw=true).

  2.2. Enable **USB Debugging** in the phone.

  2.3. Connect the phone via USB to the computer and run `adb devices` from a terminal to check the computer sees the phone.

3. Download the [Google VR SDK for Unity](https://developers.google.com/vr/unity/download), and take note of its path. This includes the SDK and demo files.

4. Install Unity.

  4.1. Download the [Unity Daydream technical preview](https://unity3d.com/partners/google/daydream).

  4.2 Install it and make sure that the **Android Build Support** component is selected during installation (it should be selected by default).

5. Configure Unity.

  5.1. Create a new 3D Unity project.

  5.2. Add the Android SDK, NDK and X paths to Unity.

## Resources

* [Google VR Developers home](https://developers.google.com/vr/)

* [Google VR SDK for Unity](https://developers.google.com/vr/unity/)

* [Get Started with Google VR in Unity](https://developers.google.com/vr/unity/get-started)

* [Controller Emulator](https://developers.google.com/vr/daydream/controller-emulator)