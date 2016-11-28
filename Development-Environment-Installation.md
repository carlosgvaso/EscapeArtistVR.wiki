# Development Environment Installation

## Environment

The project uses Unity 3D Game Engine to develop a Google Daydream VR app for Android.

## Installation Instructions

1. Install the Java [JRE and JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

2. Install the Android SDK.

  2.1. Download the stand-alone [Android SDK or Android Studio](https://developer.android.com/studio/index.html).

  2.2. Run the SDK installer, and take note of the SDK path.

  2.3. Run the SDK Manager, and add at least one Android platform with API level equal to or higher than 24 (Platform 7.0 or greater is required for Daydream apps), the Platform Tools, and the USB drivers if you’re using Windows.

  2.4. Add the SDK to the system's PATH variable (in [Windows](http://www.howtodroid.com/2014/02/how-to-add-adb-command-prompt-windows.html)). Now, you should be able to run ADB from a terminal, i.e.:

  ```bash
  $ adb
  ```

3. Set up the [Controller Emulator phone](https://developers.google.com/vr/daydream/controller-emulator). A phone is needed to use the remote in the Unity editor.

  3.1. Install the Controller Emulator on your controller phone, available from the Android SDK repo on [GitHub](https://github.com/googlevr/gvr-android-sdk/blob/master/apks/controller_emulator.apk?raw=true).

  3.2. Enable **USB Debugging** in the phone.

  3.3. Connect the phone via USB to the computer and run the following command from a terminal to check the computer sees the phone:

  ```bash
  $ adb devices
  ```

4. Download the [Google VR SDK for Unity](https://developers.google.com/vr/unity/download), and take note of its path. This includes the SDK and demo files.

5. Install Unity.

  5.1. Download the [Unity Daydream technical preview](https://unity3d.com/partners/google/daydream).

  5.2 Install it and make sure that the **Android Build Support** component is selected during installation (it should be selected by default).

6. Configure Unity.

  6.1. Create a new 3D Unity project.

  6.2. Go to **Edit** > **Preferences...** > **External Tools**, and add the Android SDK, NDK and Java JDK paths to Unity (you might need to download the NDK through Unity for Unity to detect it).

  6.3. Go to **File** > **Build Settings...**, select the **Android** platform and click **Switch Platform**.

  6.4. Import the Google VR Unity package by going to **Assets** > **Import Package** > **Custom Package**.

  6.5. Select the `GoogleVRForUnity.unitypackage` file you downloaded and click **Open**.

  6.6. Make sure all the boxes are checked in the **Importing Package** dialog and click **Import**. Accept any API upgrades if prompted.

  6.7. Go to **Edit** > **Project Settings** > **Player** in the **Inspector**.

  6.8. In the **Inspector**, go to **Settings for Android** > **Other Settings** > **Rendering**.

  6.9. Enable **Virtual Reality Supported**, and add **Daydream** to the top on the **Virtual Reality SDKs** list.

7. Run a demo app.

  7.1. In the editor's project pane, navigate to the **Assets** > **Google VR** > **DemoScenes** folder. Open both demo folders, then open the enclosed scenes to test them out. 

## Resources

* [Google VR Developers home](https://developers.google.com/vr/)

* [Google VR SDK for Unity](https://developers.google.com/vr/unity/)

* [Get Started with Google VR in Unity](https://developers.google.com/vr/unity/get-started)

* [Controller Emulator](https://developers.google.com/vr/daydream/controller-emulator)