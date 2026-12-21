# XCloud DZ

English · [Français](README.fr.md) · [العربية](README.ar.md)

![XCloud DZ cover](cover.jpg)

Unofficial **Xbox Cloud Gaming** client for the **Xbox 360**, with a UI inspired by
Xbox Series X|S.

> **Not affiliated with Microsoft.** Xbox, Xbox 360 and Xbox Cloud Gaming are trademarks
> of Microsoft. This app does not include Microsoft assets, logos or game images.

| | |
|---|---|
| Version | v1.2 - 2026-12-21 |
| Title ID | `0x5843445A` |
| Platform | Xbox 360 (XEX) on a console that runs unsigned XEX (RGH/JTAG) or a devkit |
| Languages | English, Français, العربية (RTL) |
| Licence | GPL-3.0 |

## Requirements

- Xbox 360 with a controller, on a network with internet access.
- An Xbox Cloud Gaming account.
- A launcher (Aurora, FreeStyle Dash, file manager...) or a devkit to start the XEX.

## Install

1. Copy `default.xex` to a folder on the console (or a USB stick).
2. Start it from your launcher.
3. Sign in with your Xbox account: open `https://www.microsoft.com/link` on a phone or
   PC, enter the code on screen, approve it, then press **A**.
4. Choose a game on Home and press **A** to start streaming.

## Features

**Home**
- Rows for Recently played, Favourites, Free to play and All games A-Z.
- 16:9 hero background from the focused title's art (downloaded at runtime from
  Microsoft's image service and cached on the console).
- Top bar with the app icon, account name, Gamerscore and the clock.
- LB/RB switch between Games and Settings; **Y** search; **START** options.

**Search**
- On-screen keyboard (A-Z, 0-9, Space, Del, Clear) with live filtering.
- Play the selected game or toggle it as a favourite.

**Settings**
- **Streaming**: bitrate Auto / 1-10 Mbps, 30 or 60 fps, 720p or 1080p request, decoder
  threads, deblocking, connection test, server region.
- **Network & Servers**: region list with measured TCP latency and a "measure again"
  action, plus **Custom region**: type a region code (`weu`, `brs`, `fra`...) or a full
  `*.core.gssv-play-prod.xboxlive.com` host, with or without signing in. It is saved and
  applied at the next sign-in.
- **Controls**: remap A/B/X/Y (applied to menus and games), reset the layout.
- **Display**: hero background (Hero art / Screenshots / Solid colour), reduce motion,
  Stats HUD, theme (Xbox green / Midnight / High contrast), screen margin 0-8 % for TVs
  that cut the edges.
- **Audio**: navigation sounds.
- **Language**: English, French, Arabic (right-to-left with shaping).
- **Account**: profile, Gamerscore, status, sign in at startup, sign-in PIN
  (set / change / remove), switch account, sign out, clear recent history.
- **Diagnostics**: connection numbers, counters, and a local `DIAG.TXT` export.
- **About**: version and the developer's Telegram contacts.

**During a game**
- **BACK** opens the in-game menu: Resume, Exit session, Settings.
- **BACK+START** stops the stream directly.
- **B** cancels a connection attempt before the stream starts.
- Optional Stats HUD with frame time, fps, video bitrate/latency/loss and audio counters.

## Controls

| Where | Buttons |
|---|---|
| Menus | D-pad / left stick move, **A** select, **B** back, **LB/RB** tabs, **START** menu |
| Sign-in | **A** sign in with the saved account, **Y** new code, **B** cancel |
| PIN pad | Up/Down change, Left/Right move, **A** confirm, **B** cancel |
| In game | **BACK** menu, **BACK+START** stop, **B** cancel while connecting |

## Storage and privacy

- Settings and data live in the private folder `hdd:\XCDZ\` (fallback `game:\` when the
  HDD is not writable). Old copies in the app folder are migrated and removed.
- `TOKEN.TXT` (the sign-in token) and `SEED.BIN` are encrypted with AES-256-GCM when you
  set a sign-in PIN; only a salt and a verifier are stored. The PIN is never written.
- No telemetry, no updater, no proxy. Diagnostics are written locally only when you ask.
- The region list comes from Microsoft's sign-in response for your own account.

## Troubleshooting

- **Sign-in card says the account has no Xbox profile**: that Microsoft account was never
  used on Xbox. Open `xbox.com` on a phone or PC, sign in with it and create a Gamertag,
  then press **A** again (or **Y** for another account).
- **The picture is garbled or freezes in a heavy scene**: the stream lost pictures and the
  app holds the last good one until a clean keyframe arrives; it recovers by itself. A
  lower bitrate (Settings > Streaming) or a nearer region helps on a weak connection.
- **A custom region shows no games**: that region may be unreachable. Set Region back to
  Auto in Settings > Network & Servers (the catalog falls back to the announced region,
  the session uses the chosen one).

## Limitations

- The UI renders at 1280x720; asking for a 1080p stream is a request, not a guarantee.
- Streaming quality and latency depend on the service and your connection.
- Some internal status lines may still be English or Portuguese.
- Homebrew only: the app is not signed by Microsoft and needs a console able to run
  unsigned code.

## Credits

- Developer: **DUMA Studio** - Telegram [@Adeem_Dev1](https://t.me/Adeem_Dev1),
  channel [DUMAX360](https://t.me/DUMAX360).
- Open-source components: mbedTLS (Apache-2.0), Opus (BSD-3), FFmpeg from XBMC-360
  (LGPL-2.1), cJSON (MIT), Inter and Noto Sans Arabic fonts (OFL-1.1), and the GPL-3.0
  xCloud client lineage. See `THIRD_PARTY` for the notices.

## Licence

GPL-3.0 - see `LICENSE`. This program comes with absolutely no warranty.
