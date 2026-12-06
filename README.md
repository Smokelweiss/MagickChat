<div align="center">

# MagickChat

**One window for every chat you watch.**

A native Windows desktop client that puts Twitch, Kick, YouTube, VK Play, Telegram
and dozens of other streams into a single feed — with OBS overlays, donations,
statistics and three interface languages.

[Download](#install) · [Platforms](#platforms) · [Languages](#languages) · [Privacy](#privacy)

<sub>English · [Русский](README.ru.md) · [Українська](README.uk.md)</sub>

![MagickChat feed](docs/images/chat.png)

</div>

## Why MagickChat

- **One feed, many platforms.** Read Twitch and Kick side by side, switch
  between platform tabs, or keep everything in the combined "All channels" view.
- **A real desktop app.** Native tray icon, autostart, always-on-top mode,
  and a frameless VR window for streaming.
- **OBS overlays built in.** A widget constructor plus a local overlay
  server — add chat to your stream without a browser dance.
- **Donations in the same window.** DonationAlerts, Streamlabs, StreamElements,
  DonatePay, Boosty and more, next to the chat they belong to.
- **No account.** Nothing to sign up for, no telemetry, no analytics server.
  Anonymous reading works out of the box; signing in is optional.
- **Three languages.** English (default), Ukrainian and Russian — the whole
  interface, switchable at any time.

## Platforms

![Platform picker — every connector in one grid](docs/images/platforms.png)

The build ships **91 platforms**:

| Kind | Count | What it means |
| --- | --- | --- |
| Live connectors | 59 | Real chat and donation protocols, tested against the services |
| Browser-driven | 3 | Pages read through an embedded browser view |
| Honest stubs | 29 | Listed, but the service has no usable chat API — the UI says so instead of pretending |

Chat connectors include Twitch, YouTube, YouTube Shorts, Kick, VK Play Live,
TikTok, Telegram, Discord, Odysee, Niconico, Rumble, GoodGame, WTV, VK Play,
VK Video Live, Bilibili, CHZZK, SOOP, Velora, VPZone, Rutube, Loco, Steam,
OK, Parti, Picarto, FC2 Live, Owncast, TwitCasting and more. Donation
connectors include DonationAlerts, DonatePay, Streamlabs, StreamElements,
DonateStream, Donatty, DonateX, IhaqDonate, TipeeeStream, Boosty, Donatik,
Donatello, Sponsr, Buy Me a Coffee and GoFundMe.

> A connector is only listed as live when it actually works. Platforms without
> a public chat surface are shown as stubs, not fake connections.

## Install

Download the latest build from
**[MagickChat Releases](https://github.com/Smokelweiss/MagickChat-Releases/releases)**:

| File | Use it if you want… |
| --- | --- |
| `MagickChat-Setup-1.0.0-x64.exe` | A normal install with Start-menu and desktop shortcuts, plus automatic updates |
| `MagickChat-Portable-1.0.0-x64.exe` | A single file you can run from anywhere, no install |

- **No administrator rights.** The installer puts the app in your user profile.
- **Updates apply on restart.** Background checks, a status line in
  Settings → Updates.
- **Verify the download.** `SHA256SUMS.txt` sits next to every release:

```powershell
Get-FileHash .\MagickChat-Setup-1.0.0-x64.exe -Algorithm SHA256
```

### SmartScreen

The build is not code-signed — a trusted certificate for freeware is not
available, and a self-signed one does not remove the warning. On first launch
Windows may show **"Windows protected your PC"**:

1. Click **More info**.
2. Click **Run anyway**.
3. Compare the SHA-256 with `SHA256SUMS.txt` before you run it.

## Languages

The interface ships in English (default), Ukrainian and Russian. Pick one in
Settings; it applies to every window — the tray, overlays and detached pages
follow it, and it survives a restart.

| English | Русский |
| --- | --- |
| ![English UI](docs/images/chat.png) | ![Russian UI](docs/images/chat-ru.png) |

## Settings

![Settings](docs/images/settings.png)

Feed density, nickname colours, combo merging, emoji and badges, timestamps,
animations, always-on-top, tray behaviour, autostart, sound and text-to-speech,
OBS widget templates and the update channel — all in one place.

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

Everything stays on your computer. The profile lives in `%APPDATA%\MagickChat`:
preferences, widget layouts, and platform tokens encrypted with Windows DPAPI.
There is no MagickChat account, no telemetry and no analytics server. Full
details: [`docs/PRIVACY.md`](docs/PRIVACY.md).

## License

MagickChat is **proprietary freeware**. You can download and use it for free,
including while streaming and creating content. You may not redistribute,
modify, reverse-engineer or bundle it. See [`LICENSE`](LICENSE); third-party
components are credited in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

---

<div align="center">

**MagickChat** · proprietary freeware · Windows 10/11 x64

</div>
