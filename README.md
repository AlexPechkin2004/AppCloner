# AppCloner

[Читати українською](README.uk.md)

AppCloner is a virtual environment for Android apps. It runs apps inside separate spaces on the same phone, so you can keep multiple copies of an app, each with its own data, settings, and sign-ins. You can clone an app already on your phone or install an APK directly into a space.

**Release status.** AppCloner is currently closed-source. This repository publishes only ready-to-install APK releases. The source code is not publicly available.

## Install and get started

Download the latest AppCloner APK from the repository’s **Releases** section and open it on your phone to install it. AppCloner requires an ARM64 device running Android 8.0 or later.

1. To clone an installed app, tap **Add** → **Add a clone**, select the app, and confirm. Open the clone from the app list and sign in as needed.
2. To create another copy of the same app, tap the current space name (for example, **Space 1**), select **New space for another copy**, and add the app there.
3. To install an app from a file, go to **Add** → **Install APK from file** and select an APK. The app is installed inside the current space.

A clone starts with fresh data and depends on the original app installed on the phone. Uninstalling the original also removes its clones. An app added from an APK has its own installation in AppCloner.

AppCloner’s features were tested on:
- **Motorola Edge 70 Fusion** running **Android 17**;
- **Samsung Galaxy Tab S6** running **Android 12**.

## Home screen shortcuts and mounted folders

- **Home screen shortcuts.** In the desired space, tap the app in the list and choose **Add to Home screen**. Confirm the shortcut if prompted. It opens that copy directly from your Home screen. The launcher must support pinned shortcuts.
- **Mounted folders.** On Android 11 or later, tap an app in the list and choose **Mounted folders** → **Add folder**. If prompted, allow AppCloner to manage all files in Android settings. Browse to the folder, choose **Mount this folder**, and restart the virtual app. The folder appears in the app under `/sdcard/AppClonerMounts`. The app can edit the original files. Use **Unmount** in **Mounted folders** to disconnect the folder and keep its files on the device.

## Built-in integrations

- **microG.** Choose **⋮ (More)** → **Install microG** to download and install microG in the space where you need Google services. Open **microG Services**, enable **Google device registration**, and add your account. To share it with a clone, open **Google accounts** in the clone’s menu, select the account, and tap **Save**.
- **LSP Store and Xposed modules.** On Android 10 or later, use **⋮ (More)** → **Install Xposed module store** to add LSP Store and browse modules. You can also install a module APK through **Add** → **Install APK from file**. Tap the installed module in the app list, enable it, choose the target apps under **Scope**, and save. Restart the selected apps to apply the change.
- **GameGuardian.** Use **⋮ (More)** → **Install GameGuardian** to add the game-memory search and editing tool to the same virtual space as the game.

## Permissions and background mode

Open **⋮ (More)** → **Permissions** to manage the Android permissions granted to AppCloner. Open **Permissions** in a clone’s own menu to control what that clone can access, such as the camera, microphone, or location. Access to device features and data also depends on the host permissions Android grants to AppCloner.

**⋮ (More)** → **Background mode** helps keep running clones active through a shared service with an ongoing notification. Background mode can increase battery use, and Android may still stop processes.

To start a specific app automatically, tap it in the list and turn on **Start in background**. This also enables background mode. The app can then start without opening its window when background mode starts or after the phone restarts.

## ZIP backups

- **Export.** In the current space, open **Backup** → **Export ZIP**, select the apps to back up, and choose where to save the archive. AppCloner closes the selected apps before copying their data. The ZIP contains app data for clones and both the APK and app data for apps installed from an APK.
- **Restore.** Switch to the destination space and open **Backup** → **Import and restore**. Choose the ZIP, select the apps, and confirm. For a data-only backup, create the corresponding clone in that space first. Restoring replaces the selected apps’ current data with the data from the archive.

## Record and save logs for a bug report

1. On the AppCloner home screen, open **⋮ (More)** → **Start recording logs**.
2. Reproduce the problem while recording is active. If a clone crashes, return to AppCloner after the crash.
3. Open **⋮ (More)** again and choose **Stop recording logs**. AppCloner stops recording and opens Android’s folder picker.
4. Choose a folder and confirm. AppCloner saves the recording as `AppCloner-logs-YYYY-MM-DD_HH-mm-ss.txt`. If you cancel the picker or saving fails, reopen **⋮ (More)** → **Export recorded logs** and select a folder again.
5. Attach the TXT file to your bug report. Include the affected app, the steps to reproduce the issue, and what you expected to happen.

## Architecture and compatibility

The Bcore virtualization engine runs guest apps in processes managed by AppCloner and keeps app data separate by space. The engine uses internal Android APIs so it can present each guest with the expected app and system environment. Compatibility can vary with the Android version, device firmware, and guest app.

AppCloner uses `targetSdkVersion 28` to retain Android compatibility behavior that the current engine relies on. One practical reason is GameGuardian’s helper process, which needs to run an executable from the app’s writable data directory. On Android 10 and later, targeting API 29 or higher brings restrictions on executing files from that directory and tighter restrictions on some internal APIs. Keeping API 28 as the target therefore helps preserve GameGuardian startup and the engine’s existing behavior. The minimum Android version is set separately. [Android 10 behavior changes for apps targeting API 29 or higher](https://developer.android.com/about/versions/10/behavior-changes-10).

## Contact

Developer on Telegram — [@AlexPechkin](https://t.me/AlexPechkin).
