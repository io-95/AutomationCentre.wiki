# 11. Risks and Technical Debt

| Risk | Impact | Measure |
|---|---|---|
| Manufacturers block third-party live wallpapers on the lock screen (reported for Xiaomi, Vivo, Huawei) | Lock screen keeps the old image | Fallback with `WallpaperManager` (`FLAG_LOCK`); test on real devices |
| Short flash of the previous image when the screen turns on | Looks unpolished | Keep both images decoded; redraw on screen off before a sun event; test on devices |
| User replaces the wallpaper with another one | App stops switching | Detect it; hint on landing page and settings with "set again" |
| Location outdated after travel | Wrong sun times | Hint "Update location?" on time zone change |
| Large images | Memory use of the live wallpaper | Scale to screen size when copying |