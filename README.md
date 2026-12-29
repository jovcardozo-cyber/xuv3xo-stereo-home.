# XUV 3XO REVX M — Android Stereo Home Launcher (v2.4)

Low-RAM, pure OLED `#000000` Apple CarPlay / Liquid Glass Android **Home Launcher** built for the **Mahindra XUV 3XO REVX M** (Tango Red, 10.25-inch widescreen). Zero external library dependencies and zero M4U integration.

## What's New in v2.4 (`versionCode = 5`, `versionName = "2.4.0"`)
- **Option 2: Enhanced Apple Music Split-Deck:**
  - **Left Column (Now Playing):** Large rounded album cover (`Tap` = Play/Pause, `Swipe ⇄` = Next/Prev), Title + **♥ Favorite** toggle, Artist/Album/Folder line, capsule scrubber, Shuffle / Prev / Play-Pause / Next / Repeat, 5-band EQ presets (`Flat / Bass / Vocal / Highway / Acoustic`), and inline **`0–30`** step-1 volume bar.
  - **Right Column (Tabbed Browser):** **`Queue`**, **`USB Folders`** (detects USB drives vs. Internal Storage with drill-down + Back button), **`Artists`**, **`Favorites`** (saved persistently offline), and **`Bluetooth`** (A2DP status, AVRCP controls, **Stereo BT App** launcher, and a 1-tap **App Info** helper for unlocking Android 13+ *Restricted settings* for BT Track Sync).
  - **Smart Scoped Queue & Auto-Resume:** Playing from a folder, artist, or Favorites scopes native `Next/Prev/Shuffle` to that exact list inside `MusicEngine.java`, and remembers your last played track & timestamp across restarts.
- **Preserved from v2.3:** Stereo Hotspot sidebar button, live/offline Mumbai Weather widget, clean Home Screen (Vehicle Docs hidden by default, 1 tap away), manual PUC / separate OD & TP Insurance / Service reminders with offline `AlarmManager` notifications, Apple-theme FM Radio, exact `0–30` volume engine (stock popup suppressed), 3-finger gestures + edge bar, and Live RAM Monitor.
