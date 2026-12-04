# Liddy

**Use gentle taps on your MacBook display as shortcuts.** Liddy divides the display into zones and recognizes taps with the laptop's built-in motion sensor. It is an experimental input method, not a touchscreen: recognition depends on calibration and conditions such as lid angle and surface.

Liddy listens to the motion sensor inside your MacBook. A tap twists the laptop slightly around its hinge, and the sensor captures that movement about 800 times per second. A small model trained on your taps then identifies which part of the display you touched.

Everything runs locally on your Mac. Liddy needs no network connection or account, and your data stays on your machine.

Made by **beast955**.

- [What a tap can do](#what-a-tap-can-do)
- [Getting good taps](#getting-good-taps)
- [Which Macs work](#which-macs-work)

## What a tap can do

Liddy divides your display into zones. Choose a 2×2, 2×3, or 3×3 layout, then assign an action to each zone.

| Action | What it does |
| --- | --- |
| **Desktop Left / Right** | Move to the previous or next desktop (Space). |
| **Play / Pause, Next, Previous** | Control the currently playing media, including Apple Music, Spotify, Safari Videos and YouTube. |
| **New Note** | Open a new note in Notes. |
| **Open App** | Launch an app or bring it to the front if it is already running. |
| **Privacy Shield** | Cover the screens, mute supported audio input devices, and try to turn off the camera in a supported meeting app (Zoom, Teams, Webex, or Google Meet in Chrome, Edge, Brave, or Safari). The overlay reports whether microphone and camera actions succeeded. Tap the zone again or click the overlay to release it; Liddy restores the saved microphone settings and toggles the camera back on if it successfully turned it off. |

The default 2×2 layout assigns **Desktop Left** to the top-left zone, **Desktop Right** to the top-right, **Play / Pause** to the bottom-left, and **Privacy Shield** to the bottom-right.

Liddy filters some nearby keyboard, click, scroll, lid movement, and desk bump activity. Filtering is not perfect; check the feedback after taps and pause recognition from the menu bar if it behaves unexpectedly.

## Getting good taps

- Give each zone's corner dot a quick, light fingertip flick. Don't press hard: force isn't needed, and pressing on a display can leave marks.
- Let the screen settle between taps. About half a second is usually enough.
- During calibration, the meter shows **Good tap**, **A little crisper**, or **Gentler is fine**. Aim for green.
- If taps are often misread, open **Settings → Training** to check reliability by zone. **Calibrate Again** adds taps where they are needed. Adjust minimum tap strength in **Settings → Detection**.

In one recorded session on an M3 MacBook Air 13-inch (Mac15,12), with the lid at 130–131° and 15 fingertip taps per zone, the best model classified 57 of 60 taps correctly (95% cross-validated accuracy) on a 2×2 grid. This is a small, single-device result, not a promise of real-world accuracy. Results for other Macs, lid angles, surfaces, and the 3×3 layout have not been established. Liddy can reject uncertain predictions, so some taps may be ignored.

## Which Macs work

- The sensor reader is intended for Apple Silicon MacBooks with the required motion sensor (M2 or later, or 14-inch/16-inch MacBook Pro with M1 Pro or M1 Max). Hardware validation documented in this project is on one M3 MacBook Air 13-inch (Mac15,12); other listed models are compatibility targets and have not all been verified here.
- macOS 14 Sonoma or later.

The M1 MacBook Air, 13-inch M1 MacBook Pro, desktop Macs, and Intel Macs are not supported by the current sensor reader.

Liddy relies on a sensor that Apple does not document. A future macOS update could change how the sensor works or make it unavailable.

## Native macOS app

The native menu bar app and its signed DMG release workflow are in [LiddyApp](LiddyApp/README.md). After the Apple signing secrets are configured, each pushed version tag produces a DMG in [GitHub Releases](https://github.com/beast955/liddy/releases).
