# Medician Reminder (Medication Reminder App)

A modern, cross-platform **Medication Reminder & Adherence Tracking** application built with **Flutter**. Designed to help users manage their complex medication schedules, prevent missed doses with real-time audio-visual alarms, monitor inventory levels with low-stock alerts, and track adherence history over time.

---

## 🎯 Purpose & Project Overview

Managing daily, alternate-day, or weekday-specific medication regimens can be challenging. **Medician Reminder** solves this by providing an intuitive Material 3 interface combined with a reliable local storage engine and an active background schedule checker.

### What Was Built & Accomplished
- **Full CRUD Medication Management:** Create, edit, toggle active status, and delete medications with customizable attributes (dosage, pill form, color theme, and food intake instructions).
- **Flexible Scheduling Engine:** Supports `daily`, `alternate_days`, and `specific_days` (e.g., Monday, Wednesday, Friday) schedules with multiple daily time slots (`HH:mm`).
- **Real-Time Alarm & Snooze System:** A periodic background schedule evaluator (`Timer.periodic` every 15s) triggers a full-screen animated alarm popup with looping audio (`assets/audio/alarm.mp3`), complete with **Take Now**, **Snooze (5 min)**, and **Skip** actions.
- **Automated Inventory & Low-Stock Tracking:** Automatically decrements pill stock when a dose is marked as taken, alerts users when stock drops below their custom threshold, and provides one-tap stock refilling.
- **Adherence Analytics & Dose History:** Logs every taken or skipped dose with exact timestamps, calculating compliance percentage rates and displaying a chronological activity feed.
- **Resilient Hybrid Database Layer:** Built a custom `DatabaseWrapper` abstraction that uses **SQLite (`sqflite`)** on native mobile/desktop platforms and seamlessly falls back to a JSON-backed **`SharedPreferences`** table engine on Web or unsupported environments.

---

## 🛠️ Tech Stack & Dependencies

| Technology / Package | Version | Purpose |
| :--- | :--- | :--- |
| **Flutter & Dart** | SDK `>=3.0.0 <4.0.0` | Cross-platform UI framework & programming language |
| **`go_router`** | `^13.0.0` | Declarative routing, deep linking, and automatic alarm screen redirection |
| **`sqflite`** | `^2.3.0` | Primary relational local SQLite database for native platforms |
| **`shared_preferences`** | `^2.5.5` | Web-compatible fallback persistence layer implementing SQL-like table operations |
| **`audioplayers`** | `^6.0.0` | Looping alarm ringtone playback (`ReleaseMode.loop`) |
| **`intl`** | `^0.19.0` | Date, time, and weekday formatting and schedule matching |
| **Native `ChangeNotifier`** | Flutter SDK | Reactive state management via `ListenableBuilder` without external bloat |

---

## 🏗️ System Architecture

The application follows a clean, layered **N-Tier Architecture** separating presentation, routing, business logic, data access objects (DAO), and persistence:

```text
lib/
├── main.dart                       # App entry point, DB initialization, global service bindings
├── models/                         # Domain Data Models
│   ├── medication.dart             # Medication entity, serialization & schedule helpers
│   └── dose_log.dart               # Dose history log entity ('taken' | 'skipped')
├── data/                           # Persistence & Database Abstraction Layer
│   └── database_helper.dart        # DatabaseWrapper interface (Sqflite + SharedPreferences fallback)
├── dao/                            # Data Access Objects (Repository Layer)
│   ├── medication_dao.dart         # CRUD operations & stock decrement logic for medications
│   └── dose_log_dao.dart           # Queries, date filtering & cascade deletion for dose logs
├── business/                       # Business Logic & State Management (ChangeNotifier)
│   ├── medication_service.dart     # Schedule filtering, compliance calculations & state notifications
│   └── alarm_service.dart          # Periodic time checker, deduplication, audio playback & 5-min snooze
├── router/                         # Navigation Layer
│   └── app_router.dart             # GoRouter configuration & MainNavigationScreen bottom bar shell
└── ui/                             # Presentation Layer (Material 3 Screens)
    ├── dashboard_screen.dart       # Interactive horizontal calendar, daily progress & dose cards
    ├── add_medication_screen.dart  # Form for adding/editing medications, pill types, colors & times
    ├── alarm_screen.dart           # Full-screen pulsing alarm UI with Take/Snooze/Skip controls
    ├── history_screen.dart         # Adherence percentage metrics & chronological dose log feed
    └── settings_screen.dart        # Test alarm trigger, history wipe & application metadata
```

### Key Architectural Highlights

1. **Polymorphic Database Abstraction (`DatabaseWrapper`):**
   - `SqfliteDatabaseWrapper` executes native SQL queries on `medications` and `dose_logs` tables.
   - `PreferencesDatabaseWrapper` emulates SQL `insert`, `update`, `delete`, `WHERE` filtering (`id = ?`, `medicationId = ?`, `loggedDateTime LIKE ?`), and `ORDER BY` sorting in memory persisted to JSON in `SharedPreferences`.
2. **Reactive State without Boilerplate:**
   - `MedicationService` and `AlarmService` extend `ChangeNotifier`.
   - UI screens subscribe to state updates using Flutter's built-in `ListenableBuilder`, ensuring instant UI rebuilds when doses are logged, stocks are refilled, or alarms trigger.
3. **Event-Driven Alarm Routing:**
   - `MainNavigationScreen` listens to `AlarmService`. When `_isAlarmActive` becomes `true`, the router automatically pushes the `/alarm` route over the current view and plays the alarm audio loop.
   - Deduplication keys (`medicationId_time_yyyy-MM-dd`) prevent an alarm from firing multiple times within the same minute.

---

## 🗄️ Database Schema

### `medications` Table
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | `INTEGER PK` | Auto-incrementing unique identifier |
| `name` | `TEXT` | Medication name |
| `dosage` | `TEXT` | Dosage text (e.g., `1 Pill`, `500mg`) |
| `frequency` | `TEXT` | `'daily'`, `'alternate_days'`, or `'specific_days'` |
| `specificDays` | `TEXT?` | Comma-separated weekdays (e.g., `'Monday,Wednesday'`) |
| `times` | `TEXT` | Comma-separated 24h times (e.g., `'08:00,20:00'`) |
| `pillType` | `TEXT` | `'pill'`, `'capsule'`, `'syrup'`, `'injection'`, or `'drops'` |
| `colorHex` | `TEXT` | Hex color code string (e.g., `'0xFF6366F1'`) |
| `instructions` | `TEXT` | `'Before food'`, `'After food'`, `'With food'`, `'No instruction'` |
| `stockCount` | `INTEGER` | Current remaining quantity in inventory |
| `lowStockThreshold`| `INTEGER` | Threshold at which low-stock warnings appear |
| `isActive` | `INTEGER` | Boolean flag (`1` = active, `0` = paused) |

### `dose_logs` Table
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | `INTEGER PK` | Auto-incrementing unique identifier |
| `medicationId` | `INTEGER` | Foreign key referencing `medications.id` |
| `medicationName` | `TEXT` | Snapshot of medication name at log time |
| `dosage` | `TEXT` | Snapshot of dosage at log time |
| `scheduledTime` | `TEXT` | Planned time slot (`HH:mm`) |
| `loggedDateTime` | `TEXT` | ISO-8601 timestamp when user took or skipped the dose |
| `status` | `TEXT` | `'taken'` or `'skipped'` |

---

## 🚀 Getting Started

### Prerequisites
- **Flutter SDK** (`>=3.0.0 <4.0.0`)
- Android Studio / Xcode / Chrome (for Web) or Desktop toolchain

### Installation & Running

```bash
# 1. Fetch project dependencies
flutter pub get

# 2. Run the application (Mobile, Desktop, or Web)
flutter run

# 3. Run unit and widget tests
flutter test
```

### Testing the Alarm Immediately
Navigate to the **Settings** tab inside the app and tap **"Trigger Test Alarm"**. Within 2 seconds, the looping audio and full-screen pulsing alarm interface (`/alarm`) will launch so you can test the **Take**, **Snooze**, and **Skip** workflows.
