# Big Digits: a high-visibility watchface for Pebble Time

A watchface for the original **Pebble Time** (`basalt` platform, 144×168 color) designed for maximum readability. The time is drawn as huge, heavy seven-segment digits that fill the screen, with a battery bar and the date underneath.

```
┌──────────────┐
│  0 7         │  hours   (64×60 px digits)
│  5 8         │  minutes (64×60 px digits)
│ ██████────── │  battery bar
│  Fri Nov 06  │  date
└──────────────┘
```

## Features

- **Huge bold digits.** Hours and minutes are stacked on two rows, each digit 64×60 px, drawn from thick segments rather than a system font (Pebble's built-in fonts are too small for this).
- **Battery bar.** A thick bar shows the charge remaining; the used portion is shown as a much thinner line. As the battery drains the thick section shrinks.
  - Green above 40%
  - Yellow 21–40%
  - Red 20% and below
- **Phone battery bar (optional).** A second, thinner bar beside the watch battery bar (below it, or to its right on the vertical layouts) shows the phone's charge. Each bar is 6 px thick (10 px in the vertical-bar layout with the horizontal date), and the time digits shrink slightly to make room; the date keeps its size. In the Standard scheme it has its own colours (blue above 40%, orange 21–40%, red 20% and below) so it can't be confused with the watch bar. It can be continuous or segmented independently of the watch bar, or turned off in the settings. The level comes from the phone app's JavaScript Battery Status API (`navigator.getBattery`); if the phone app doesn't provide it, or the phone is disconnected, the phone bar is hidden and the watch bar fills the whole space. The last reading is saved on the watch, so when you come back to the watchface from an app the bar appears straight away (if the reading is under an hour old) and updates when the phone sends a new one.
- **Makes room for notifications.** When a Timeline Quick View notification slides up over the bottom of the screen, the face follows it: the date (which would be covered) is hidden, the digits shrink to fit above the notification, and the battery bars get shorter. With the vertical date layout, the face switches to the plain vertical-bar arrangement while covered. Everything returns to normal when the notification goes away.
- **Date line.** Three formats: text (`Fri Nov 06`), numeric (`06 | 11 | 26`), or numeric drawn in small segment digits that match the time (`06-11-26`). In the segment format, a dash separates the fields, because a `|` bar is hard to tell apart from a segment-style 1.
- **12/24-hour aware.** Follows the watch's clock-style setting.
- **Battery-friendly.** Redraws once per minute and on battery-level changes only.

## Requirements

- macOS (Linux and WSL also work)
- [Node.js](https://nodejs.org/) and libpng (via Homebrew: `brew install node libpng`, or MacPorts: `sudo port install nodejs22 libpng`)
- [uv](https://docs.astral.sh/uv/) (`curl -LsSf https://astral.sh/uv/install.sh | sh`)
- The Pebble tool, which needs Python 3.10–3.13 (Python 3.14 is not yet supported). uv will fetch a suitable Python automatically if needed, without touching conda or system Pythons.

## Setup

```bash
# Install the Pebble command-line tool in its own isolated environment
uv tool install pebble-tool --python 3.13

# Install the latest SDK
pebble sdk install latest

# Check it works
pebble --version
```

If `pebble` isn't found afterwards, run `uv tool update-shell` and open a new terminal.

## Build

```bash
git clone <your-repo-url>
cd <your-repo-directory>
pebble build
```

The watchface is written to `build/<project-name>.pbw`.

## Try it in the emulator

```bash
pebble install --emulator basalt
pebble logs --emulator basalt   # optional: view app logs
```

To see the notification resizing, run `pebble emu-set-timeline-quick-view on` (and `off` to hide it again). The emulator menu lets you simulate different battery levels, which is handy for checking the bar and its color thresholds.

## Install on your Pebble Time

**Option A: directly from your computer (best while developing)**

1. Install the Pebble mobile app ([repebble.com/app](https://repebble.com/app)) and pair your watch.
2. In the app, enable **Developer Connection**. It displays your phone's IP address.
3. With your phone and computer on the same Wi-Fi network:

   ```bash
   pebble install --phone <phone-ip-address>
   ```

**Option B: via the phone app**

Send `build/*.pbw` to your phone (AirDrop, email, cloud drive) and open it with the Pebble app, which will offer to install it on the watch.

Then select the watchface from the watch's menu or the phone app.

## Customization

All tweakable values are `#define`s at the top of `src/c/main.c`:

| Constant | Default | Effect |
|---|---|---|
| `SEG_T` | `12` | Segment thickness. Larger is bolder (14 is very heavy). |
| `DIGIT_W` / `DIGIT_H` | `64` / `60` | Size of each digit. |
| `DIGIT_GAP` | `8` | Horizontal gap between the two digits of a row. |
| `BAR_THICK` / `BAR_THIN` | `10` / `2` | Height of the battery bar's thick and thin sections. |
| `BAR_Y` | `130` | Vertical position of the battery bar. |

Other easy changes:

- **Colors.** Digits use `GColorWhite` on `GColorBlack`; change them in `canvas_update` and `window_load`. Any `GColor...` constant or `GColorFromHEX(0xRRGGBB)` works.
- **Battery thresholds.** Edit the `s_battery > 40` / `> 20` checks in `canvas_update`.
- **Date size.** Try `FONT_KEY_GOTHIC_28_BOLD` if it fits.

## Project structure

```
.
├── package.json      # Pebble app manifest (watchface: true, platform: basalt)
├── wscript           # Build script generated by `pebble new-project`
└── src/
    └── c/
        └── main.c    # The entire watchface
```

## How it works

Digits are rendered with a custom `Layer` update procedure. Each digit is a seven-segment pattern (`SEGMENTS[]` bitmask table) drawn with `graphics_fill_rect`. A minute tick timer updates the time and date, and a battery state subscription updates the bar. The layout is hard-coded for the 144×168 Pebble Time screen, so the project targets `basalt` only.

## Settings

Open the watchface's settings from the Pebble phone app (gear icon). Options:

| Setting | Effect |
|---|---|
| High contrast | Pure white on black, no color-coded battery, thicker battery line |
| Gaps between digit segments | Draws each digit segment separately, LCD-style |
| Segmented battery bar | Battery shown as 10 blocks, full or hollow, in 10% steps |

Settings are built with [Clay](https://github.com/pebble/clay) and saved on the watch.
To preview the settings page in the emulator: `pebble emu-app-config
--emulator basalt`

## License

Choose a license for your repo (for example MIT) and add a `LICENSE` file.
