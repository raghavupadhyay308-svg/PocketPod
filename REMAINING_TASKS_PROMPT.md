# Paste into a new Claude chat and attach PocketPod.zip

You are a senior Android/Kotlin engineer. Continue the attached Android Studio project **PocketPod** (iPod Classic clone, package `com.raghav.pocketpod`, Kotlin + Compose BOM 2024.09.00 + Media3 1.4.1 + Coil 2.7 + DataStore, AGP 8.5.2, Kotlin 1.9.24, compileSdk 34, minSdk 26, portrait). Target phone Infinix Note 12 Pro 5G / Android 12; dev machine macOS. Be brief. Return the full project as a ZIP. Before your usage limit is reached, deliver everything done so far as a ZIP plus a prompt for the rest.

## Done (UNCOMPILED, never run; syntax-parsed only)
Everything in README.md, plus: AudioArt Coil fetcher (loadThumbnail -> embedded picture -> legacy albumart), resume for videos and podcasts/audiobooks in queues, skip-on-error, video Fit/Zoom/Stretch, music search, user playlists (DataStore), song/Now Playing menus, speed + bookmarks, stopwatch laps, Brick, Memory, Alarm (setAlarmClock + boot reschedule), Android 14 partial-access handling, adaptive icon, release signing/R8 config, unit tests (WheelMath, PlaylistCodec).

## Remaining (priority order)
1. Open in Android Studio, sync, fix every compile error / API mismatch. Do not claim a build passed unless you ran it. Run `./gradlew :app:testDebugUnitTest`.
2. On-device verification: wheel feel (WheelMath constants), video thumbnails, MP4 playback, background audio + notification artwork, permissions on 12/13/14, alarm.
3. Notification/lock-screen artwork still uses the legacy albumart URI; supply a custom BitmapLoader using the same logic as AudioArtFetcher if it is blank.
4. Visual polish against references: slate/white bodies, row artwork, light-blue highlight, CRT-style screen-off animation.
5. Verify R8 release build (`assembleRelease`) runs without stripping Media3/Coil/AlarmReceiver.
6. More tests (Library grouping, ViewModel row building).
