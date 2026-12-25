# 5. Building Block View

## 5.1 Overview
```mermaid
flowchart TB
  subgraph UI["UI layer (Compose + ViewModels)"]
    Onboarding[OnboardingScreen]
    Landing[LandingScreen]
    Detail[DetailScreen]
    Create[CreatePairScreen]
    Settings[SettingsScreen]
  end
  subgraph Logic["Application logic"]
    PairMgr[WallpaperPairManager]
    SetMgr[SettingsManager]
    Sun[SunTimeCalculator]
    Loc[LocationProvider]
    Img[ImageStorage]
  end
  subgraph Persistence
    PairRepo[(WallpaperRepository\nRoom)]
    SetRepo[(SettingsRepository\nDataStore)]
  end
  subgraph System["System integration"]
    Service[DayNightWallpaperService]
    Receiver[SystemEventReceiver]
    Adapter[WallpaperManagerAdapter]
  end
  Landing & Detail & Create --> PairMgr
  Settings & Onboarding --> SetMgr
  Onboarding & Settings --> Loc
  Create --> Img
  PairMgr --> PairRepo
  SetMgr --> SetRepo
  Loc --> SetMgr
  Service --> PairMgr
  Service --> Sun
  Sun --> SetMgr
  Receiver --> Sun
  Receiver --> Adapter
  Adapter --> PairMgr
```

## 5.2 UI Layer
- **OnboardingScreen:** First start in four steps: welcome, location, set live wallpaper, first pair.
- **LandingScreen:** List of all pairs as cards (title, description, light and dark image, switch, delete button), floating action button for a new pair. Shows an empty state without pairs and a "location missing" hint without location.
- **DetailScreen:** Lock screen and home screen preview in light and dark, title, description, sun times; buttons to edit and delete.
- **CreatePairScreen:** Choose light and dark image (gallery or system), title, optional description. Save is enabled once both images and a title exist. Also used for editing.
- **SettingsScreen:** Location, prompt on time zone change, app theme, live wallpaper status, about.
- **Dialogs:** Delete pair, new time zone detected, choose city, app theme, image not usable.

Each screen has its own ViewModel. The photo picker is launched by the screen; the ViewModel only receives the resulting URI.

## 5.3 Application Logic
- **WallpaperPairManager:** Creates, edits, deletes and activates pairs; ensures exactly one pair is active; provides the active pair to the wallpaper service.
- **SettingsManager:** Reads and writes settings through the `SettingsRepository`.
- **SunTimeCalculator:** Calculates sunrise and sunset offline for the stored location and says whether it is day or night.
- **LocationProvider:** Gets the approximate location once, or takes a city chosen by hand.
- **ImageStorage:** Copies a chosen image into app storage, scales it to screen size and deletes images of removed pairs.

## 5.4 Persistence
- **WallpaperRepository:** All access to the Room database for pairs.
- **SettingsRepository:** All access to settings in DataStore.

## 5.5 System Integration
- **DayNightWallpaperService:** The live wallpaper. Its engine keeps both images of the active pair in memory and redraws when it becomes visible or when the active pair changes.
- **SystemEventReceiver:** Receives boot, time zone and time changes. Recalculates sun times, updates the lock screen fallback and, after a time zone change, shows the hint "Update location?".
- **WallpaperManagerAdapter:** Sets the lock screen image through the Android Wallpaper API where the lock screen does not show the live wallpaper.