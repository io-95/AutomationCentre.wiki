# 2. Constraints

## 2.1 Technical Constraints
| Constraint | Explanation |
|---|---|
| Android first | The first version targets Android only. |
| Minimum Android version | minSdk 26 (Android 8.0), proposed. Setting the lock screen wallpaper separately needs API 24, notification channels need API 26. |
| Kotlin, Jetpack Compose | Current Android standard; keeps Kotlin Multiplatform open for a later iOS version. |
| No exact alarms | Since Android 14 exact alarms are denied by default. The design must not depend on them (see [ADR-001](https://github.com/io-95/AutomationCentre/wiki/Architecture-Decisions)). |
| No background location | Only approximate location in the foreground (`ACCESS_COARSE_LOCATION`). "Allow all the time" is not requested. |
| Manufacturer restrictions | Some manufacturers (reported for Xiaomi, Vivo, Huawei) do not show third-party live wallpapers on the lock screen. |

## 2.2 Organisational Constraints
| Constraint | Explanation |
|---|---|
| Team | One developer. |
| Documentation | arc42 in the GitHub wiki, diagrams as Mermaid or images. |

## 2.3 Later Extensions (not part of version 1)
- **iOS:** iOS apps cannot set the wallpaper or create Shortcuts automations. An iOS version can only offer an App Intent action ("image of the active pair") that the user wires into a Shortcuts automation at sunrise and sunset themselves.
- **Store for pairs:** needs a backend, user accounts, Google Play Billing and a reporting process for user content. The data model already gives each pair an ID, an author and a licence.