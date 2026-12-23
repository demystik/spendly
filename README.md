# Spendly — Smart Expense Tracker 💰

Spendly is a modern personal finance and expense tracking mobile application built with Flutter.

Designed to help users track expenses, manage budgets, and build healthier spending habits through a clean and intuitive experience.

## Features

### Authentication

* Google Sign-In
* Secure Firebase Authentication

### Expense Management

* Add income and expenses
* Categorize spending
* Payment method tracking
* Expense details view

### Budgeting

* Monthly budgeting
* Category-based budgets
* Spending insights

### Analytics

* Expense visualization
* Spending trends
* Financial overview

### Personalization

* Currency selection
* Region support
* Dark mode
* Theme customization

## Screenshots
![Spendly app screenshot 1](assets/screenshots/unit1.jpg)
![Spendly app screenshot 2](assets/screenshots/unit2.jpg)
![Spendly app screenshot 3](assets/screenshots/unit3.jpg)
![Spendly app screenshot 4](assets/screenshots/unit4.jpg)


## Tech Stack

* Flutter
* Dart
* Firebase Authentication
* Cloud Firestore
* Hive Local Database
* Provider State Management
* GoRouter Navigation

## Architecture

Spendly follows a scalable Flutter architecture using:

* Provider for state management
* Feature-based structure
* Firebase backend integration
* Local persistence with Hive

## Installation

Clone repository:

```bash
git clone https://github.com/demystik/spendly.git
```

Enter the project folder and install dependencies:

```bash
cd spendly
flutter pub get
```

Configure an isolated Firebase project with Google sign-in and check that `lib/firebase_options.dart` points to that project before running the app. Then run:

```bash
flutter run
```

## Roadmap

* Savings goals
* Smarter analytics
* Cloud sync improvements
* Notifications
* Financial insights

## Author

Thaoban, Abu Ayo, Yinka, — Flutter Mobile Developer

Building modern mobile applications with Flutter.
