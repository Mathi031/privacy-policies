# QR Scanner — Privacy Policy

Last updated: June 9, 2026

🌐 [Versión en español](./es)

## 1. Introduction

QR Scanner is developed by George Mathias, an individual developer. This privacy policy applies to the "QR Scanner" mobile application (application ID `dev.mathi031.qrscanner`) distributed through the Google Play Store.

QR Scanner is built privacy-first. The app works entirely offline and does not have permission to access the internet. No data ever leaves your device. We do not operate any server, and we never see, receive, or store anything you scan.

## 2. Summary (TL;DR)

- We do not collect any personal information.
- The app works fully offline; it does not have permission to access the internet.
- Camera frames are processed on your device and immediately discarded.
- Scan history is stored locally on your device and can be deleted at any time.
- No analytics, no advertising, no third-party trackers.

## 3. Information We Do Not Collect

The app does not collect any personal information. To be specific, we do not collect:

- No name, no email address, no account of any kind.
- No device identifiers (no advertising ID, no Android ID, no IMEI).
- No location data.
- No usage analytics.
- No crash reports.

There is no mechanism in the app to send any of this information anywhere. The app cannot reach the internet.

## 4. Data Stored Locally on Your Device

Some data is stored locally on your device so the app can function. Under Google's Data Safety definitions this is not "collection," because the data never leaves your device and we never have access to it. We list it here for full transparency.

- **Scan history**: the contents of the QR codes you scan, a timestamp, the source (camera or gallery), and a favorite flag. This is stored in a local SQLite database managed by Room.
- **Preferences**: your toggles for "Save history" and "Exclude Wi-Fi from history." These are stored in Android DataStore.

This data is accessible only to the app itself, within Android's application sandbox. It is removed automatically when you uninstall the app.

## 5. Camera Permission

The app requests camera permission so it can detect QR codes live from the viewfinder.

How the camera is used: each frame is analyzed in memory using ML Kit's on-device barcode scanner and then immediately discarded. No video is recorded, no images are saved, and nothing is transmitted to any server.

You can revoke the camera permission at any time from your Android system settings. If you do, the app will still be able to scan QR codes from images in your gallery.

## 6. Scanned Content

When you scan a QR code:

- The code is decoded on your device.
- If "Save history" is enabled, the result is stored locally along with its timestamp.
- If the QR code contains Wi-Fi credentials and "Exclude Wi-Fi from history" is enabled (this is the default), the result is **not** saved.
- You can delete individual entries or your entire history at any time from the History screen or from Settings.

## 7. Third-Party Services

The app does not use any third-party service that transmits data. Specifically:

- **ML Kit Barcode Scanning** is used in its "bundled" variant. The detection model is embedded in the app package (APK) and runs entirely on your device. It makes no calls to Google servers.
- No analytics SDK (no Firebase Analytics, no Mixpanel, no Amplitude — none).
- No advertising SDK.
- No crash reporting SDK.

## 8. Actions Triggered by Scanned Content

When you tap a contextual action on the result screen, the app hands control to your operating system through an Android Intent:

- **Open link** launches an `ACTION_VIEW` Intent to your system browser.
- **Call** launches an `ACTION_DIAL` Intent to your phone dialer.
- **Send email** launches an `ACTION_SENDTO` Intent to your email client.
- **Connect to Wi-Fi** uses the Android API to suggest networks.
- **Share** launches an `ACTION_SEND` Intent to the system share sheet.

Important: once control passes to another app (your browser, dialer, email client, or share target), that app operates under **its own** privacy policy, not the privacy policy of QR Scanner.

## 9. Data Security

All data created by QR Scanner — scan history and user preferences — is stored exclusively within the app's private internal storage on your device, protected by Android's per-app sandbox at the operating system level. No other app on your device can access this data.

QR Scanner is configured to **exclude all of its data from Android's cloud backup system** and from **device-to-device transfer**. This is an explicit design choice: your scan history and preferences are never copied to Google servers, never included in your Google account backup, and never transferred to a new device during setup.

The practical implication is that if you uninstall QR Scanner, or factory-reset your device, all locally stored data is permanently lost. If you switch to a new phone, your scan history will not carry over. This is intentional — we believe the strongest guarantee we can offer is that your data exists in only one place under your direct physical control.

If you want to preserve specific scans before uninstalling, use the "Share" action on individual entries to send the content to another app of your choice (notes app, email, etc.).

## 10. Children's Privacy

The app is rated for all ages. Because we do not collect any personal information, there are no specific implications under COPPA, GDPR-K, or other regulations protecting minors. If a user under the age of 13 uses the app, no more information is collected about them than about any other user — that is, none.

## 11. Your Rights (GDPR, CCPA, and Similar Laws)

Although the app does not collect personal data as defined by these laws, here is how your rights apply:

- **Right to access**: not applicable — we hold no data about you.
- **Right to deletion**: implemented by design. Uninstalling the app removes all local data. Within the app, you can delete individual scan history entries or wipe the entire history from Settings.
- **Right to opt out of sale**: not applicable — we do not sell data.
- **Right to non-discrimination**: granted by default.

## 12. International Users

The app is available globally. Because there are no servers and no international transfers of data, no cross-border data transfer regulations apply.

## 13. Changes to This Policy

We reserve the right to update this policy. Material changes will be reflected in the "Last updated" date at the top of this page. You should review this policy periodically. Significant changes — for example, if a future version were to add an SDK that transmits data — will require a prominent notice inside the app before they take effect.

## 14. Contact

For questions or requests about this policy or about the app:

- Email: mathi031@hotmail.com
- GitHub: [https://github.com/Mathi031](https://github.com/Mathi031)

---

Last updated: June 9, 2026
