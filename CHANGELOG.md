# Changelog

All notable changes to Kivy Calendar. Versions follow the rules in
`AGENTS.md` (Versioning); planned versions are in `ROADMAP.md`.

## [Unreleased]

## [1.0.0] - 2026-12-07

First release for everyday use on Android, after a week of daily use of 0.7.1
on real phones turned up no blocking bugs. The app is the same as 0.7.1.

- The README is rewritten for users of the Android app: features, install,
  permissions and known limitations. The desktop and backend reference moved
  to `docs/desktop.md`.

## [0.7.1] - 2026-11-27

- On Android the app no longer turns slightly grey after the keyboard
  closes. Android drew its default focus highlight over the whole app once
  keys were typed (Enter, a hardware keyboard); it is now turned off.
- The custom repeat dialog moves above the keyboard while the interval or
  the number of times is typed, so Cancel and Done stay reachable, and the
  numbers sit in the middle of their boxes.
- The Repeat row uses the free width of the form, so rules like "Every week
  on Mon, Fri, 6 times" are no longer cut off.

## [0.7.0] - 2026-11-26

- On Android, events can repeat. The event form has a Repeat row with
  everyday rules (every day, every week on the start's weekday, every month
  on its day or nth weekday, every year) and a custom dialog: every N days,
  weeks, months or years, chosen weekdays, ending on a date or after N times.
- Saving or deleting an occurrence of a repeating event asks which
  occurrences it applies to: this event, this and following events, or all
  events. A new rule or another calendar is offered only for the last two.
- Repeating rules set in other apps that the form cannot show are kept
  unchanged.
- Changed occurrences show their series' rule, so "This and following" and
  "All events" start from it.
- Works around two Android 16 calendar quirks found on a phone: a series that
  has not synced yet loses all its occurrences once it has an exception (the
  app leaves the occurrence out with `exdate` instead), and an update to a
  series' times without its rule collapses it to one event.
- The desktop backend still changes one occurrence at a time; its form is
  unchanged.

## [0.6.1] - 2026-11-26

- On Android the app reads events from a year back to a year ahead instead of
  30 days back to 180 days ahead, so the week and month views show older and
  later events.

## [0.6.0] - 2026-11-26

- Release builds are signed APKs, not Google Play bundles
  (`android.release_artifact = apk`), so they can be installed directly.
- Pushing a tag `vX.Y.Z` runs `.github/workflows/release.yml`: it builds the
  arm64-v8a APK, signs it with the release key from the repository secrets,
  checks the signature and publishes it on GitHub Releases with the
  CHANGELOG notes. Run by hand, it is a dry run that only uploads the APK.
- New `docs/releasing.md` (release key, signed builds, publishing, backend
  deploy) and `docs/architecture.md`, and an "Install on Android" section in
  the README.

## [0.5.2] - 2026-11-26

- The event list opens much faster with many events: it builds only the cards
  near the screen and adds the rest while scrolling. With 1,000 events the list
  fills in about 0.1 s on desktop instead of 3 to 7 s.
- Reading the phone's calendar makes one call per value instead of two, which
  cuts the read of 1,000 events by about a third.
- `scripts/bench_list.py` times each stage of loading 1,000 events on desktop.

## [0.5.1] - 2026-11-26

- App icon: three week columns of event blocks with a coral "now" line, on a
  white tile. Android 8+ launchers get an adaptive icon that fits round and
  squircle masks.
- Splash screen: the icon and "Kivy Calendar" on the app's light background.
  Android 12+ shows its own launch screen in the same colour first.
- The Back button steps back instead of closing the app: it closes an open
  dialog, then an open dropdown, then the keyboard, then the event form. On
  the main screen it moves the app to the background without stopping it.
  Escape on desktop does the same, except it never leaves the app.
- The on-screen keyboard no longer covers the focused field in the event form;
  the form shrinks above the keyboard and scrolls the field into view.
- Coming back to the app redraws the screen and reloads the events.
- On Android the window always uses the device size.

## [0.5.0] - 2026-11-25

- A List | Week | Month switcher under the header. List stays the default.
  The views slide (0.3 s), and the header is the same in all three.
- The From and To date chips and the sort are in the List view. The plain
  "N events" count is hidden in every view; errors and notices still show.
- Week view: Monday to Sunday with previous, next and Today buttons, an
  all-day strip, and a 24-hour grid that opens at 07:00 (and goes back to
  07:00 when the week changes). Drag to scroll: the grid follows the finger,
  stops at 00:00 and 24:00, and does not coast after release. Events show in
  their calendar colours, side by side when they overlap, with titles that
  wrap and are cut off rather than shortened with "…". A line marks the current
  time and is redrawn every minute.
- Tap an event in the week or month view to open it. Tap an empty week slot to
  start a new event there (rounded down to 30 minutes). A drag never opens or
  creates anything.
- Month view: a Monday-first month grid that also shows days of the
  neighbouring months, in lighter colours. Day numbers sit at the top, event
  chips are cut off to fit, and "+N" appears when more do not fit. All weeks
  fit above the New event button, and Today lines up with the arrows. Tapping
  "+N" opens that week in the week view. Tap empty space in a day to start a
  new event that day at 09:00.
- The week and month views show times in the device's local time zone (the
  list keeps each event's own zone). The name filter applies. On Android, only
  the loaded window (30 days back to 180 days ahead) has events.
- The event form can open pre-filled at a start time (used by taps on the
  grids). A tap in a daylight-saving gap moves forward an hour.
- The event form slides in and out (0.3 s, ease-out) and opens at the top.
  Focus and selection handles are cleared when it closes. Fixed: on phones,
  the Title and Notes fields could stop taking focus (no keyboard) after a
  repeating event had been opened read-only.
- Saving slides back to the list without stalling; the list is redrawn once
  the slide ends.
- The list and the event form scroll without bounce and do not run away on
  slow frames.
- The New event button's shadow is light blue.
- The Android APK is built for arm64-v8a phones by default.
  `APP_ANDROID_ARCHS=x86_64 android/build.sh` builds it for the emulator; one
  APK with both is not possible yet. Checked on a real phone (Nothing Phone
  (3a), Android 15) and on the emulator.
- Works on desktop and Android.

## [0.4.0] - 2026-11-24

- The Sync button on Android asks Android to sync each phone account that has
  calendars, then reloads the list when the sync is finished (or after 30
  seconds). Calendars that are only on the phone (LOCAL) are skipped. A failed
  sync shows a readable error.
- After saving or deleting on Android, the list says "Saved on the phone.
  Android syncs it to your account." (or "Deleted on the phone. ...").
- Event cards whose change has not reached the account yet show a "Not synced
  yet" tag. Calendars that are only on the phone never show it.
- The APK also requests READ_SYNC_STATS (granted at install, no prompt) so
  Sync can wait for Android's sync to finish.
- Desktop is unchanged.

## [0.3.0] - 2026-11-24

- Android saves to the phone's calendar: create, edit and delete single
  events, and move them to another calendar by picking it in the form.
  Saving the same new event twice keeps one copy. All-day events and each
  end's time zone are stored the way Android expects.
- Occurrences of repeating events open read-only on Android, with a note to
  edit them in the phone's calendar app.
- The calendar and time-zone dropdown rows scale with screen density, and the
  All day switch fades when it is locked.
- The delete dialog says the event will be deleted from your calendar (it no
  longer names Google Calendar).

## [0.2.0] - 2026-11-24

- Android reads the phone's own calendars. On first start the app asks for
  calendar access (a screen with Allow access, and Open app settings after a
  refusal), then lists the events of every visible calendar on the phone from
  30 days back to 180 days ahead. Recurring events show as separate
  occurrences; cancelled ones and hidden calendars are left out.
- The calendar dropdown offers the phone calendars that accept new events,
  and "Suggest a free time" works from the phone's events.
- New events start in the phone's time zone on Android.
- Saving on Android shows "not available yet" until 0.3.0.
- The APK requests `READ_CALENDAR` and `WRITE_CALENDAR`.

## [0.1.1] - 2026-11-24

- Layout sizes scale with screen density: every fixed pixel size in the
  screens and theme (heights, widths, padding, spacing, corner radii, icon
  sizes and stroke widths) is in `dp`, so on phones text fits its rows and
  buttons. Desktop (density 1) looks the same.
- `android/build.sh` removes old APKs before building, so `android/bin/`
  holds only the current one.

## [0.1.0] - 2026-11-24

- The screens talk to a `CalendarService` interface. The HTTP `BackendClient`
  is the desktop implementation; `InMemoryCalendarService` keeps events in
  memory with sample data and needs no backend. Desktop can use it with
  `KIVY_CALENDAR_SERVICE=memory`; without a backend token the error now says
  so.
- Android build (`android/`): `buildozer.spec`, `build.sh` and an entry point.
  A debug APK for x86_64 builds with python-for-android 2026.5.9 (Python
  3.14.2, Kivy 2.3.1, pydantic 2.12.3) and runs on the emulator with sample
  events; the shared calendar models import on the device.
- Known issue: on phones, layout sizes are not scaled by screen density, so
  text overflows its boxes (fix planned for 0.1.1).

## [0.0.3] - 2026-11-24

- Saving an event while Google is unreachable on an empty list now shows the
  "will sync automatically" notice instead of "No events yet".
- Creating an event that names an occurrence of a recurring series is
  rejected with `invalid_argument` (HTTP 400) instead of inserting a separate
  event in Google; occurrences are edited with an update.
- The new-event form's default start and end are always real times in the
  zone, also on daylight-saving change nights.
- The Kivy client type-checks with mypy (Kivy imports ignored), and CI runs
  it.

## [0.0.2] - 2026-11-24

- The main screen shows the app version next to the "Calendar" title.

## [0.0.1] - 2026-11-24

First tracked version: the self-hosted desktop app as merged in #30.

- Backend: FastAPI API behind a bearer token, Google Calendar provider with
  calendar list, events and moves, write-through sync service, SQLite cache,
  durable retry queue with a background worker, free-slot search, OAuth
  refresh-token helper.
- Client: Kivy app in a light-blue theme with the Inter font; event list
  grouped by day with name and date filters, sort, Sync and Refresh; add and
  edit form with calendar and time zone dropdowns, a month date picker, an
  hour-and-minute time sheet, "Suggest a free time" and delete confirmation.
- Layout: shared calendar logic in `shared/`, backend in `backend/`, client in
  `client/`, placeholder for the planned Android build in `android/`.
- Deployment and CI: Docker Compose for the backend; GitHub Actions runs ruff,
  mypy, backend and client tests, and a Docker build.
