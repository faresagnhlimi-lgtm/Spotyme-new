# Spotyme — Firebase notifications and in-app update checks

This update package is based on the recovered original `spotyme.zip`. The original archive is preserved unchanged.

## Firebase
- Firebase project: `spotyme-ebff9`
- Android application ID: `com.aistudio.spotyme.vxrkpn`
- `app/google-services.json` is included in the update archive.
- Firebase Cloud Messaging subscribes the app to `spotyme_all`.
- Android 13+ notification permission is requested at runtime.

## Broadcast notifications
In Firebase Console → Messaging, create a notification and target topic `spotyme_all`.

Never put service-account credentials or FCM server keys in the Android app.

## Configure update checks
In Firebase Console → Remote Config, create and publish:

| Parameter | Type | Example |
|---|---|---|
| `latest_version_code` | Number | `3` |
| `latest_version_name` | String | `1.2.0` |
| `apk_url` | String | HTTPS direct download URL for the signed APK |
| `update_notes` | String | What's new in this release |
| `force_update` | Boolean | `false` |

The package version is `versionCode=2` / `versionName=1.1.0`. The Settings screen checks Remote Config and displays an update dialog when a higher version code is published. The update button opens the configured APK URL; Android handles download and installation with user approval.

## Release requirements
- The source package has not been successfully built or tested with Gradle here. Do not treat it as a verified APK.
- Use the same permanent release signing key for every release to support in-place upgrades.
- Android does not permit silent APK installation by an ordinary app. The user must approve installation and may need to allow installs from the selected source.
- The force-update flag prevents dismissing the update dialog while it is shown in Settings; the app currently does not enforce the block globally at launch.
- Upload the signed APK to a stable HTTPS location, then publish its URL in Remote Config.
