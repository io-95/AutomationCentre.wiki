# 4. Building Block View

## 4.1 Overview

### UI Layer
- **LandingPage:** Displays all wallpaper pairs created by the user. From this page, users can activate or delete wallpaper pairs and navigate to the page for creating new pairs.
- **SettingsPage:** Allows users to configure application settings and wallpaper-related system preferences.
- **DetailViewPage:** Displays detailed information about a selected wallpaper pair. Users can preview, edit, activate, or delete the selected pair.
- **CreatePairPage:** Allows users to create a new wallpaper pair by selecting wallpapers, entering a name and description, and viewing a live preview of the home screen and lock screen in both light and dark mode.

### Application Logic
- **SettingsManager:** Manages application settings and acts as an intermediary between the `SettingsPage` and the `SettingsRepository`.
- **WallpaperPairManager:** Manages wallpaper pairs and coordinates all operations requested by the `LandingPage`, `DetailViewPage`, and `CreatePairPage`. It encapsulates the application's wallpaper-related business logic and provides the required data during runtime.
- **WallpaperScheduler:** Determines when wallpapers should be changed according to the configured schedule and notifies the `WallpaperManagerAdapter`. It also provides the required wallpaper information for the update process.

### Persistence
- **WallpaperRepository:** Encapsulates all access to the SQLite database for wallpaper pairs. It is responsible for creating, reading, updating, and deleting wallpaper pair data.
- **SettingsRepository:** Encapsulates all access to application settings stored in the SQLite database.

### System Integration
- **WallpaperManagerAdapter:** Provides an abstraction over the Android Wallpaper API and applies wallpaper changes to the operating system.