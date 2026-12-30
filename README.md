# Islami App

An offline Islamic app for reading and listening: a Quran tab with the full text of all 114 suras, a Hadith tab, a digital tasbeh counter, and two tabs for radio and prayer times that are still placeholders. Everything it shows is bundled with the app, so it works with no network connection. Built with Flutter during a bootcamp course.

## Features

### Onboarding
- Five introduction pages with next, skip and finish
- Finishing onboarding goes straight to the home screen

### Quran
- List of all 114 suras with the Arabic name, the English name and the number of verses
- Search field that filters the list by Arabic or English name as you type
- "Most recent" row with the last three suras you opened, kept in `shared_preferences` and refreshed when you come back from a sura
- Sura details screen that reads the sura text from a bundled `.txt` file and shows it right to left with the sura name in both languages

### Hadith
- Carousel of hadith cards, one card per hadith
- 50 hadiths read from a bundled text file at startup

### Tasbeh
- Tap counter with a bead ring drawn with `CustomPaint` (33 beads)
- Count stops at 33
- Scale animation on each tap

### Radio
- Placeholder tab, not implemented yet

### Pray times
- Placeholder tab, not implemented yet

## Tech stack

| Purpose | Package |
|---|---|
| Framework | Flutter and Dart |
| SVG icons | `flutter_svg` |
| Fonts | `google_fonts` |
| Hadith carousel | `carousel_slider` |
| Local preferences | `shared_preferences` |
| Onboarding pages | `introduction_screen` |

State is plain `setState` with `StatefulWidget`; the project does not use a state management package. There is no networking layer: all content comes from assets.

## Project structure

```
lib/
  config/theme/            light and dark theme
  core/
    prefs_handler/         most recent suras, stored with shared_preferences
    resources/             constants, assets, colors, text styles
    routes_manager/        named routes
  model/                   Sura, Hadith, SuraDetailsArguments
  presentation/screens/
    onboarding/
    splash/
    home/                  bottom navigation with five tabs
      tabs/quran/          sura list, search, most recent, sura cards
      tabs/hadith/         hadith carousel
      tabs/tasbeh/         counter with bead painter
      tabs/radio/          placeholder
      tabs/pray_times/     placeholder
    sura_details_screen/
assets/
  files/quran/             114 text files, one per sura
  files/ahadith/           ahadeth.txt, hadiths separated by #
  images/                  backgrounds, icons and onboarding art
```

## Getting started

```bash
flutter pub get
flutter run
```

No API keys or backend are needed. The app opens on the onboarding screen, and the sura text and hadiths load from the files in `assets/files/`.

## Screenshots

> Add your screenshots here. Suggested set, one image each:

- Onboarding page
- Quran tab, sura list with search
- Most recent suras row
- Sura details
- Hadith carousel
- Tasbeh counter

## Notes

- The Radio and Pray times tabs are placeholders and show an empty screen.
- A splash screen exists in the project, but the app starts on onboarding, so the splash is not shown.
- Light and dark themes are both defined, but `themeMode` is fixed to light in `my_app.dart`.
