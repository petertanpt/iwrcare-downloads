# IWRCARE downloads

Public download host for test builds. The source repository stays private; only the built APK and the notes shipped with each release live here.

## Android (test)

- Latest: **0.1.7** (versionCode 7), commit `fc99d65`
- Download: https://github.com/petertanpt/iwrcare-downloads/releases/download/v0.1.7-android.1/IWRCARE-0.1.7-fc99d65-lan.apk
- Release notes: https://github.com/petertanpt/iwrcare-downloads/releases/tag/v0.1.7-android.1
- Size: 82,675,944 bytes
- SHA-256: `2de9be501d7f30ca24a8a3329191dbf073c28e2d381dab2386d71bdc8b552d89`

### What changed in 0.1.7

- The counter scans the guest member QR. Pick a guest and top up, or scan first and the dialog shows who is about to be credited before anything is added.
- The order QR can be scanned for check-in.
- The cash field is pre-filled from the store counter price instead of 0.

### Before you install

- This is a **LAN test build**: the app talks to http://192.168.0.116:8080/api, so the phone has to be on the same Wi-Fi as the Mac running the backend.
- Android will ask for camera access the first time the counter opens the scanner. That is the only reason the app needs it.
- Allow installing from unknown sources for the app you download with.

### How to check the file

```
shasum -a 256 IWRCARE-0.1.7-fc99d65-lan.apk
```

Older builds stay under https://github.com/petertanpt/iwrcare-downloads/releases.

## Store accounts for testing

Login is by email code; there is no password. The development backend answers the code straight back on screen (`DEV_SHOW_OTP=true`).

| Role | Email |
| --- | --- |
| Platform admin | `admin@tablepass.test` |
| Garden Dumpling manager | `manager@garden.test` |
| Garden Dumpling staff | `staff@garden.test` |
| Harbour Kitchen manager | `manager@harbour.test` |
| Harbour Kitchen staff | `staff@harbour.test` |
| Guest with 2 meals at Harbour | `amy@example.com` |
| Guest with no card yet | `ben@example.com` |
