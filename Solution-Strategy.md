# 4. Solution Strategy

## 4.1 Basic Architecture
The app follows **MVVM** with Jetpack Compose. Each screen is a composable that observes the state of its ViewModel. ViewModels call managers in the application logic, which use repositories for persistence. The UI never accesses persistence directly.

## 4.2 Core Decisions
| Goal | Approach |
|---|---|
| Switch no later than 5 minutes, without exact alarms | The app is itself a **live wallpaper** (`WallpaperService`). Whenever the wallpaper becomes visible, it compares the current time with the sun times and draws the light or the dark image. No alarms are needed ([ADR-001](https://github.com/io-95/AutomationCentre/wiki/Architecture-Decisions)). |
| No flash of the old image | Both images of the active pair stay decoded in memory, so redrawing takes only milliseconds. When the screen turns off shortly before a sun event, the engine already draws the next image. |
| Lock screens that block live wallpapers | Fallback: the app sets the lock screen image with `WallpaperManager` (`FLAG_LOCK`). There the switch can come later. |
| Pairs that never break | Images are copied into app storage when a pair is created ([ADR-002](https://github.com/io-95/AutomationCentre/wiki/Architecture-Decisions)). |
| Sun times without network | Sunrise and sunset are calculated offline from the stored location. |

## 4.3 Technology Stack
- **Language:** Kotlin ([ADR-003](https://github.com/io-95/AutomationCentre/wiki/Architecture-Decisions)).
- **UI:** Jetpack Compose, Material Design 3.
- **Persistence:** Room for pairs, DataStore for settings, app-specific storage for images.
- **System integration:** `WallpaperService`, `WallpaperManager`, Photo Picker, broadcast receivers for system events.

## 4.4 Achieving the Quality Goals
| Quality goal | Measure |
|---|---|
| Reliability | Live wallpaper checks on every visibility change; receivers recalculate after boot and time changes. |
| Efficiency | No background work between switches; drawing only on visibility changes. |
| Usability | Styleguide with checked contrast; onboarding with one step per screen. |
| Maintainability | MVVM layers, repositories as the only access to storage. |

