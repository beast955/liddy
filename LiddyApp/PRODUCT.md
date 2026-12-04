# Product
<!-- impeccable:product-schema 1 -->

## Platform
Native macOS (SwiftUI + AppKit), menu bar utility. The schema has no `macos` value; the closest guidance is the native-Apple (ios) reference, applied with macOS conventions.

## Users
MacBook users (Apple Silicon, M2 or later, or M1 Pro/Max) who want a few physical shortcuts on their screen: people in back-to-back video calls, people who live across several desktop Spaces, people who keep music playing while they work. They are at their desk or on a sofa with the laptop open, often mid-task, and want an action without reaching for the keyboard.

## Product Purpose
Turn a gentle tap on a zone of the laptop display into an action (switch Space, play/pause, next/previous track, new note, open an app, Privacy Shield), with no touch hardware.

## Positioning
The laptop already contains the sensor: the motion sensor in the base feels the whole machine twist about the hinge when the lid is tapped. Liddy learns, per machine, what a tap in each zone feels like. No other product turns the existing display into tap zones without extra hardware.

## Operating Context
- Always-on menu bar app; the menu panel is opened for a glance, a toggle, or a quick change.
- Settings window is used to assign actions, calibrate, and inspect how well taps are recognised.
- Calibration is a full-screen task; time varies with the layout and number of examples.
- Privacy Shield is used under social pressure (someone walks up mid-call); the screen overlay and microphone mute are immediate actions, while meeting camera control is best effort and reports its status.

## Capabilities and Constraints
- Zones are coarse (2×2, 2×3, 3×3); in-app cross-validation is a small per-device calibration estimate, not a real-world accuracy guarantee.
- Undocumented motion sensor; measured tap results currently cover one M3 MacBook Air 13-inch, one session, one 2×2 layout, and a lid angle of 130–131°. Other models, angles, and surfaces remain unverified.
- Needs Accessibility (key events) and sometimes Input Monitoring; Automation for Google Meet tabs.
- Ad-hoc signed build; macOS 14+ deployment, running on macOS 27.

## Brand Commitments
Name: Liddy. Voice: calm, plain, exact. Words: "zone", "tap", "bump" (something that isn't a tap), "calibrate", "Privacy Shield".

## Evidence on Hand
Real recorded taps (60, 2×2) from one session on an M3 MacBook Air 13-inch (Mac15,12), with 95% cross-validated accuracy under that session's conditions. The best model was SVM. No user testimonials or usage statistics: never fake them.

## Product Principles
1. The screen is the interface: every surface shows the zones where they physically are.
2. Every tap gets an answer: done, ignored (and why), or not sure.
3. Honest numbers: accuracy is measured on taps the model never saw.
4. Native first: a Mac user should know every control without learning it.
5. Privacy Shield immediately covers the screens and attempts the configured audio and camera actions; its status makes incomplete actions clear, and it can be released with one tap or click.

## Accessibility & Inclusion
WCAG AA contrast in light and dark; full keyboard reach in Settings; VoiceOver labels on every zone and status; Reduce Motion replaces ripples and scaling with crossfades; state is never carried by colour alone.
