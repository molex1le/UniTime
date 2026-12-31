<p align="center">
  <img src="docs/icon.png" width="96" alt="UniTime">
</p>

<h1 align="center">UniTime</h1>

<p align="center">
  <b>The BSUIR timetable in your pocket.</b><br>
  An open-source Android app for students of the Belarusian State University of Informatics and Radioelectronics: next class on the lock screen, widgets, deadlines, shared free time with friends, and the IIS student account.
</p>

<p align="center">
  <a href="https://github.com/molex1le/UniTime/releases/latest"><b>Download the latest version</b></a> · Android 8.0+ · free, no ads · <a href="README.ru.md">Русская версия</a>
</p>

<p align="center">
  <img src="docs/screenshots/today.jpg" width="19%" alt="Today">
  <img src="docs/screenshots/feed.jpg" width="19%" alt="Class feed">
  <img src="docs/screenshots/lesson.jpg" width="19%" alt="Class details">
  <img src="docs/screenshots/friends.jpg" width="19%" alt="Friends">
  <img src="docs/screenshots/profile.jpg" width="19%" alt="Student account">
</p>

## Features

- **Timetable:** next class in a notification and on the lock screen, class feed until the end of the semester, subgroups, exams, search by group and teacher
- **Widgets:** next class, today's classes, deadlines, days until exams
- **Deadlines:** labs, essays and tests by subject, with reminders
- **Friends:** see where a friend is now and when you are both free
- **IIS account:** grades, average score, absences, notifications about changes
- **More:** light, dark and AMOLED themes, Google Calendar export, timetable change alerts, in-app updates

## Privacy

- Data comes from the university API at `iis.bsuir.by`. The project has no servers of its own.
- Your IIS login and password are sent only to `iis.bsuir.by`. If you choose to save the password, it is stored encrypted on the phone, with the key in Android Keystore.
- No analytics, no ads.

## Build

Kotlin and Jetpack Compose, no third-party runtime libraries beyond AndroidX. Requires JDK 17+ and the Android SDK.

```bash
./gradlew testDebugUnitTest assembleDebug
```

Every push to `main` and every pull request is tested by GitHub Actions. Pushing a version tag builds a signed APK and publishes a release.

## Contributing

Found a bug or have an idea? Open an [issue](https://github.com/molex1le/UniTime/issues), in Russian or English. Pull requests are welcome; for larger changes, please open an issue first.

## License

[MIT](LICENSE)

UniTime is an unofficial app and is not affiliated with BSUIR.
