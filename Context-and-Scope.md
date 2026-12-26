# 3. Context and Scope

## 3.1 Business Context
```mermaid
flowchart LR
  User((User)) -- "creates and activates pairs,\nchooses settings" --> App[AutomationCentre]
  App -- "shows pairs, previews,\nhints" --> User
  App -- "draws wallpaper (live wallpaper)\nsets lock screen (fallback)" --> OS[Android OS]
  OS -- "screen on/off, boot,\ntime zone and time changes" --> App
  App -- "opens photo picker,\nlive wallpaper preview" --> OS
  OS -- "chosen image (URI),\napproximate location" --> App
```

| Partner | Input to the app | Output of the app |
|---|---|---|
| User | Pairs, images, title, description, settings, permission decisions | Pair list, previews, dialogs, hints |
| Android OS | Visibility of the wallpaper, boot, time zone and time changes, chosen image, approximate location | Drawn wallpaper, lock screen image (fallback), request to set the live wallpaper |

## 3.2 Technical Context
| Interface | Android API |
|---|---|
| Draw the wallpaper | `WallpaperService` / `WallpaperService.Engine` |
| Set the app as wallpaper | `WallpaperManager.ACTION_CHANGE_LIVE_WALLPAPER` |
| Lock screen fallback | `WallpaperManager.setBitmap(..., FLAG_LOCK)` |
| Choose images | Photo Picker (`PickVisualMedia`) |
| Location | `ACCESS_COARSE_LOCATION`, once in the foreground |
| System events | `ACTION_BOOT_COMPLETED`, `ACTION_TIMEZONE_CHANGED`, `ACTION_TIME_CHANGED` |

## 3.3 Internal Storage
- **Room database:** wallpaper pairs (title, description, paths of the two images, active flag, ID, author, licence).
- **DataStore:** settings (location, theme, prompt on time zone change).
- **App-specific storage (`filesDir`):** copies of the chosen images, scaled to screen size. The app does not store links to the user's photos (see [ADR-002](https://github.com/io-95/AutomationCentre/wiki/Architecture-Decisions)).