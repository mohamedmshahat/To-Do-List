# Simple To-Do List App

A simple Flutter application that helps users manage their daily tasks. Users can add new tasks to a list and remove completed tasks with a single tap.

## Features

- Add new tasks
- Display tasks in a scrollable list
- Delete tasks
- Clean and simple user interface
- Beginner-friendly Flutter project

## Preview

The app contains:

- A text field for entering tasks
- An **Add** button to save tasks
- A list of added tasks
- A delete icon for removing tasks

## Technologies Used

- Flutter
- Dart
- Material Design

## Project Structure

```
lib/
└── main.dart
```

## Getting Started

### Prerequisites

Before running the project, make sure you have:

- Flutter SDK installed
- Android Studio, VS Code, or another Flutter-supported IDE
- An Android emulator or physical device

### Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/todo-list-app.git
```

2. Navigate to the project directory:

```bash
cd todo-list-app
```

3. Install dependencies:

```bash
flutter pub get
```

4. Run the application:

```bash
flutter run
```

## How to Use

1. Enter a task in the text field.
2. Press the **Add** button.
3. The task will appear in the list below.
4. Press the delete icon to remove a task from the list.

## Code Concepts Demonstrated

This project demonstrates:

- StatelessWidget
- StatefulWidget
- State Management using `setState()`
- TextEditingController
- ListView.builder
- User Input Handling
- Dynamic List Updates

## Future Improvements

- Mark tasks as completed
- Save tasks locally using SharedPreferences
- Add task categories
- Add dark mode
- Add task editing functionality

## Learning Purpose

This project was created to practice Flutter fundamentals, including widget creation, state management, user input handling, and dynamic UI updates.
