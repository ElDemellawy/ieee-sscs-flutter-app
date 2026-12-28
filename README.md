# IEEE SSCS Alex SC: Mobile App (Flutter)

A Flutter prototype of the mobile app for the **IEEE Solid-State Circuits Society (SSCS) student chapter in Alexandria**. The landing screen presents the chapter, and a collapsible sidebar handles navigation. A courses section lists the chapter's training courses.

## Features

- Dark landing screen with the chapter branding and tagline: *"Providing the future electronics engineers with the knowledge and skills they need."*
- **Animated sidebar** that expands and collapses (home, login, articles, gallery, info). Its state is managed with `provider`.
- **Courses screens** (`courses_home.dart`, `courses_page.dart`) with course cards and a *View* action

## Project structure

```
lib/
  main.dart               App entry point, landing screen, ChangeNotifierProvider
  data_model.dart         Sidebar open/closed state (ChangeNotifier)
  side_bar.dart           Collapsible navigation sidebar
  open_side_box.dart      Sidebar item (expanded: icon + title)
  unopened_side_box.dart  Sidebar item (collapsed: icon only)
  home_text.dart          Styled text widget for the landing screen
  courses_home.dart       Courses overview
  courses_page.dart       Single course card
```

## Run

You need Flutter with a Dart SDK from 2.16 up to (but not including) 3.0.

```bash
flutter pub get
flutter run
```

## Status

This is an early UI prototype from 2022. Navigation targets and course content are placeholders.

## Tech

Flutter · Dart · Provider
