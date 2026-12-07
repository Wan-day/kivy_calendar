# Kivy Calendar

An Android calendar app written in Python with Kivy. It works on the
calendars that are already on your phone: every event it creates or changes
is saved in the phone's calendar store, and Android's account sync carries it
to Google Calendar (or whichever account the calendar belongs to). The app has
no server, no sign-in and no internet permission.

Version **1.0.0**. Changes per version are in [CHANGELOG.md](CHANGELOG.md).

## Features

- **Three views.** A list of events grouped by day, a week grid and a month
  grid, switched under the header. The list has a name filter, From and To
  date chips and a sort; an event in progress is marked **Now**.
- **Week view.** Monday to Sunday, an all-day strip, a 24-hour grid that opens
  at 07:00, overlapping events side by side and a line at the current time.
  Tap an empty slot to start an event there.
- **Month view.** A Monday-first grid with event chips; "+N" opens that week.
  Tap a day to start an event at 09:00.
- **Create, edit, move and delete events** in any phone calendar that accepts
  them. Moving an event to another calendar is a matter of picking it in the
  form.
- **Repeating events.** Daily, weekly, monthly and yearly rules, or a custom
  rule: every N days, weeks, months or years, on chosen weekdays, ending on a
  date or after N times. Changing or deleting an occurrence asks whether it
  applies to this event, this and following events, or all events. Rules set
  in other apps that the form cannot show are kept as they are.
- **All-day events and time zones.** Each start and end can have its own
  time zone; new events start in the phone's zone.
- **Suggest a free time** fills in the first free slot in the next 7 days,
  based on the events on the phone.
- **Sync** asks Android to sync the phone's calendar accounts now, then
  reloads. Events with a change that has not reached the account yet show
  "Not synced yet".

The app reads events from a year back to a year ahead.

## Install

The app is sideloaded; it is not on Google Play. Each release has a signed
APK named `kivycalendar-<version>-arm64-v8a.apk` on the GitHub Releases page
of this repository.

1. On the phone, open the repository's Releases page and download the APK of
   the latest version.
2. Open the downloaded file. Android asks you to allow installs from that
   source (your browser or file manager). Allow it, then install.
3. Open Kivy Calendar and allow calendar access when it asks. If you refuse,
   the app offers to open its settings page so you can allow it later.

Requirements: Android 8.0 or newer on a 64-bit ARM phone.

To update, install the newer APK the same way; it installs over the old one.
If you installed a debug build from a computer before, uninstall it once
first: release builds are signed with a different key, so Android refuses to
install them over a debug build. Your events live in the phone's calendar and
are not affected; only the app's own settings are reset.

## Permissions and privacy

| Permission | Why |
| --- | --- |
| `READ_CALENDAR` | Show the events and calendars on the phone |
| `WRITE_CALENDAR` | Create, change and delete events |
| `READ_SYNC_STATS` | Let Sync wait until Android has finished syncing (granted at install, no prompt) |

The app has no internet permission and sends nothing anywhere. Uploading
changes to your accounts is done by Android's own account sync, the same way
as for any other calendar app.

## Known limitations

- The week and month grids show times in the phone's time zone; the list
  shows each event in its own zone.
- One occurrence of a repeating event cannot be moved to another calendar;
  a whole series can.
- Only 64-bit ARM phones are supported. One APK for several architectures is
  not possible with the current python-for-android.
- The APK includes `setuptools`, which the app does not use.
- iOS, Google Play, widgets, notifications and reminders are not planned yet.

## Building from source

The Android build uses Buildozer and python-for-android. The setup, build
commands, a test calendar for the emulator and how the app writes to the
phone's calendar store are in [android/README.md](android/README.md). Signed
release builds and the release workflow are in
[docs/releasing.md](docs/releasing.md).

```sh
android/build.sh            # debug APK for phones -> android/bin/
android/build.sh android release   # signed release APK (needs the release key)
```

## Desktop build

The same screens also run on a computer as a Kivy client of a self-hosted
FastAPI backend that talks to Google Calendar. It is used to test the screens
without a phone and is not released. Setup, configuration, the backend API and
Docker deployment are in [docs/desktop.md](docs/desktop.md).

## Repository layout

| Folder | What it holds |
| --- | --- |
| `shared/src/` | Calendar logic both builds use: `core` (errors, config, SQLite helper), `domain` (event and calendar models, time zones, repeat rules), `slots` (free-slot search) and `calendar_provider` (the provider interface). |
| `client/src/` | The Kivy app: screens, theme and widgets, and the HTTP client for the desktop backend. |
| `android/` | Android build: `buildozer.spec`, `build.sh`, entry point, icon and splash assets, and `src/phone_calendar` (reads and writes the phone's calendar). |
| `backend/src/` | Desktop backend: FastAPI API, Google Calendar provider and OAuth helper, sync service, cache, retry queue. |
| `tests/` | Tests for `shared` and `backend`. Client tests are in `client/tests/`, Android tests (with a fake calendar store) in `android/tests/`. |
| `docker/` | Dockerfile and Compose file for the backend. |
| `docs/` | [Architecture](docs/architecture.md), [releasing](docs/releasing.md) and the [desktop build](docs/desktop.md). |

## Development

Install the packages with the test and lint tools, then run the checks from
the repository root:

```sh
python -m pip install ./shared ./backend pytest httpx mypy ruff
pytest
ruff check .
mypy shared/src backend/src tests
(cd client && mypy src)
(cd android && mypy src)
```

Client tests need a display. CI runs them under a virtual X server:

```sh
python -m pip install ./client pytest
cd client && SDL_VIDEODRIVER=x11 LIBGL_ALWAYS_SOFTWARE=1 KIVY_NO_ARGS=1 KIVY_NO_CONSOLELOG=1 xvfb-run -a -s "-screen 0 1280x1024x24" pytest
```

`.github/workflows/ci.yml` runs ruff, mypy, the backend and client tests and
a Docker image build on pushes to `main` and on pull requests.
`.github/workflows/release.yml` builds, signs and publishes the APK when a
`vX.Y.Z` tag is pushed.

## Tech stack

- Python 3.14, Kivy 2.3.1
- Buildozer and python-for-android 2026.05.09 (Android build)
- Android `CalendarContract` through pyjnius
- FastAPI, Google Calendar API v3 and SQLite (desktop backend)
- GitHub Actions, Docker

## License

MIT, see [LICENSE](LICENSE).
