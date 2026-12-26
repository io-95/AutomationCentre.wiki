# 9. Architecture Decisions

## ADR-001: Live wallpaper instead of WallpaperManager with alarms
- **Status:** Accepted (23.12.2026), to be confirmed by tests on real devices.
- **Context:** The wallpaper must switch no later than 5 minutes after sunrise or sunset. Exact alarms are denied by default since Android 14; inexact alarms have a window of at least 10 minutes on Android 12+ and can be delayed much longer in Doze.
- **Decision:** The app is a live wallpaper (`WallpaperService`). The engine checks day or night whenever it becomes visible and draws the matching image. The user sets the app as wallpaper once in the system preview.
- **Consequences:** No alarms, no Doze problems, the switch is visible as soon as the screen turns on. One extra onboarding step. Some manufacturers do not show third-party live wallpapers on the lock screen; there `WallpaperManager` sets the lock screen image as a fallback. Test at least on a Xiaomi, a Samsung and a Pixel device.

## ADR-002: Copy images into app storage
- **Status:** Accepted (20.12.2026).
- **Context:** Links to the user's photos (`content://` URIs) break when the photo is deleted or moved, when it lives in a cloud and the device is offline, and the number of persisted URI permissions is limited.
- **Decision:** When a pair is created, both images are copied into app-specific storage and scaled to screen size.
- **Consequences:** Pairs never break and work offline. Uses some storage. Pairs are self-contained, which helps a later store.

## ADR-003: Kotlin, Jetpack Compose and MVVM instead of Java and MVC
- **Status:** Accepted (20.12.2026).
- **Context:** Maintainability is a quality goal; Java with activities, MVC and plain SQLite is outdated for new Android apps.
- **Decision:** Kotlin, Jetpack Compose, MVVM, Room and DataStore.
- **Consequences:** Current tooling and documentation; Kotlin Multiplatform stays open for iOS.

## ADR-004: Exactly one active pair
- **Status:** Accepted (26.12.2026).
- **Decision:** Only one pair is active at a time. Enabling a pair disables the others.
- **Consequences:** Simple model and UI; no rotation between pairs.

## ADR-005: Accept a later switch in battery saver
- **Status:** Accepted (26.12.2026).
- **Decision:** No extra measures (such as asking to disable battery optimisation) for battery saver. A later switch there is accepted. With the live wallpaper the user sees the right image when turning on the screen in most cases anyway.