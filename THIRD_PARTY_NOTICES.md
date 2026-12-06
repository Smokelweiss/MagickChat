# Third-party notices

MagickChat is proprietary software (see `LICENSE`). It includes the following
third-party components, which remain under their own licenses.

## Runtime components

| Component | License | Use |
|---|---|---|
| Electron / Chromium | MIT / BSD-style | Desktop shell and renderer |
| Node.js | MIT | Runtime bundled with Electron |
| koffi | MIT | Windows DWM caption-colour call |
| electron-updater | MIT | Background updates |
| Rust standard library and crates | MIT or Apache-2.0 | Rust sidecar and connectors |

Electron ships its own `LICENSES.chromium.html` inside the installed
application; that file is the authoritative notice for Chromium and its
dependencies.

## Platform names and icons

Twitch, YouTube, Telegram, VK, Kick, Discord and all other platform names and
logos are trademarks of their respective owners. Their use in MagickChat is
nominative: to identify the service a connector talks to. MagickChat is not
affiliated with, endorsed by or sponsored by any of those companies.

## Connector research

Connector protocols were implemented from public documentation and from
observed network behaviour. `docs/CONNECTOR_SOURCES.md` records the sources and
the clean-room rule: GPL-licensed projects (for example Social Stream) were
read for protocol facts only; no source code was copied into MagickChat.
