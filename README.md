# PocketPod — iPod Classic for Android

Kotlin · Jetpack Compose · Media3 (ExoPlayer + MediaSession) · MediaStore · DataStore · Coil. Portrait only, min SDK 26, target/compile 34.

## Status (read first)
Authored without an Android SDK. **Not compiled or run.** Reviewed by hand and syntax-parsed only. Expect a handful of compile errors on first sync; fix them, then follow the device checklist below.

## Build & run (macOS, Infinix Note 12 Pro 5G)
1. Android Studio (latest stable) -> Open this folder -> let Gradle sync.
2. Phone: tap Build number 7x -> Developer options -> USB debugging; connect, accept the prompt.
3. Run the `app` configuration. Allow media + notification permissions.
4. APK: Build > Build APK(s) -> `app/build/outputs/apk/debug/app-debug.apk`.
5. Unit tests: `./gradlew :app:testDebugUnitTest`.
6. Release: create `keystore.properties` in the project root (`storeFile`, `storePassword`, `keyAlias`, `keyPassword`), then `./gradlew :app:assembleRelease`. Without it, release is signed with the debug key.

## Controls
- Drag around the ring = scroll / volume (Now Playing, Video) / scrub (after centre press).
- MENU tap = back, hold = main menu. Prev/Next tap = skip, hold = rewind/fast-forward. Play tap = play/pause, hold = sleep display.
- Centre tap = select. Centre hold: song = menu (Play Next, Queue, Add to Playlist); Now Playing = menu (Shuffle/Repeat, Speed, Bookmarks, Add to Playlist); Video = cycle Fit/Zoom/Stretch.
- Music: Songs has Search; Playlists has New Playlist (stored in DataStore) plus folders. Podcasts/Audiobooks/Videos resume where you left off.
- Extras: Clock, Stopwatch (Next = lap), Calendar, Snake, Brick, Memory, Alarm (rotate = time, centre = on/off).
- Settings: About (creator credit), colours, screen style, wheel sensitivity, haptics, backlight timer, playback, main-menu items.

## Device checklist
Wheel feel; video thumbnails; MP4 H.264/AAC; resume; background audio + notification; permission flow on Android 12/13/14 (incl. 14 partial access); audio artwork; alarm fires and survives reboot.
