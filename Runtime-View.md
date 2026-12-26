# 6. Runtime View

## 6.1 Create a Wallpaper Pair
```mermaid
sequenceDiagram
  actor User
  participant UI as CreatePairScreen
  participant VM as CreatePairViewModel
  participant Img as ImageStorage
  participant Mgr as WallpaperPairManager
  participant Repo as WallpaperRepository
  User->>UI: tap "+" on LandingScreen
  User->>UI: choose light image (gallery or system)
  UI->>VM: image URI
  VM->>Img: copy and scale image
  alt selection cancelled
    UI-->>User: slot stays empty
  else image not readable
    Img-->>VM: error
    VM-->>UI: dialog "Image not usable"
  end
  User->>UI: choose dark image, enter title and description
  User->>UI: tap "Save"
  UI->>VM: save
  VM->>Mgr: createPair(title, description, image paths)
  Mgr->>Repo: insert pair
  VM-->>UI: back to LandingScreen
```

## 6.2 Wallpaper Switches
```mermaid
sequenceDiagram
  participant OS as Android OS
  participant Eng as DayNightWallpaperService.Engine
  participant Sun as SunTimeCalculator
  OS->>Eng: onVisibilityChanged(true) (screen on)
  Eng->>Sun: isDay(now, location)?
  Sun-->>Eng: day / night
  alt image differs from the one drawn
    Eng->>Eng: draw cached light or dark image
  end
```
The check takes microseconds; both images are already decoded. In battery saver nothing changes: the check happens when the user looks at the screen.

## 6.3 First Start (Onboarding)
1. Welcome screen explains pairs and the automatic switch.
2. Location: the app asks for approximate location. If denied, the user chooses a city. Skipping is possible; the landing page then shows "location missing".
3. Set live wallpaper: the app opens the system preview with `ACTION_CHANGE_LIVE_WALLPAPER`; the user taps "Set wallpaper" and chooses "Home and lock screen".
4. Done: "Create first pair" opens the CreatePairScreen, "Later" the empty landing page.

## 6.4 Time Zone Change
1. Android sends `ACTION_TIMEZONE_CHANGED` to the `SystemEventReceiver`.
2. If the setting "Ask on time zone change" is on, the app shows a notification "Update location?".
3. When the user opens it, the dialog "New time zone detected" offers to update the location.
4. With the new location the `SunTimeCalculator` returns new sun times; the next visibility change draws the right image.