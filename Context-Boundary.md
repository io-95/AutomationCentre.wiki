# 2. Context Boundary

## 2.1 External Systems
- **Operating System:** The external system through which the application applies wallpaper changes on the device.

## 2.2 Internal Storage
- **SQLite Database:** The persistence layer used to store settings information and wallpaper links.

## 2.3 Context Boundary
Figure 1 illustrates the context boundary of the AutomationCentre application. The user interacts with the application, which stores settings and wallpaper links in its SQLite database and communicates with the operating system to update the device wallpaper.
<img width="602" height="221" alt="context_boundry" src="https://github.com/user-attachments/assets/e6979a0f-888c-4c2c-a2b0-e66b13acfaa0" />
