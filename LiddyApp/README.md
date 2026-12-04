# Liddy for macOS

A menu bar app that turns gentle taps on your MacBook display into actions, using only the built-in
motion sensor. No touch hardware, camera or mirror.

## Build, install, and ship

For local development, run `scripts/build.sh`. It builds `build/Liddy.app`, signs ad hoc, and installs to
`~/Applications/Liddy.app`. Pass `--no-install` to skip installation.

For a production DMG, use a full Xcode installation and an Apple Developer ID Application certificate. Store notarization credentials in the keychain with `xcrun notarytool store-credentials`, then set:

```bash
export LIDDY_SIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)"
export LIDDY_NOTARY_PROFILE="liddy-notary"
export LIDDY_VERSION="1.0.0"
export LIDDY_BUILD_NUMBER="1"
scripts/package_dmg.sh
```

The release script signs with the hardened runtime, notarizes and staples the app and disk image, then verifies the resulting `build/distribution/Liddy-<version>.dmg`. It also writes a SHA-256 checksum. Keep Apple credentials in Keychain; do not put passwords or certificate private keys in the project.

## GitHub releases

The GitHub Actions workflow builds and publishes a signed, notarized DMG whenever a version tag such as `v1.0.0` is pushed. Configure these encrypted repository secrets first:

- `LIDDY_DEVELOPER_ID_P12_BASE64`: base64 contents of the exported Developer ID Application certificate.
- `LIDDY_DEVELOPER_ID_P12_PASSWORD`: the certificate export password.
- `LIDDY_SIGN_IDENTITY`: exact identity label, for example `Developer ID Application: Name (TEAMID)`.
- `LIDDY_NOTARY_APPLE_ID`, `LIDDY_NOTARY_TEAM_ID`, and `LIDDY_NOTARY_PASSWORD`: Apple ID, team ID, and app-specific password for notarization.

Add them under **Settings → Secrets and variables → Actions** in the GitHub repository. Export the Developer ID certificate from Keychain as a password-protected P12 file, then store its base64 text as the certificate secret (on macOS: `base64 -i DeveloperID.p12 | tr -d '\n'`). Then push a version tag such as `v1.0.0`. The workflow attaches the DMG and its SHA-256 checksum to the GitHub Release. It uses an ephemeral keychain on the hosted macOS runner.

## Zone actions

Desktop Left / Right · New Note · Play/Pause · Next / Previous Track · Open App (launch or bring to front) ·
Privacy Shield.

**Privacy Shield** covers each screen with a brief fade, attempts to mute supported audio input devices, and can send the camera shortcut to Zoom, Microsoft Teams, Webex, or a Google Meet tab in Chrome, Edge, Brave, or Safari. It checks whether the camera stopped and shows the result in the overlay; locating the meeting and confirming camera state can take a few seconds. Camera control depends on the app, tab, and Accessibility permission, and may fail. When released, Liddy restores the microphone settings it saved and toggles the camera back on only if it confirmed that it had turned it off. Use the overlay status to confirm what happened; do not assume the camera is off if the status says it is still on or could not be checked. Tap the zone again or click anywhere on the overlay to release Privacy Shield.

## Permissions

- **Accessibility**: required for desktop switching, media keys, New Note and meeting camera control.
- **Input Monitoring**: some Macs need it before the motion sensor streams.
- **Automation**: requested when Privacy Shield searches browser tabs for Google Meet.

The sensor interface is undocumented. This project records a successful hardware probe and tap study on one M3 MacBook Air 13-inch (Mac15,12), running macOS 27.0.1. Other model families in the compatibility list have not all been verified. In that one session, the best model scored 95% cross-validated accuracy on 60 labeled taps in a 2×2 grid (15 per zone, lid angle 130–131°); it does not establish accuracy under other conditions or on other machines.

The local development build is ad-hoc signed. A production Developer ID build keeps a stable signature for macOS privacy permissions.

## Layout

| Path | Role |
|---|---|
| `Sources/Liddy/Core/IMUReader.swift` | IOKit access to the IMU (~800 Hz) and lid-angle sensor |
| `Sources/Liddy/Core/TapDetector.swift` | High-pass, adaptive gyro trigger, 200 ms tap windows, input/lid gates |
| `Sources/Liddy/Core/Features.swift` | 70 tap features, identical to the Python prototype |
| `Sources/Liddy/Core/Classifiers.swift`, `ZoneModel.swift` | Logistic regression, kNN, nearest centroid; cross-validation; open-set rejection |
| `Sources/Liddy/Core/Store.swift` | Config and dataset in `~/Library/Application Support/Liddy` |
| `Sources/Liddy/Actions/` | Zone actions, key/media events, Privacy Shield, meeting camera control |
| `Sources/Liddy/UI/` | Menu bar panel, Settings, full-screen calibration, on-screen tap feedback |
| `Sources/Liddy/App/` | App entry, central model |
