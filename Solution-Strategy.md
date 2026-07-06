# 3. Solution Strategy

## 3.1 Basic Architecture
The AutomationCentre application follows a lightweight MVC-style architecture. 
The presentation layer consists of Android activities, layouts, and UI components that provide the user interface. 
The application logic handles user interactions, wallpaper switching behaviour, and settings management. 
Persistent data, such as application settings and wallpaper references, is managed separately through a local SQLite database.

This architectural style was chosen because it provides a clear separation of concerns between presentation, application logic, and persistence while remaining simple enough for the scope of this project.

## 3.2 Technology Stack
- **Programming Language:** The application is implemented in Java, which integrates well with the Android SDK and is sufficient for the scope of the project.
- **Persistence:** Application settings and wallpaper references are stored in a local SQLite database.
- **Android Framework Integration:** Activity lifecycle handling, user interface interaction, and wallpaper updates are implemented using Android SDK components and system APIs.

## 3.3 Quality Goals
Maintainability is the primary quality goal of the AutomationCentre project. 
To support this, the application is structured in a modular way, with a clear separation between user interface, application logic, and data persistence. 
This reduces coupling between components and makes future maintenance and extensions easier to implement.