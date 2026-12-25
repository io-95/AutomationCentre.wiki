# 1. Introduction and Goals

As described on the [Home page](https://github.com/io-95/AutomationCentre/wiki), the goal of the AutomationCentre project is to create an Android app that lets users define wallpaper pairs that switch automatically at sunrise and sunset.

## 1.1 Motivation
Android can switch between light and dark mode, but it cannot change the wallpaper with the time of day. AutomationCentre fills this gap: the wallpaper follows the sun at the user's location. It does not depend on the system's light or dark mode, which users can also switch by hand, on a schedule or through battery saver.

## 1.2 Requirements Overview
- **Wallpaper pairs:** A pair consists of exactly two images, a light one for the day and a dark one for the night. The home screen and the lock screen show the same image.
- **One active pair:** Exactly one pair is active at a time. Users enable a pair with a switch on the landing page; enabling one disables the others.
- **Manage pairs:** Create a pair (title, optional description, light and dark image from the gallery or the system), view its details with a preview of the lock screen and home screen, edit it and delete it.
- **Automatic switch:** At sunrise the active pair's light image is shown, at sunset its dark image.
- **Location:** The location is determined once (approximate location is enough). If the user denies the permission, they can choose a city by hand. After a time zone change the app asks whether to update the location.
- **Onboarding:** On first start the app explains its purpose, asks for the location and lets the user set the app as live wallpaper once.
- **Settings:** Location, prompt on time zone change, app theme (system, light, dark), live wallpaper status, about.
- **Modern UI:** Material Design 3 as in Google Pixel apps, with its own light and dark mode (see [Styleguide](Styleguide)).

## 1.3 Quality Goals
| Priority | Quality goal | Scenario |
|---|---|---|
| 1 | Reliability | The wallpaper shows the correct image no later than 5 minutes after sunrise or sunset, also after a restart. In battery saver (Doze) a later switch is accepted. |
| 2 | Efficiency | The app uses no noticeable battery: it does no work in the background between switches. |
| 3 | Usability | All text reaches a contrast of at least 4.5:1 (WCAG AA). Creating a pair takes no more than one screen. |
| 4 | Maintainability | UI, application logic and persistence are separated, so that features such as the store can be added later. |

## 1.4 Stakeholders
| Role | Expectation |
|---|---|
| User | A wallpaper that follows the sun without manual work, with their own photos. |
| Developer (Ibrahim) | A maintainable code base that can grow towards a store and an iOS version. |