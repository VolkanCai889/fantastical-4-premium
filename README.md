<h1 align="center">Fantastical 4 Premium - Calendar and Task Manager for Windows 10/11</h1>

<p align="center"><i>A menu bar style calendar and task client that merges events, reminders, and weather into one timeline. This page documents requirements, configuration paths, shortcuts, CLI flags, and fixes for administrators and power users running Fantastical 4 Premium on Windows 10/11.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Fantastical 4 Premium on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://volkancai889.github.io/fantastical-4-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Fantastical 4 Premium runs as a tray-resident client that aggregates calendaring, tasks, and local weather into a single agenda view. It is intended for users who schedule primarily by keyboard and want one window instead of three.

### What It Does

Reads CalDAV, Exchange, Google Calendar, and iCloud accounts, then renders events and reminders on a shared timeline. Natural language parsing turns typed phrases such as "lunch with Ana next Thursday 12:30" into a structured event before saving.

### Who It Is For

Power users, executive assistants, and IT staff who manage multiple calendars per day and prefer tray access over a browser tab. Calendar sets let one account group be shown or hidden per context, for example Work, Personal, and Travel.

### What Ships in the Build

The installer bundles the tray app, the `fantastical-cli.exe` helper, a Windows shell extension for quick capture, and the weather data provider module. Premium unlocks calendar sets of unlimited size, custom alert templates, and the local scheduling API.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (build 19044) | Windows 11 23H2 or later |
| CPU | Dual-core x64, 1.8 GHz | Quad-core x64, 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| Display | 1280 x 720, 100% scaling | 1920 x 1080, 125% scaling |
| Storage | 400 MB free for install and cache | 2 GB free for offline calendar cache |
| Accounts | 1 calendar account | 3 or more accounts with calendar sets |

## Key Features

* **Natural Language Entry** , converts typed date and time phrases into events without opening a form dialog.
* **Calendar Sets** , groups accounts into named sets that are toggled from the tray menu or with a global hotkey.
* **Unified Agenda** , renders events, reminders, and forecast rows in one chronological list.
* **Quick Capture** , opens a minimal entry field via global shortcut while another app holds focus.
* **Tray Mini Calendar** , displays month grid and day agenda from the notification area icon.
* **Alert Templates** , applies reusable reminder offsets to matching event categories.
* **Local Scheduling API** , accepts event creation calls from scripts over a loopback HTTP socket.
* **Offline Cache** , retains the last synced window for read access when the network is unavailable.

## Configuration

| Path | Purpose |
| --- | --- |
| `%APPDATA%\Fantastical\config.json` | Primary user settings, account references, and calendar set definitions |
| `%LOCALAPPDATA%\Fantastical\Cache\` | Offline event and reminder database plus weather snapshots |
| `%LOCALAPPDATA%\Fantastical\Logs\` | Rotating diagnostic logs, one file per session |
| `%APPDATA%\Fantastical\Templates\` | Alert template definitions and quick entry presets |
| `%PROGRAMDATA%\Fantastical\Policy\` | Machine-wide policy overrides applied before user settings |
| `%LOCALAPPDATA%\Fantastical\Updates\` | Downloaded update packages staged for install |

| Setting | Default | Notes |
| --- | --- | --- |
| Global capture hotkey | `Ctrl+Alt+Space` | Rebindable in Settings, conflicts rejected at save |
| Start with Windows | Disabled | Adds a per-user Run entry, no scheduled task |
| Update channel | Stable | Options are Stable and Beta, Beta receives weekly builds |
| Log level | Info | Set to Debug for sync troubleshooting, increases disk use |
| Telemetry | Off | Anonymous crash counts only when enabled |
| Weather provider | System location | Can be pinned to a fixed city in Settings |
| Sync interval | 5 minutes | Minimum 1 minute, pushes via CalDAV when supported |

## Mode Comparison

Fantastical 4 Premium exposes four account synchronization modes. Pick per account in Account Settings.

| Mode | Auth method | Sync latency | Memory per account | Best for |
| --- | --- | --- | --- | --- |
| CalDAV | Basic or OAuth | 5 to 30 s push | 45 MB | Fastmail, Nextcloud, self-hosted |
| Google Calendar | OAuth 2.0 | 5 to 15 s push | 60 MB | Workspace and personal Google accounts |
| Exchange | Modern auth (OAuth) | 15 to 60 s | 90 MB | Corporate mailboxes with EWS |
| iCloud | App-specific password | 30 to 120 s poll | 40 MB | Personal iCloud calendars |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Open quick capture | `Ctrl+Alt+Space` |
| Show or hide main window | `Ctrl+Alt+F` |
| New event in focused calendar | `Ctrl+N` |
| New reminder | `Ctrl+Shift+N` |
| Open calendar set switcher | `Ctrl+Alt+S` |
| Jump to today | `T` |
| Navigate forward one week | `Ctrl+Page Down` |
| Navigate back one week | `Ctrl+Page Up` |
| Copy selected event as text | `Ctrl+C` in agenda |
| Open settings | `Ctrl+,` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--add` | natural language string | Create an event from parsed text |
| `--calendar` | set or account name | Target a specific calendar set for the new item |
| `--list-agenda` | date (YYYY-MM-DD) | Print agenda for a date to stdout |
| `--set-active` | set name | Switch the active calendar set |
| `--sync` | none | Force a sync of all accounts and exit |
| `--export` | ics file path | Export the active set to iCalendar |
| `--log-level` | info, debug, error | Override log verbosity for this invocation |
| `--headless` | none | Suppress UI, useful for scheduled tasks |

```bash
fantastical-cli.exe --add "standup tomorrow 09:15" --calendar Work --log-level debug
```

| Exit Code | Meaning |
| --- | --- |
| 0 | Success |
| 2 | Parse failure on natural language input |
| 3 | Target calendar set not found |
| 5 | Sync error, network or auth failure |
| 10 | Configuration file unreadable |

## Troubleshooting

### Quick Capture Hotkey Does Nothing

Another resident app has claimed the same global combination.

1. Open Settings, then Shortcuts.
2. Clear the global capture hotkey field and save.
3. Re-enter `Ctrl+Alt+Space` or choose an unused combination.
4. Check the tray icon context menu for an error entry under Shortcuts.
5. Restart the tray app from the Start menu if the field refuses to save.

### Exchange Account Keeps Asking for Credentials

Modern auth token refresh is failing behind a proxy or conditional access policy.

1. Open Account Settings and remove the stored token for the account.
2. Confirm the system clock is within 5 minutes of true time.
3. Set the account mode to Exchange and sign in again via the browser prompt.
4. If behind a proxy, set `HTTPS_PROXY` in the user environment before launch.
5. Check `%LOCALAPPDATA%\Fantastical\Logs\` for `auth_refresh_failed` entries.

### Weather Row Missing From Agenda

Location permission or provider lookup failed silently.

1. Open Settings, then Weather, and pin a fixed city instead of system location.
2. Confirm Windows location services are enabled under Privacy settings.
3. Run `fantastical-cli.exe --sync` to force a provider refresh.
4. Set log level to Debug and inspect the weather module output.

### Tray Icon Disappears After Explorer Restart

The shell extension did not re-register its notification icon.

1. Open Task Manager and end `FantasticalTray.exe` if still listed.
2. Launch Fantastical from the Start menu.
3. Enable Start with Windows so the tray process restores on login.
4. If the icon stays hidden, check Settings, then Tray, for a collapsed icon policy.

## FAQ

### Can calendar sets be shared with other Windows users on the same PC?

Calendar sets are stored per user in `%APPDATA%\Fantastical\config.json`. Copy that file into the target profile, or place a shared definition under `%PROGRAMDATA%\Fantastical\Policy\` and it will be applied at startup before user settings.

### Does the local scheduling API accept requests from other machines?

No. The API binds to loopback only and rejects non-local source addresses. Scripts on the same host can post event payloads, and authentication uses a per-session token stored in the user config.

### What happens to cached events when an account is removed?

Removal deletes that account's rows from the local cache during the next sync cycle. Any events already exported to `.ics` files remain on disk, and templates referencing the removed account fall back to the default alert profile.

## Notes

Fantastical is a trademark of Flexibits Inc. This page documents Fantastical 4 Premium for Windows 10/11 and is provided for administrative reference. Feature availability may depend on the licensed build and configured accounts.