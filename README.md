# gClockClock

A ClockClock 24 style clock in the browser: 24 small analog clocks whose hands turn together to
form the time. Plain HTML and JavaScript, no build, no dependencies.

![The clock in a browser window](docs/clock.png)

**Live:** https://geeforceone.github.io/gClockClock/clock.html

Pick your setup:

- **[Browser](#use):** open the live link, or `clock.html`.
- **[Home Assistant dashboard](#home-assistant-dashboard):** a card, installed from the Marketplace.
- **[Windows desktop wallpaper](#windows-desktop-wallpaper-lively):** with Lively Wallpaper.
- **[Raspberry Pi kiosk](#raspberry-pi-kiosk):** a full-screen clock on a small screen.

## Use

Open `clock.html` in a browser (or the live link). The clock fills the whole window.

- **Click the first clock** (top left) to open the options. A click outside the panel (or Esc)
  closes it. Settings are kept in the browser.
- **Click the last clock** (bottom right) to play a crazy show, such as Billiard.

![The options panel](docs/options.png)

| Column | Settings |
| --- | --- |
| Time change | How the hands move to the next time: Path, Easing, Wave, Magnet (joined strokes), Faces (face moves), Duration. Preview plays a change. |
| Look | Face color (or None), hand color, rim color, Fade (rims fade out while nothing moves), spacing between the clocks |
| Crazy | How often a crazy show plays, which show (Random picks one). Go crazy plays it now. |

All settings can also be given in the URL, e.g. `clock.html?path=spin&hand=ffcc00&fade`.

### URL options

URL options override the saved settings. An invalid value is ignored and that setting keeps its
saved or default value. Names and values are case-sensitive.

| Option | Values |
| --- | --- |
| `path` | `original`, `shortest`, `clockwise`, `opposite`, `spin`, `random` |
| `easing` | `easeOut`, `easeInOut`, `overshoot`, `linear`, `random` |
| `wave` | `off`, `leftRight`, `diagonal`, `digits`, `random` |
| `magnet` | `off`, `on` |
| `faces` | `off`, `pulse`, `flip`, `wobble`, `real`, `mix`, `random` |
| `duration` | seconds, a whole number from 2 to 16 |
| `face`, `hand`, `rim` | colors as 6-digit hex, with or without `#` (`ff8800`) |
| `clear`, `fade` | on when given alone or as `1`/`true`; `0`/`false` turns them off |
| `gap` | spacing in px, an even number from 0 to 24 |
| `crazy` | `off`, `minute` (every minute), `some` (every 10–20 min), `hourly` (every 40–60 min) |
| `show` | `rain`, `ripple`, `scissors`, `chaos`, `billiard`, `saber`, `tron`, `tron2`, `matrix`, `bougainvillea`, `plate`, `home`, `random`, `randomLow` (only the lighter shows, for small devices) |

The page also takes `transparent` (no background) and `wallpaper` (clicking the first clock doesn't
open the options).

Everything random, with a show every 10–20 minutes:

```
clock.html?path=random&easing=random&wave=random&faces=random&magnet=off&crazy=some&show=random
```

## Home Assistant dashboard

The clock as a card on a [Home Assistant](https://www.home-assistant.io/) dashboard.

### Install

[![Open your Home Assistant instance and open gClockClock in the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=geeForceOne&repository=gClockClock&category=plugin)

1. Click the button above, or open **Settings → Marketplace** and search for **gClockClock**.
2. Download it. Reload the browser when it asks.
3. Edit a dashboard → **Add card** → **gClockClock**.

### Settings

The card editor has the same options as the browser panel (Time change, Look, Crazy shows), plus
**Transparent background** to show the dashboard's card color instead of black. Tap the last clock
(bottom right) to play a crazy show.

In YAML, the keys are the URL option names:

```yaml
type: custom:gclock-card
path: spin
easing: overshoot
hand: "#ffcc00"
crazy: some
show: randomLow
transparent: true
```

### The HomeAssistant show

In honor of Home Assistant, one crazy show is made for it: every face turns into a little house,
and the hands grow into the tree inside before they turn back to the time. Pick **HomeAssistant**
under Crazy, or let Random find it.

![The HomeAssistant crazy show](docs/home-show.gif)

### Update

The Marketplace shows an update when there is a new version.

On Home Assistant before 2026.11, use the separate HACS integration; the steps are the same.

gClockClock is not affiliated with or endorsed by Home Assistant or the Open Home Foundation.

## Windows desktop wallpaper (Lively)

The clock can sit in a corner of your desktop background, using the free app
[Lively Wallpaper](https://github.com/rocksdanister/lively).

![The clock in the corner of a Windows desktop](docs/desktop.png)

### Install

1. Install **Lively Wallpaper** from the Microsoft Store or from its
   [GitHub releases](https://github.com/rocksdanister/lively/releases), and start it once.
2. Open **PowerShell** (Start menu → type "PowerShell") and run:

   ```
   irm https://raw.githubusercontent.com/geeForceOne/gClockClock/main/lively-setup.ps1 | iex
   ```

   It creates **`gClockClock-lively.zip`** in your Downloads folder and shows it in Explorer.
3. Drag the zip onto the Lively window. **gClockClock** appears in the library.
4. Click the tile to set it as your wallpaper.

![gClockClock in the Lively library](docs/lively-library.png)

### Customize

In the Lively library, click **⋯** on the gClockClock tile (or right-click it) and choose
**Customize**. Changes show on the desktop right away; **Restore default** (bottom right) resets
everything.

<img src="docs/lively-customize.png" alt="The Customize panel" width="300" align="right">

- **Background:** pick an image from the list, or click the folder button to add your own
  picture (Lively copies it into the wallpaper). Or paste the link of an image on the web into
  **Image URL**; it is used instead of the picked image. **Color** shows where there is no image,
  and while a web image can't load.
- **Clock position:** the corner (or the center), the clock's width in % of the screen, and the
  distances from the side and from the top or bottom in pixels.
- **Time change, Look, Crazy:** the same options as in the browser panel. In the wallpaper the
  first clock doesn't open the options; they are all here, because Lively forgets what a page
  saves when it closes.

Your Windows wallpaper can't shine through: Lively draws the whole screen, so the picture behind
the clock is the one set here. With your current background, choose the folder button and pick it
from `C:\Windows\Web\Wallpaper` (the built-in ones) or wherever it is saved.

<br clear="right">

### Update

Run the same PowerShell line again:

```
irm https://raw.githubusercontent.com/geeForceOne/gClockClock/main/lively-setup.ps1 | iex
```

It finds the installed wallpaper, closes Lively, puts the latest version in place and starts Lively
again. Your Customize settings and the pictures you added stay; new settings start with their
defaults. Run it whenever you want the latest version; the wallpaper doesn't update by itself.

The script can also be downloaded and run as a file:
`powershell -ExecutionPolicy Bypass -File lively-setup.ps1` (options: `-Yes` skips the question
before closing Lively, `-Branch <name>`, `-Source <folder>` for a local copy of this repo).

### Remove

In the Lively library, click **⋯** on the gClockClock tile and choose **Delete**.

## Raspberry Pi kiosk

`kiosk-setup.sh` turns a fresh Raspberry Pi OS (labwc) into a full-screen clock in Chromium kiosk
mode. Run it as the normal user:

```
curl -sLO https://raw.githubusercontent.com/geeForceOne/gClockClock/main/kiosk-setup.sh
bash kiosk-setup.sh                 # options: --url URL, --upside-down, --no-sudo
sudo reboot
```

The page checks for a new version every 5 minutes and reloads itself, so the kiosk updates on its
own.

## License

[MIT](LICENSE)
