# Task Notes Manager

## Student Information
- **Name:** Okema Paul Mark
- **Student Number:** 2300716648
- **Registration Number:** 23/U/16648/EVE

## Project Description

Task Notes Manager is a Flutter mobile application that allows users to create, manage, and organize their tasks and notes efficiently. The app features a clean, modern Material Design 3 interface with support for both light and dark themes.

### Key Features:
- **Task Management:** Create, view, and delete tasks with titles, descriptions, and priority levels
- **Priority System:** Organize tasks by High, Medium, and Low priority with color-coded indicators
- **Theme Toggle:** Switch between light and dark themes with persistent preference storage
- **Local Storage:** All tasks are stored locally using SQLite database for offline access
- **Modern UI:** Clean, responsive design with Material 3 components and smooth animations
- **Data Persistence:** User preferences and tasks are automatically saved and restored

### Technical Implementation:
- **Frontend:** Flutter with Material Design 3
- **Database:** SQLite (sqflite package) for local task storage
- **Preferences:** SharedPreferences for theme settings
- **Architecture:** Clean separation with models, database helpers, and screens
- **Navigation:** Multi-screen navigation with form validation

## How to Run the Project

### Prerequisites
- Flutter SDK (latest stable version)
- Android Studio or VS Code with Flutter extensions
- Android device or emulator

### Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone <https://github.com/OkemaPaulMark/flutter-task-notes-app>
   ```

2. **Install dependencies:**
   ```bash
   flutter pub get
   ```

3. **Run the application:**
   ```bash
   flutter run
   ```

### Additional Commands

- **Clean build files:**
  ```bash
  flutter clean
  ```

- **Build APK:**
  ```bash
  flutter build apk
  ```

- **Run tests:**
  ```bash
  flutter test
  ```

### Dependencies
- `shared_preferences` - For storing user theme preferences
- `sqflite` - For local SQLite database
- `path` - For database path management

## Project Structure
```
lib/
├── main.dart                 # App entry point with theme management
├── models/
│   └── task_item.dart       # Task data model with JSON serialization
├── database/
│   └── database_helper.dart # SQLite database operations
└── screens/
    ├── home_screen.dart     # Main screen with task list and theme toggle
    └── add_task_screen.dart # Form screen for creating new tasks
```
