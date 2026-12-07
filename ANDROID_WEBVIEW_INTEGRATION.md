# Android WebView Integration (RONiLifeOS)

This build is intended to run as a web project inside the RONiLifeOS v1.1.0 host. The original
Personal Life OS ZIP and the original RONiLifeOS folder are not modified.

## Build and host

1. Build the Vite app with `vite build`. The Vite `base: "./"` setting keeps generated asset URLs
   relative, which is required when the host serves a project from its own WebView origin.
2. Package the generated `dist` contents with `index.html` at the archive root and add a root
   `manifest.json` containing `{"id":"personal-life-os","entryPoint":"index.html"}`.
3. Import that ZIP as a new Web project through RONiLifeOS's project import flow. This creates a
   separate user project; it does not replace the host app's Splash, Bootstrap, or default project.
4. Open the imported app through RONiLifeOS `ProjectActivity`. Native APIs require an active
   project runtime; opening the files in a normal browser does not provide native functionality.

## Bridge contract

The web app detects `window.NativeRuntimeBridgeClient.call(action, payload)` and uses the host's
documented bridge actions:

- `notification.post` for a reminder that becomes due while the app is open.
- `notification.schedule` and `notification.cancelScheduled` for reminders scheduled with the
  host's native AlarmManager implementation.
- `notification.permission` to read permission status; `device.openAppSettings` opens host app
  settings when the user chooses Enable.
- `device.vibrate`, `theme.*`, `device.copyToClipboard`, and `device.shareText` as already wired by
  the web app.

The bridge helper sets a request timeout, handles rejected calls, and keeps the browser fallback.
Reminder IDs are converted to stable project notification keys. Only those keys are recorded in
`localStorage` under `personal-life-os.native-reminder-keys.v1` so later edits can cancel/update
the matching scheduled notification. Existing IndexedDB records are not migrated or cleared.

## Permission and behavior

Notification permission is controlled by Android. The web app reads the permission state through
the bridge and opens Android app settings only after the user chooses Enable. If permission is
denied or the native bridge is unavailable, native delivery is not claimed; browser fallback is
used where supported. The in-page timers only update the visible UI and do not provide background
delivery.

RONiLifeOS documentation notes that exact delivery requires the host to have
`SCHEDULE_EXACT_ALARM`; otherwise scheduled delivery can be inexact. The inspected host source
persists and restores scheduled notifications when its notification service initializes. Its
manifest shows a boot receiver for automation alarms, but no notification-specific boot receiver;
therefore notification rescheduling after a device reboot is not confirmed by this audit. A real
device/emulator is required to verify permission prompts, Doze behavior, reboot recovery, and
delivery timing.

## Data and privacy

Reminder titles and bodies are passed to the host's notification service so Android can deliver
them when the WebView is closed. The host's default private notification visibility applies.
Users who do not want reminder text in Android notifications can turn off reminders in Settings.
