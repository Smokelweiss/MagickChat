# Privacy

MagickChat is a local desktop client. It has no MagickChat account, no
telemetry and no analytics server.

## What is stored on this computer

Everything lives in `%APPDATA%\MagickChat` (the profile may be migrated from the
old LightChat folder on first launch):

| File / folder | Contents |
|---|---|
| `preferences.json` | window position, palette, toggles, update setting |
| `widgets.json` | OBS overlay layout |
| `chat-auth.json`, `chat-oauth.json` | platform tokens, encrypted with Windows DPAPI (`safeStorage`) |
| `chat-accounts.json` | account names and capability flags, no tokens |
| `cache/` | downloaded emotes and badges |
| Chromium profile files | cookies and local storage of the embedded pages |
| signed-in browser partitions | only for platforms where the user chose to sign in inside MagickChat |

Daily message counters (counts and unique logins, capped at 4000 logins per day
for 60 days) are kept in the Chromium local storage of the app. They never
leave the computer.

## What goes over the network

- Connections to the chat platforms the user adds, using that platform's own
  protocol (IRC, WebSocket, HTTP polling or a signed-in page).
- Image downloads for emotes and badges from the platform CDNs.
- The update check to the HTTPS feed configured at build time; it sends the
  current version and receives `latest.yml`. No identifiers are attached.
- Nothing else. There is no crash upload and no usage reporting.

## Local widget server

The OBS overlay server listens only on `127.0.0.1` and rejects cross-site
browser requests. It has no access to credentials; it serves the overlay page
and the live chat stream that the user explicitly added to OBS.

## Deleting data

Quit MagickChat and delete `%APPDATA%\MagickChat`. Uninstalling the application
keeps this folder by design so a reinstall does not lose settings; use the
command above for a full wipe. Signed-in browser partitions are inside the same
folder.
