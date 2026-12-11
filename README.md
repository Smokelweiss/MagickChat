<div align="center">

<img src="docs/images/avatar.png" width="112" alt="MagickChat app icon">

# MagickChat

**Every chat you watch — in one window.**

One native Windows app for Twitch, YouTube, Kick, VK Play Live, Telegram, Discord and forty more chats: one feed, an OBS widget constructor, a see-through window for VR, donation alerts and a stats page. No account, no telemetry.

[Download](#install) · [OBS widgets](#obs-widgets) · [VR chat](#vr-chat) · [Platforms](#platforms) · [Privacy](#privacy)

<sub>English · [Русский](README.ru.md) · [Українська](README.uk.md)</sub>

<img src="docs/images/chat.png" width="360" alt="MagickChat chat feed combining several platforms in one list">

</div>

## Why MagickChat

- **Six tabs became one window.** Twitch, YouTube and Kick side by side — every channel keeps its own emotes, badges and colours, and the tab strip splits them per platform when you want that.
- **Built for chat that never stops.** 7TV, FrankerFaceZ and BetterTTV sets load per channel, emote spam collapses into one counter, `!commands` can be hidden, and the feed holds still while you read a line.
- **Nothing locked behind an account.** Anonymous reading works out of the box. Signing in adds sending and moderation, and nothing else.
- **Overlays without a bot.** A widget constructor plus a local overlay server: add a Browser Source in OBS, paste the link, done.
- **Donations land in the same list.** DonationAlerts, Streamlabs, StreamElements, DonatePay, Boosty and ten more arrive as their own rows, next to the chat they answer.
- **Your data stays here.** No account, no analytics server, no traffic beyond the platforms you connected.

## Inside the feed

- **Per-message menu.** Right-click to reply, copy, multi-select or read the message aloud; on Twitch also timeout, ban and delete. Anything can be hidden locally.
- **Combos and commands.** Identical lines and emote-only spam fold into a single row with a counter; commands can be hidden or shown as their own kind.
- **Search and filters.** Search text and nicks, filter by platform, channel or member group, and jump between channels with the tab strip.
- **Readable by design.** Four palettes, adjustable density, nick colours, timestamps, badges and emoji size, plus reduced-motion mode. The layout remembers itself.
- **Stats you can keep.** Viewers, messages, active members and messages per minute, an hour graph, 7- and 30-day periods, and CSV export.
- **Desktop behaviour, not a web page.** Always-on-top, tray, autostart, native snapping, and every page (stats, settings, connections, members) detachable into its own window.

<img src="docs/images/stats.png" width="760" alt="MagickChat statistics page with counters, an hour graph and CSV export">

## OBS widgets

<img src="docs/images/widgets.png" width="860" alt="MagickChat widget constructor with a transparent canvas, element palette and inspector">

A real constructor, not a settings file. Place chat feed, last message, viewers, stream timer, clock, countdown, date, text, divider or socials on a transparent canvas, then arrange them for 420×720 or 1920×1080.

- **Snap, grid and zoom** from 25% to 200%, eight resize handles per element, an inspector for every property.
- **Transparent by design.** The canvas shows a checkerboard; the overlay ships only what you placed.
- **One link per scene.** The **Link** button puts `http://127.0.0.1:9735/w/<id>` on the clipboard — that is your Browser Source URL.
- **Loopback only.** The server answers on `127.0.0.1` and refuses cross-site requests. It never touches your tokens.

## VR chat

Chat does not have to sit in a flat rectangle on top of your game. **VR chat** opens a portrait, frameless, transparent window that floats over your VR desktop — Virtual Desktop, the SteamVR desktop view, or anything fullscreen where an opaque box would ruin the picture. It keeps the feed and your own messages readable without cutting a hole in the scene.

Nothing to fight with: no frame, no background, no taskbar entry. Drag it with the left button, right-click to close, and scale the type from 75% to 200% to match how far you actually sit.

## Platforms

<img src="docs/images/platforms.png" width="360" alt="MagickChat platform picker listing connectors">

The picker lists only connectors that actually read chat:

- **44 chat platforms** — Twitch, YouTube and Shorts, Kick, VK Play Live, Telegram, Discord, TikTok, GoodGame, Rutube, Odysee, Niconico, Rumble, Bilibili, CHZZK, SOOP, Steam, OK, Picarto, Owncast, TwitCasting, Huya and more.
- **15 donation services** — DonationAlerts, DonatePay, Streamlabs, StreamElements, DonateStream, Donatty, DonateX, IhaqDonate, TipeeeStream, Boosty, Donatik, Donatello, Sponsr, Buy Me a Coffee, GoFundMe.

## Settings

<img src="docs/images/settings.png" width="760" alt="MagickChat settings page">

Everything in one page: density, palettes, nick colours, combo merging, emoji and badges, timestamps, animations, always-on-top, tray, autostart, sound and text-to-speech, VR sizing, widget templates and the update channel. The interface ships in **English, Ukrainian and Russian**.

## Install

Download the latest build from
**[MagickChat Releases](https://github.com/Smokelweiss/MagickChat/releases)**:

| File | Use it if you want… |
| --- | --- |
| `MagickChat-Setup-0.1.1-x64.exe` | A normal install with Start-menu and desktop shortcuts, plus automatic updates |
| `MagickChat-Portable-0.1.1-x64.exe` | A single file you can run from anywhere, no install |

- **No administrator rights.** The installer writes to your user profile.
- **Updates apply on restart.** Background checks, with a status line in Settings → Updates.
- **Verify the download.** `SHA256SUMS.txt` sits next to every release:

```powershell
Get-FileHash .\MagickChat-Setup-*.exe -Algorithm SHA256
```

### SmartScreen

The build is not code-signed — a trusted certificate for freeware is not available, and a self-signed one does not remove the warning. On first launch Windows may show **"Windows protected your PC"**:

1. Click **More info**.
2. Click **Run anyway**.
3. Compare the SHA-256 with `SHA256SUMS.txt` before you run it.

## Requirements

| | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 (1809+) x64 | Windows 11 x64 |
| CPU | 2 cores, x64 | 4 cores |
| RAM | 4 GB | 8 GB |
| Disk | 350 MB | 1 GB (profile and emote cache) |
| Network | internet for the platforms | stable 5 Mbps |

No dedicated GPU is required; Chromium hardware acceleration is on by default.

## Privacy

Everything stays on your computer. The profile lives in `%APPDATA%\MagickChat`: preferences, widget layouts, and platform tokens encrypted with Windows DPAPI. There is no MagickChat account, no telemetry and no analytics server. Full details: [`docs/PRIVACY.md`](docs/PRIVACY.md).

## License

MagickChat is **proprietary freeware**. You can download and use it for free, including while streaming and creating content. You may not redistribute, modify, reverse-engineer or bundle it. See [`LICENSE`](LICENSE); third-party components are credited in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

---

<div align="center">

**MagickChat** · proprietary freeware · Windows 10/11 x64

</div>
