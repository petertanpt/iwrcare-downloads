# IWRCARE downloads

Public download host for test builds. The source repository stays private; only the built APK and the notes shipped with each release live here.

## Android (test)

- Latest: **0.1.8** (versionCode 8), commit `f3b02ca`
- Download: https://github.com/petertanpt/iwrcare-downloads/releases/download/v0.1.8-android.1/IWRCARE-0.1.8-f3b02ca-vps.apk
- Release notes: https://github.com/petertanpt/iwrcare-downloads/releases/tag/v0.1.8-android.1
- Size: 82,675,940 bytes
- SHA-256: `ca91fc49797efc373069dedc9efe9fb557852b3e4dfbf6a5620a4e3dfbd6fcd4`

### What changed in 0.1.8

- The app now talks to a **public HTTPS backend**, so it works on mobile data and any Wi-Fi, not just the Mac's local network.
- API base baked into this build: `https://69-62-108-115.sslip.io/api` (valid Let's Encrypt certificate).
- Web version of the same app: https://69-62-108-115.sslip.io/app/
- Keeps the 0.1.7 counter work: scan the guest's member QR to top up, scan the order QR to check in, cash pre-filled from the store price.

### Before you install

- Backend host `69-62-108-115.sslip.io` is a sslip.io name that resolves to the test VPS (69.62.108.115). It is a **test** environment with Stripe test keys — no real money moves.
- Android will ask for camera access the first time the counter opens the scanner. That is the only reason the app needs it.
- Allow installing from unknown sources for the app you download with.

### How to check the file

```
shasum -a 256 IWRCARE-0.1.8-f3b02ca-vps.apk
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
