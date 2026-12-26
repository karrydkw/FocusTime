# Focus Timer

A full-screen, zero-dependency countdown timer you can just double-click. Built for timed exam drills: it shows one giant number, and hides everything the moment you stop moving the mouse.

A single HTML file. No network, no install, no framework. The built-in chime is embedded in the file, and you can import your own sound.

[中文](README.md) | **English**

![Main screen](screenshots/01-main.png)

## Using it

Open `专注倒计时.html` directly — in any Chromium browser (Edge, Chrome).

It starts in the ready state. Press `2` and it counts down 20 minutes, full screen.

## Keyboard

| Key | Action |
| --- | --- |
| `1` / `2` / `3` | Start with one of three customizable slots. Defaults: `1` = 25 min (one pomodoro), `2` = 20 min, `3` = 30 min — change them in the settings panel |
| `Space` | Start / pause / resume |
| `Enter` | Start (works while the settings panel is open) |
| `R` | Reset back to the ready state |
| `Esc` | Close the settings panel |
| Move the mouse | Reveal the pause / exit buttons and the bottom bar |

The number keys work while ready and after an overtime run finishes (so you can chain sets). They are ignored while running or paused, to avoid accidental interrupts. Pressing a number also syncs the panel's duration to that slot, so the panel and the actual run never disagree.

There is no "how long" in count-up mode, so the duration and shortcut rows are hidden there.

## Features

- **Two directions**: countdown and count-up
- **Durations**:
  - 10 / 20 / 30 minute presets
  - Second-level presets: 30 s / 1 min / 1.5 min / 2 min / 3 min / 5 min, one click
  - The custom field understands units: `90s`, `1m30s`, `1.5m`, `1h30m`, `1min30sec`, `1m30`
  - A bare number means minutes: `45` = 45 minutes; `1:30` = 1 min 30 s; `1:30:00` = 1.5 hours
- **8 themes**: background, ink color, default typeface and letter-spacing bundled together, one-click switch
  - Light: 卷面, 板书, 白纸, 灰蓝, 藕荷, 雾绿
  - Dark: 墨夜, 藏青
- **9 typefaces**, swappable independently: 宋体, 等线 Light, 思源黑体, Calibri Light, Segoe UI Light, Corbel Light, Bahnschrift, Sitka Display, 雅黑 Light. Each font card renders in its real face
- **No digit jitter**: proportional fonts get fixed-width cells per glyph, so the string doesn't shift every second
- **Background color**: pick from 6 presets or any custom color; text contrast is computed automatically
- **Font size**: 35%–100%, digits also auto-fit the window; the overtime `+` and the label scale with it
- **End-of-timer alert**:
  - The whole screen pulses in brightness 6 times (~2.6 s) — darkens on light themes, brightens on dark ones, same hue
  - A chime: the built-in doorbell, your own imported audio, or nothing at all
- **Card-based sound picker**:
  - "Doorbell" (built-in, ~4 s), "No sound", and any imported clips are peer cards — click to pick
  - The dashed "＋ Import audio" card is the entry point; `mp3 / wav / ogg / m4a` supported
  - Limits: ≤ 1 MB, ≤ 30 s each, max 3 clips, ≤ 3 MB total; used space shown live under the cards
  - `▶` on a card previews it; imported cards reveal a `×` on hover to delete
  - Clips live in localStorage and survive a restart; if a clip fails to decode, it falls back to the built-in chime
- **Overtime without shrinking**: at zero nothing changes color — a `+` appears left of the digits and 超时 ("overtime") below them, and the count keeps climbing

  ![Overtime](screenshots/04-overtime.png)

- **Minimal**: buttons and cursor fade out 1.8 s after the mouse stops, leaving only the number; any movement brings them back
- **Shortcut slots**: `1` / `2` / `3` each bound to a duration, default 25 / 20 / 30 minutes, editable (seconds included); the hint line at the bottom follows
- **Remembers everything**: duration, slots, theme, font, background, size and sound persist across launches

### Settings panel

![Settings panel](screenshots/02-panel.png)

### Dark theme

![Dark theme](screenshots/03-dark.png)

## Files

| File | Notes |
| --- | --- |
| `专注倒计时.html` | Everything lives in this one file, no external dependencies (audio inlined) |
| `icon.ico` | Icon, used by the shortcut |
| `screenshots/` | README images |
| `sounds/` | Raw mp3s downloaded while picking a chime, already inlined; gitignored, not in the repo |
| `专注倒计时.1.1.0.bak.html` | Old 1.1.0 backup; also gitignored |
| `README.md` | Chinese readme |
| `README.en.md` | This file |
| `CHANGELOG.md` | Version history (Chinese) |
| `LICENSE` | MIT |

## Requirements

Any Chromium-based browser (Edge, Chrome) on Windows, macOS or Linux.

Opened in Edge's app-window mode there is no address bar, tab strip or toolbar — it looks like a standalone app:

```
msedge.exe --app="file:///C:/Users/Administrator/Projects/FocusTimer/专注倒计时.html" --start-maximized
```

(Point the path at wherever you put the file. Same idea with Chrome — swap `msedge.exe` for `chrome.exe`.)

## Known limitations

- The timer is driven by `requestAnimationFrame`. When the window is backgrounded or fully covered, the browser throttles or pauses it, so **the alarm may not fire on time**. A `visibilitychange` handler catches up when you come back — but only after you come back
- Windows' default power plan turns the display off after ~10 minutes, which will blank a long session
- Settings and imported audio live in the browser's localStorage, **isolated per file path**. Changing the path, the browser or clearing cache resets everything
- localStorage is usually ~5 MB, hence the 3 MB cap on imported audio. Bigger clips would need to be external files, which breaks the single-file rule
- The built-in chime is inlined base64, which makes the file ~210 KB — that's the price of "one file, no network"
- Full screen uses the Fullscreen API; the browser may prompt once the first time

## License

MIT — see [LICENSE](LICENSE).
