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

## 4.2 Important Relationships

### 4.2.1 UI Layer – Application Logic

The UI components do not access the persistence layer directly. 
Wallpaper-related operations are delegated to the `WallpaperPairManager`, while application settings are handled through the `SettingsManager`. 
This separation keeps UI components independent of the underlying application and persistence logic.

### 4.2.2 Application Logic – Persistence

The `WallpaperPairManager` and `SettingsManager` use their respective repositories to store and retrieve data. 
The repositories encapsulate all database-specific operations and provide an abstraction over the SQLite database.

### 4.2.3 Wallpaper Scheduling – System Integration

The `WallpaperScheduler` determines when a wallpaper change should occur based on the configured settings. 
When a change is required, it delegates the actual update to the `WallpaperManagerAdapter`. 
The adapter encapsulates the interaction with the Android Wallpaper API, separating scheduling logic from Android-specific system integration.

## 4.3 Building Block Diagram
<img width="1169" height="1654" alt="building_block_diagram" src="https://github.com/user-attachments/assets/ffb7d6a9-e57a-4761-be91-571b319192a4" />

