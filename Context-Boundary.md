# 2. Context Boundary

## 2.1 External Systems
- **Operating System:** The external system through which the application applies wallpaper changes on the device.

## 2.2 Internal Storage
- **SQLite Database:** The persistence layer used to store settings information and wallpaper links.

## 2.3 Context Boundary
Figure 1 illustrates the context boundary of the AutomationCentre application. The user interacts with the application, which stores settings and wallpaper links in its SQLite database and communicates with the operating system to update the device wallpaper.
<img width="596" height="191" alt="context_boundry" src="https://github.com/user-attachments/assets/87dfbb0a-5b5e-4460-8063-6d2e493a81f1" />
