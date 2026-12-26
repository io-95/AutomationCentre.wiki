# 8. Crosscutting Concepts

## 8.1 Permissions
| Permission | Why | When |
|---|---|---|
| `ACCESS_COARSE_LOCATION` | Sun times for the user's location | Once, in onboarding or from the "location missing" hint |
| `RECEIVE_BOOT_COMPLETED` | Recalculate and refresh the lock screen fallback after a restart | Install time |
| `POST_NOTIFICATIONS` (Android 13+) | Hint "Update location?" after a time zone change | When the hint is first needed |

No storage permission is needed: the Photo Picker grants access to the chosen image only.

## 8.2 Error Handling
| Case | Behaviour |
|---|---|
| Image selection cancelled | The image slot stays empty, nothing is saved. |
| Image cannot be read or decoded | Dialog "Image not usable" asks for another JPG, PNG or WebP. |
| Location denied or skipped | City chosen by hand; otherwise the landing page shows "location missing" and the wallpaper does not switch. |
| App no longer the live wallpaper | The landing page and the settings show that the live wallpaper is inactive and offer to set it again. |
| Deleting a pair | Confirmation dialog, because it cannot be undone. The copied images are deleted too. |
| Deleting the active pair | No pair is active; the wallpaper keeps the last image until another pair is enabled. |

## 8.3 Theming
The app has its own light and dark mode (setting: system, light, dark), independent of the wallpaper. Colours, fonts and sizes are defined in the [Styleguide](https://github.com/io-95/AutomationCentre/wiki/Styleguide).

## 8.4 Image Storage
Chosen images are copied to `filesDir`, scaled to the screen size of the device. The database stores only these private paths. This keeps each pair self-contained, which also prepares it for a later store.