# Privacy Policy for DualRec – Screen Recorder

**App Name:** DualRec – Screen Recorder  
**Developer:** BIHARIxFIRE  
**Package / Application ID:** `com.biharixfire.dualrec`  
**Privacy Policy URL:** [https://exambookpro.github.io/DualRec-Privacy-Policy/](https://exambookpro.github.io/DualRec-Privacy-Policy/)  
**Effective Date:** 8 December 2026  
**Last Updated:** 9 December 2026  
**Support & Privacy Contact:** [eng.acrgp@gmail.com](mailto:eng.acrgp@gmail.com)

---

## 1. App Identity & Scope
This Privacy Policy applies to **DualRec – Screen Recorder** (`com.biharixfire.dualrec`), developed by **BIHARIxFIRE** for Android (Android 11 / API 30 and above, targeting Android 16 / API 36).

DualRec is designed as an on-device screen recording utility with optional banner advertising when connected to the internet:
- **Developer servers:** BIHARIxFIRE does not operate backend servers, user accounts, or login systems, and does not upload your screen recordings, audio, or front-camera previews to any developer server.
- **Third-party advertising SDKs:** When online, DualRec integrates the **Google Mobile Ads SDK (AdMob)** and **Google User Messaging Platform (UMP)**, which transmit and process certain device, ad-interaction, approximate IP-location, and diagnostic signals directly with Google as described in Sections 7 and 8.

---

## 2. Screen Recording & Android `MediaProjection` Permission
When you tap **Start Recording**, DualRec requests Android's system screen-capture authorization (`MediaProjection`) and starts a foreground service (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PROJECTION`) accompanied by a persistent recording notification (`POST_NOTIFICATIONS` on Android 13+) and a partial wake lock (`WAKE_LOCK`, held only while actively recording and released on pause or stop).

- Screen capture starts **only** after your explicit action and system confirmation.
- Captured display frames are rendered locally via OpenGL ES and hardware/software `MediaCodec` encoders into local MP4 video file(s) (Landscape, Portrait, or both).
- Screen content is never streamed or uploaded by DualRec to BIHARIxFIRE.

---

## 3. Microphone Permission & Audio Recording
Audio capture is optional and controlled by your selected audio mode (**No Audio**, **Mic**, **Internal (Game/App)**, or **Internal + Mic**).

- If you select an audio option, DualRec requests Android's `RECORD_AUDIO` permission (required by Android for both microphone recording and internal `AudioPlaybackCapture`) and declares `FOREGROUND_SERVICE_MICROPHONE` when microphone capture is enabled.
- **Microphone audio:** Captured locally from your device microphone with your selected mic gain setting.
- **Internal audio:** Captured locally via Android's `AudioPlaybackCaptureConfiguration` for permitted media/game playback (DualRec excludes its own app audio output via `excludeUid`).
- Audio is encoded locally (AAC) directly into your saved MP4 file(s) and is never uploaded by DualRec. If you deny `RECORD_AUDIO`, DualRec proceeds with muted recording.

---

## 4. Camera Permission & Front-Camera Facecam
DualRec includes an optional **Facecam Overlay** toggle (off by default).

- Enabling Facecam requires your explicit toggle and both Android's `CAMERA` permission and **Display over other apps** (`SYSTEM_ALERT_WINDOW`) permission, plus `FOREGROUND_SERVICE_CAMERA` while active during recording.
- Facecam opens the front-facing camera (`LENS_FACING_FRONT`) solely to show a live, draggable floating preview window (`TextureView` preview-only session) on your screen while recording.
- Camera frames are **not** stored as separate camera files, **not** used for facial recognition or biometric profiling, and **not** transmitted off your device by DualRec. *(Because the preview window is displayed on your screen during screen capture, it appears in the recorded MP4 screen video if enabled.)*

---

## 5. Local Storage & Saved Recordings
DualRec writes and reads recordings and settings strictly on your device:

- **Default Save Location:** Finalized MP4 recordings are saved via Android's `MediaStore` into your device's **`Movies/DualRec`** directory (`DualRec_<timestamp>_landscape.mp4` / `_portrait.mp4`).
- **Custom Save Folder (Optional):** If you choose a custom folder using Android's system folder picker (Storage Access Framework), DualRec persists read/write access only to that user-selected folder URI (`takePersistableUriPermission`) to save and list your recordings there.
- **Local App Preferences:** Your recording configuration (orientation mode, resolution, frame rate, bitrate, audio mode, mic boost, facecam toggle, and custom folder URI) is stored locally in private `SharedPreferences` (`dualrec_prefs`).
- **Saved Recordings Viewer:** The **Saved Recordings** screen queries `Movies/DualRec` and your optional custom folder solely so you can play, manually share (via Android's system share sheet), or permanently delete your MP4 files.
- **Cloud Backup Disabled:** App backup and device-to-device data extraction are explicitly disabled (`android:allowBackup="false"`, with `backup_rules.xml` and `data_extraction_rules.xml` excluding all app files, databases, and preferences).

---

## 6. Server Transmission & User-Initiated Sharing
- **No developer-server transmission:** DualRec's source code contains no user accounts and no custom server APIs. Your MP4 recordings, audio streams, facecam feed, and settings are **not** transmitted to BIHARIxFIRE.
- **User-initiated sharing:** If you tap **Share** in **Saved Recordings**, Android opens the system share chooser (`Intent.ACTION_SEND`) to send the selected MP4 file to the app or recipient you explicitly choose.
- **Online ad & consent requests:** When your device is online and ads are eligible to load on the Home or Saved Recordings screens, Google Mobile Ads and Google UMP communicate over HTTPS/TLS with Google servers (see Sections 7 and 8). Core recording features remain usable offline.

---

## 7. Google AdMob Banner Advertising & SDK Data Practices
DualRec is free and displays **Banner Ads only** (anchored adaptive banners) on the **Home** screen and **Saved Recordings** screen:

- **No intrusive ad formats:** DualRec does **not** implement interstitial ads, rewarded ads, app-open ads, or video ads.
- **Hidden while recording:** Banner ads are completely hidden (`View.GONE`) during active, paused, saving, and facecam recording sessions so ads never interrupt capture or cover recording controls.
- **SDK Used:** Google Mobile Ads Android SDK (`com.google.android.libraries.ads.mobile.sdk:ads-mobile-sdk:1.7.0`), using `INTERNET`, `ACCESS_NETWORK_STATE`, and SDK-merged permissions (`com.google.android.gms.permission.AD_ID` and `android.permission.READ_BASIC_PHONE_STATE`). Debug builds use Google's official test ad unit ID.

Depending on your region, device settings, and UMP consent choices, Google and its advertising partners may collect, receive, and share:
- **Device or other identifiers:** Google Advertising ID (`AD_ID`) and app/device identifiers used for ad delivery, frequency capping, fraud prevention, and attribution.
- **Approximate location:** IP-derived coarse/approximate location (not GPS location; DualRec does not request location permissions).
- **App activity / interactions:** Banner ad impressions, clicks, and ad interaction events.
- **App info and diagnostics:** SDK performance, latency, and crash/diagnostic telemetry related to ad rendering and consent handling.

For full details on how Google processes data in partner apps, review [Google Privacy & Terms — How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites).

---

## 8. Google UMP Consent Management
DualRec integrates the **Google User Messaging Platform (UMP) SDK** (`com.google.android.ump:user-messaging-platform:4.0.0`) on the Home and Saved Recordings screens before initializing or requesting banner ads (`consentInformation.canRequestAds()`):

- Where required by regional privacy laws (such as EEA/UK GDPR or applicable US state privacy regulations), UMP checks for and displays Google's consent/privacy form when you open the app.
- On the **Home** screen, when privacy options are required for your region (`PrivacyOptionsRequirementStatus.REQUIRED`), DualRec shows a **Privacy & Ad Choices** button so you can review, update, or withdraw your consent preferences at any time.
- Consent state is managed locally by the UMP SDK and respected before loading banner ads.

---

## 9. Diagnostics, Crash Reports, Analytics & Third-Party SDKs
- **No analytics or crash-reporting SDKs added by BIHARIxFIRE:** DualRec does **not** include Google Analytics for Firebase, Firebase Crashlytics, Sentry, social media SDKs, or third-party behavioral tracking SDKs.
- **Bundled libraries:** Apart from standard AndroidX / Jetpack / Material UI libraries, the only third-party/monetization SDKs bundled in DualRec are **Google Mobile Ads SDK (`1.7.0`)** and **Google UMP SDK (`4.0.0`)** (and their standard AndroidX WorkManager / Google Play Services runtime dependencies), which may collect operational diagnostics/telemetry as noted in Section 7.
- DualRec logs operational diagnostics only locally on-device (`android.util.Log`) and never uploads log files.

---

## 10. Data Retention, Deletion & Sharing
- **Recorded Videos:** Retained locally in `Movies/DualRec` or your custom folder until you delete them in **Saved Recordings → Delete**, delete them from your device Gallery/Files app, or overwrite/remove them yourself.
- **Local App Settings:** Retained on-device until you clear DualRec's app data or uninstall the app.
- **Ad & Consent Data:** BIHARIxFIRE does not store AdMob data on its own servers. Data processed by Google Mobile Ads / UMP is retained and governed by [Google's Privacy Policy](https://policies.google.com/privacy).
- **No sale of personal data by developer:** BIHARIxFIRE does not sell your personal data or recordings.

---

## 11. Children's Privacy
DualRec is intended for a general audience (ages 13 and older, or the applicable age of digital consent in your jurisdiction) and is **not** directed to children under 13. DualRec configures UMP with `setTagForUnderAgeOfConsent(false)` and does not knowingly collect personal information from children. If you are a parent or guardian and believe a child's personal information has been processed in connection with third-party ads or support communications, please contact us using the email below.

---

## 12. Security Practices
We implement technical safeguards matched to DualRec's architecture:
- **On-device media isolation:** Recordings and camera frames remain local to your device storage/memory.
- **Least-privilege & explicit consent:** Recording, microphone, camera, and overlay components are activated only after explicit user toggles and Android system/runtime permission prompts, and internal components (`RecordingsActivity`, `RecorderService`) are marked `android:exported="false"`.
- **Safe file handling:** Output filenames are sanitized and canonical paths validated; custom SAF folder URIs are checked for persisted write permissions before use; cloud backups and device transfers are disabled (`allowBackup="false"`).
- **Encrypted transit for SDK traffic:** Google Mobile Ads and UMP network communications use HTTPS/TLS encryption in transit.

---

## 13. Your Privacy Rights & Contact Information
Depending on your location (including EEA/UK GDPR, US state laws, or other applicable privacy laws), you may have rights regarding consent withdrawal, deletion, and opting out of personalized advertising:

- **Manage Ad Consent:** Use the **Privacy & Ad Choices** button on DualRec's Home screen (available where required by law).
- **Reset or Delete Advertising ID:** Open Android *Settings → Google / Privacy → Ads* to reset your Advertising ID or delete it / opt out of ad personalization.
- **Delete Recordings & Local Data:** Delete recordings inside **Saved Recordings**, or uninstall / clear app storage for DualRec in Android Settings.
- **Contact BIHARIxFIRE:** For privacy questions, support, or data requests, email **[eng.acrgp@gmail.com](mailto:eng.acrgp@gmail.com)**.

---

## 14. Changes to This Privacy Policy
We may update this Privacy Policy from time to time to reflect app changes, SDK updates, or legal requirements. Any updates will be published at this same URL with an updated **Last Updated** date.
