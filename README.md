# Vaani Data Collection App

Android app for collecting audio data in Indian languages. Field workers use this app to register speakers and record audio across spontaneous, read-aloud, and conversational modes.

## Download

Latest APK: [Releases](https://github.com/VaaniDataPipeline/DataCollectionMobileAppRelease/releases/latest)

Install directly on Android — no Play Store required. Enable **Install from unknown sources** in device settings before installing.

## Requirements

- Android 7.0 (API 24) or higher
- ~50 MB storage minimum (more for cached images and recordings)
- Internet connection for initial sync and upload (offline recording supported)

## Installation

1. Download `VaaniDataCollection.apk` from the latest release
2. Open the file on your Android device
3. Tap **Install** and follow prompts

## Usage

Two roles:

| Role | Capability |
|---|---|
| **User** | Record audio for assigned images |
| **Contributor** | Register speakers + sync recordings to server |

Contributors log in with credentials provided by the admin. Users are registered on-device by contributors.

## Recording Modes

| Mode | Description |
|---|---|
| **Spontaneous** | Describe an image freely |
| **Read** | Read displayed text aloud |
| **Conversational** | Respond to a bot audio prompt |

## Releases

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-05-19 | Initial debug release |
| v1.1 | 2026-10-29 | New server (datacollection.platform.vaani-artpark.in, HTTPS); vendor-scoped logins; change password; offline login lockout; recordings encrypted on device; backup disabled; Vaani app icon. Installs over v1.0 keeping data; log in online once after updating. |
| v1.2 | 2026-12-11 | ## Vaani Data Collection v1.2

Download **`VaaniDataCollection.apk`** below. Installs over v1.1 and keeps unsynced recordings.

### What's new
- **Speaker age 18 to 70**: speakers aged 18 and 19 can now be registered (was 20 to 70).
- **Conversation (2 Speakers)**: record two registered speakers talking about the same image, up to 30 minutes. On the dashboard tap **Conversation (2 Speakers)**, pick Speaker One and Speaker Two, then record. Keep the screen on while recording.

### Notes
- Requires Android 7.0 or newer.
- Syncing requires an online login; offline login still allows recording. |

## Source

Source code and backend: [VaaniDataPipeline/Ph3App](https://github.com/VaaniDataPipeline/Ph3App)

