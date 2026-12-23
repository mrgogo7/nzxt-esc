# NZXT-ESC - NZXT Kraken LCD Customization Editor for NZXT CAM Web Integration

### Enhanced Screen Customization Layout Editor for NZXT Kraken

Customize your NZXT Kraken LCD with drag-and-drop layouts, CPU/GPU temperatures and system stats, sensor graphics, live weather, images, GIFs, videos, clock faces, dates, countdowns, Now Playing, cover art, and audio visualizers through NZXT CAM Web Integration. Now you can also [play games on your Kraken LCD](#games).

[![Latest Release](https://img.shields.io/github/v/release/mrgogo7/nzxt-esc?style=flat-square&label=release&color=8b5cf6)](https://github.com/mrgogo7/nzxt-esc/releases/latest)
[![NZXT CAM](https://img.shields.io/badge/NZXT%20CAM-Web%20Integration-8b5cf6?style=flat-square)](https://nzxt-esc.com/)
[![Languages](https://img.shields.io/badge/languages-25-22c55e?style=flat-square)](#languages)
[![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)](#license)

[Open in NZXT CAM](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)
· [Open Live Preview](https://nzxt-esc.com/)
· [Preset Gallery](https://nzxt-esc.com/gallery/)
· [Play Games](#games)
· [Supported Kraken Models](#supported-nzxt-kraken-lcd-models)
· [Features](#features)
· [Quick Start](#quick-start)
· [FAQ](#faq)

  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/nzxt-esc-editor.png"
       alt="NZXT-ESC drag-and-drop NZXT Kraken LCD layout editor"
       width="70%" />

### Official Domain

NZXT-ESC now uses **https://nzxt-esc.com/** as its official domain.

The previous `nzxt-esc.pages.dev` address permanently redirects to the new domain.

> [!NOTE]
> **NZXT-ESC is an independent community project.** It is not affiliated with, sponsored by, or endorsed by NZXT.

If NZXT-ESC improved your setup, you can support its continued development:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

## NZXT Kraken LCD customization without fixed layouts

NZXT-ESC turns the NZXT Kraken display into a free-form canvas. Build a custom LCD screen by placing each sensor, graphic, clock, weather, image, or media element exactly where you want it. Resize, rotate, reorder, rename, lock, and style elements right on the preview while watching the result update live through NZXT CAM.

The core editor requires **no account** and **no separate end-user installation**. Presets and local media stay in browser storage. Optional music overlays use the local [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket) Windows companion app.

<a id="games"></a>

## Play games on your NZXT Kraken LCD

Your AIO cooler screen can do more than show temperatures. Play **Block Breaker** right on your Kraken: the game runs on the round LCD, and the NZXT-ESC window in NZXT CAM becomes your controller.

<p align="center">
  <a href="https://nzxt-esc.com/">
    <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Block-Breaker-v6.12.23.webp"
         alt="Block Breaker Kraken LCD game on a round AIO cooler screen, with arc-shaped blocks, lasers, bombs and combos, played with NZXT-ESC"
         width="60%" />
  </a>
</p>

- **Made for the round screen:** the edge of the display is the wall, blocks are arcs, and the paddle moves along the rim.
- **Power-ups:** catch the falling squares, hit the round ones with the ball, and stay away from pink.
- **Harder with every level:** fire balls, lasers, bombs, huge combos, and sound.
- **Easy controls:** play with the mouse or <kbd>A</kbd> / <kbd>D</kbd>; <kbd>P</kbd> or <kbd>Esc</kbd> pauses.

To start, open your NZXT-ESC card in NZXT CAM, select **Configure**, then press **Game** beside **Explore**. More games are planned.

> [!NOTE]
> Block Breaker needs a Web Integration frame rate of at least 20 FPS in NZXT CAM. Kraken Z series screens (Z53, Z63, Z73) cannot reach it, so the game does not run on them.

<a id="supported-nzxt-kraken-lcd-models"></a>

## Supported NZXT Kraken LCD Models

NZXT-ESC supports NZXT Kraken AIO liquid coolers with LCD displays and NZXT CAM Web Integration, including current and previous-generation Kraken Elite, Kraken Plus, Kraken, and Kraken Z models.

NZXT One, NZXT Player Three, NZXT Player 3, NZXT Kraken Elite (2024), NZXT Kraken Elite 240, NZXT Kraken Elite 360, NZXT Kraken Elite 240 RGB, NZXT Kraken Elite 280 RGB, NZXT Kraken Elite 360 RGB, NZXT Kraken Elite 420 RGB, NZXT Kraken Plus (2025), NZXT Kraken Plus 240, NZXT Kraken Plus 280, NZXT Kraken Plus 360, NZXT Kraken Plus 240 RGB, NZXT Kraken Plus 360 RGB, NZXT Kraken Elite (2023), NZXT Kraken Elite 240 (2023), NZXT Kraken Elite 280 (2023), NZXT Kraken Elite 360 (2023), NZXT Kraken Elite 240 RGB (2023), NZXT Kraken Elite 280 RGB (2023), NZXT Kraken Elite 360 RGB (2023), NZXT Kraken (2023), NZXT Kraken 240, NZXT Kraken 280, NZXT Kraken 360, NZXT Kraken 240 RGB, NZXT Kraken 280 RGB, NZXT Kraken 360 RGB, NZXT Kraken Z Series, NZXT Kraken Z53, NZXT Kraken Z63, NZXT Kraken Z73, NZXT Kraken Z53 RGB, NZXT Kraken Z63 RGB, NZXT Kraken Z73 RGB are Supported

NZXT-ESC automatically adapts the layout to the Kraken LCD resolution, size, and display shape reported through the NZXT CAM API, allowing custom layouts, sensor overlays, animated backgrounds, graphics, and media to be rendered through NZXT CAM Web Integration.

<a id="quick-start"></a>
## Quick Start

### Open directly in NZXT CAM

[![Open NZXT-ESC in NZXT CAM](https://img.shields.io/badge/Open%20NZXT--ESC%20in-NZXT%20CAM-8b5cf6?style=for-the-badge)](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)

1. Click **Open NZXT-ESC in NZXT CAM**.
2. Allow your browser to open NZXT CAM.
3. Confirm **Load Web Integration**.
4. Open the new Web Integration card and select **Configure**.
5. Create your layout; changes are synchronized with the Kraken display.

### Manual setup inside NZXT CAM

<p>
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/Adding-Web-Integration-Step-1.png"
       alt="NZXT CAM Web Integration setup screen"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/Adding-Web-Integration-Step-2.png"
       alt="Add NZXT-ESC as an NZXT CAM Web Integration card"
       width="48%" />
</p>

1. Open **NZXT CAM**.
2. Go to Lighting → Kraken → LCD Display.
3. Select Web Integration.
4. Open the Custom Web Integration settings.
5. Copy and paste the following URL::
```text
   https://nzxt-esc.com/
```
6. Select **Apply**, then **Add as Card**.
7. Open the new card and select **Configure**.

## See it in action

<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-v6.12.12.gif"
       alt="Custom NZXT Kraken LCD preset created with NZXT-ESC"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Gallery-v6.12.12.gif"
       alt="Animated NZXT Kraken display layout in NZXT-ESC"
       width="48%" />
</p>
<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Live-v6.12.12.gif"
       alt="Live NZXT CAM sensor overlay on a Kraken LCD"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Live2-v6.12.12.gif"
       alt="Custom animated Kraken LCD screen running through NZXT CAM"
       width="48%" />
</p>

<a id="features"></a>
## Features

| Capability | What it gives you |
|---|---|
| **Free-form layout editor** | Drag, resize, rotate, layer, lock, rename, and precisely position every element right on a large live preview. |
| **Quick editing on the preview** | Double-click any element to change its look in place, or use the toolbar that appears next to the selected element. |
| **Live NZXT CAM sensor data** | Build custom CPU, GPU, RAM, liquid-temperature, power, frequency, and fan-speed displays. |
| **Sensor graphics in many styles** | Combine radial, bar, circle, triangle, and history-chart graphics in one layout. |
| **Colors that follow your sensors** | Let text, sensor values, icons, and graphics change color as temperatures and loads rise. |
| **Live weather** | Show current conditions, temperature, and a multi-day forecast for your city. |
| **Clocks, dates, and timers** | Digital and analog clocks, custom date formats, countdowns, and count-ups. |
| **Animated backgrounds** | Use colors, gradients, local images, GIFs, MP4 video, GIPHY, direct media URLs, YouTube, and Pinterest sources. |
| **Now Playing integration** | Display cover art, track information, track progress, and sound-reactive visuals from a local Windows client. |
| **Games on the Kraken LCD** | Play [Block Breaker](#games) on the round cooler screen, with the NZXT CAM window as your controller. |
| **Explore and Library** | Browse community presets, like your favorites, edit every part, and keep your own preset collection. |
| **Share with the community** | Send your own layout for review and see it published in Explore and the Preset Gallery. |
| **Local-first storage** | Presets use LocalStorage; local media uses IndexedDB and remains on your device. |
| **Multilingual editor** | Use the interface in 25 supported languages. |

### Overlay elements

The Add overlay menu groups elements into four clear categories:

| Content | Data | Time | Audio |
|---|---|---|---|
| Text | Sensor | Digital Clock | Cover Art |
| Shape | Weather | Analog Clock | Now Playing Text |
| Icon | Radial Graphic | Date | Progress Graphic |
| Sticker | Bar Graphic | Countdown | Visualizer Bars |
| Image & GIFs | Circle Graphic | Count Up | Visualizer Wave |
|  | Sensor Chart |  | Visualizer Circle |
|  | Triangle Graphic |  |  |

- **Text** titles, labels, and captions with Google Fonts, gradient fills, outlines, and shadows.
- **Shape** panels, dividers, and frames with fills, gradients, borders, and soft lighting.
- **Icon** a large searchable icon library for symbols and marks.
- **Sticker** search and place animated stickers from GIPHY.
- **Image & GIFs** use a picture as the full-screen background or as a free-floating foreground image.
- **Sensor** any live hardware value with full control over units and formatting.
- **Weather** temperature, conditions, feels like, high and low, humidity, wind, chance of rain, UV index, pressure, sunrise and sunset, for now, today, tomorrow, or the coming days.
- **Radial, Bar, Circle, and Triangle Graphics** live sensor gauges in many styles, with gradients, borders, shadows, and adjustable pieces.
- **Sensor Chart** a live sensor history graph.
- **Countdown and Count Up** time left until a date (or its next repeat) and time passed since a start date.
- **Cover Art** the cover of the playing track in five styles, with effects and a ring.
- **Progress Graphic** playing track progress in many styles.
- **Visualizer Bars, Wave, and Circle** real-time audio spectrum visuals.

Each element uses the same visual workflow wherever possible: select it on the preview or in the layer list, then adjust its position, size, rotation, order, style, and type-specific settings. A dedicated Layers panel keeps every element and the background easy to find, show, hide, and reorder.

### Colors that follow your sensors

Text, Sensor, Icon, and graphic elements can take their color from a live sensor value. Pick a ready-made scale such as Classic, Ice and fire, White to red, or Neon, or build your own: add color stops, drag them into place, and choose smooth or stepped transitions. A CPU readout can stay cool blue at idle and turn red under load, without any extra setup.

### Hardware monitoring

Create live layouts using available NZXT CAM monitoring data, including:

`CPU temperature` · `CPU load` · `CPU frequency` · `CPU power` · `CPU fan speed` · `GPU temperature` · `GPU load` · `GPU frequency` · `GPU power` · `GPU fan speed` · `CPU + GPU power` · `RAM usage` · `liquid temperature` · `CPU and GPU names`

Multi-GPU systems can automatically select the active GPU or use a specific GPU. The browser editor also provides demo values when the NZXT CAM API is unavailable, so layouts can still be designed and previewed.

### Backgrounds and media

Use a solid color or gradient as the base, then add media from:

- Local PNG, JPG, GIF, WebP, or MP4 files
- GIPHY animated GIFs
- Direct image and video URLs
- YouTube videos
- Pinterest media links
- Ready-made designs from Explore

Background media can be positioned, scaled, fitted, and combined with any overlay layout. Local files are stored in IndexedDB and are not uploaded by NZXT-ESC.

### Presets, Explore, and Library

- Save and organize up to **20 custom presets** in the Library.
- Build each preset with up to **40 overlay elements**.
- Import and export editable preset files for backup or sharing.
- Browse community-made layouts through **Explore**, with Trending and Popular picks.
- Like the designs you enjoy and open a detailed view before adding them.
- Add an Explore preset, customize every part of it, and make it your own.
- **Share with the Community:** send your own preset for review and follow its status from your submissions list.
- Discover downloadable designs in the [NZXT Kraken LCD Preset Gallery](https://nzxt-esc.com/gallery/).
- Keep editing and Kraken rendering synchronized across the two NZXT CAM views.

### Built-in guidance

Short "How to use" tips and tutorials sit right inside the editor, tied to the element you have selected, so you can learn each tool while you build.

### NZXT Kraken LCD Preset Gallery

Looking for inspiration? Browse the [NZXT Kraken LCD Gallery](https://nzxt-esc.com/gallery/) to discover community-created LCD layouts, animated screens, sensor designs, clock faces, and downloadable presets. Every preset can be added to NZXT-ESC and fully customized.

## Now Playing and Audio Visualizer

The optional [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket) Windows client runs locally and sends media-session and audio-spectrum data to NZXT-ESC through a local WebSocket connection.

Use it to add:

- **Cover Art** the current track's artwork in five styles, with effects and a ring
- **Now Playing Text** title, artist, or album with long-text scrolling
- **Progress Graphic** the playing track's progress in many styles
- **Visualizer Bars, Wave, and Circle** customizable real-time spectrum and waveform visuals

It is not limited to Spotify. The companion app reads supported Windows media sessions and system audio output from browsers, media players, and other apps.

<a id="languages"></a>
## Languages

NZXT-ESC is available in 25 languages. Open the NZXT Kraken LCD customization editor in your language:

[English](https://nzxt-esc.com/) ·
[Türkçe](https://nzxt-esc.com/tr/) ·
[Bahasa Indonesia](https://nzxt-esc.com/id/) ·
[Bahasa Melayu](https://nzxt-esc.com/ms/) ·
[Čeština](https://nzxt-esc.com/cs/) ·
[Deutsch](https://nzxt-esc.com/de/) ·
[Español](https://nzxt-esc.com/es/) ·
[Filipino](https://nzxt-esc.com/fil/) ·
[Français](https://nzxt-esc.com/fr/) ·
[Magyar](https://nzxt-esc.com/hu/) ·
[Italiano](https://nzxt-esc.com/it/) ·
[Nederlands](https://nzxt-esc.com/nl/) ·
[Polski](https://nzxt-esc.com/pl/) ·
[Português](https://nzxt-esc.com/pt/) ·
[Svenska](https://nzxt-esc.com/sv/) ·
[Tiếng Việt](https://nzxt-esc.com/vi/) ·
[العربية](https://nzxt-esc.com/ar/) ·
[繁體中文](https://nzxt-esc.com/zh/) ·
[Ελληνικά](https://nzxt-esc.com/el/) ·
[हिन्दी](https://nzxt-esc.com/hi/) ·
[日本語](https://nzxt-esc.com/ja/) ·
[한국어](https://nzxt-esc.com/ko/) ·
[Русский](https://nzxt-esc.com/ru/) ·
[ไทย](https://nzxt-esc.com/th/) ·
[Українська](https://nzxt-esc.com/uk/)

**Translated documentation:**
[English](README.md) ·
[Türkçe](docs/README.tr.md) ·
[Español](docs/README.es.md) ·
[Deutsch](docs/README.de.md) ·
[Português-BR](docs/README.pt-BR.md) ·
[Français](docs/README.fr.md) ·
[Italiano](docs/README.it.md) ·
[日本語](docs/README.ja.md) ·
[ไทย](docs/README.th.md) ·
[Polski](docs/README.pl.md) ·
[Svenska](docs/README.sv.md) ·
[Nederlands](docs/README.nl.md) ·
[한국어](docs/README.ko.md) ·
[Русский](docs/README.ru.md) ·
[हिन्दी](docs/README.hi.md) ·
[Bahasa Indonesia](docs/README.id.md) ·
[Čeština](docs/README.cs.md) ·
[Filipino](docs/README.fil.md) ·
[العربية](docs/README.ar.md) ·
[Bahasa Melayu](docs/README.ms.md) ·
[Ελληνικά](docs/README.el.md) ·
[繁體中文](docs/README.zh-TW.md) ·
[Tiếng Việt](docs/README.vi.md) ·
[Українська](docs/README.uk.md) ·
[Magyar](docs/README.hu.md)

## Privacy and local storage

NZXT-ESC is designed around local browser storage:

- Preset configuration is stored in **LocalStorage**.
- Local images and videos are stored in **IndexedDB**.
- NZXT CAM sensor readings and user-created presets are not sent to analytics.
- No personally identifiable information is intentionally collected by the app.

The production website uses **Google Tag Manager** and **Google Analytics 4** for optional anonymous product analytics. **CookieYes** manages consent where required, and Google Analytics cookies are enabled according to the user's consent choices.

The deployed website also uses **Cloudflare Web Analytics**, enabled through Cloudflare Pages and operating independently of Google Tag Manager. It provides privacy-first website traffic and performance analytics without using cookies or LocalStorage.

### Contributing

Contributions and focused pull requests are welcome. Before making architectural changes, read:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security Policy](SECURITY.md)

<a id="faq"></a>
## FAQ

<details>
<summary><strong>Do I need to install NZXT-ESC?</strong></summary>

The core editor does not require a separate installation. Open it through NZXT CAM Web Integration. Only the optional music overlays require the local NowPlaying.WebSocket Windows client.

</details>

<details>
<summary><strong>Does NZXT-ESC work without NZXT CAM?</strong></summary>

The editor can be opened in a regular browser and uses mock sensor values for design. Live hardware monitoring and output on the Kraken display require NZXT CAM Web Integration.

</details>

<details>
<summary><strong>Which NZXT Kraken models are supported?</strong></summary>

NZXT-ESC supports LCD-equipped **NZXT Kraken Elite, Kraken Plus, Kraken (2023), and Kraken Z series** coolers that provide the NZXT CAM Web Integration display mode.

See the complete list of [Supported NZXT Kraken LCD Models](#supported-nzxt-kraken-lcd-models).

</details>

<details>
<summary><strong>Where are presets and local media stored?</strong></summary>

Presets are stored in the browser's LocalStorage. Local images and videos are stored in IndexedDB. Export important presets regularly when moving to another browser, Windows installation, or computer.

</details>

<details>
<summary><strong>Does Now Playing require Spotify?</strong></summary>

No. NowPlaying.WebSocket uses supported Windows media sessions and system audio, so it can work with browsers and other compatible media applications.

</details>

<details>
<summary><strong>Can community presets be edited?</strong></summary>

Yes. Presets imported from Explore are fully editable after they are added to the Library.

</details>

<details>
<summary><strong>Can I share my own layout?</strong></summary>

Yes. Use **Share with the Community** in the editor to send your preset for review. Approved designs appear in Explore and the [Preset Gallery](https://nzxt-esc.com/gallery/).

</details>

<details>
<summary><strong>How does the Weather element get its data?</strong></summary>

Add a Weather element and enter your city once. NZXT-ESC then shows live conditions and the forecast for that city on your Kraken display.

</details>

<details>
<summary><strong>How do I play games on an NZXT Kraken LCD?</strong></summary>

Open NZXT-ESC through NZXT CAM Web Integration, select **Configure**, then press **Game** beside **Explore**. Block Breaker appears on your Kraken screen and the NZXT-ESC window becomes the controller. The game is played on the Kraken screen, so it does not run in a regular browser.

</details>

<details>
<summary><strong>Which Kraken coolers can run Block Breaker?</strong></summary>

LCD Kraken models where NZXT CAM lets you set the Web Integration frame rate to 20 FPS or more, such as Kraken Elite, Kraken Plus, and Kraken (2023). Kraken Z series screens cannot reach that frame rate.

</details>

<details>
<summary><strong>How does Supporter Access work?</strong></summary>

NZXT-ESC is independently developed and maintained. After you've had enough time to genuinely experience the project, NZXT-ESC may ask whether you'd like to support its continued development or take a little more time to decide.

Support doesn't have to mean money. Feedback, bug reports, ideas, sharing the project, helping others discover it, and other meaningful community contributions all help NZXT-ESC grow.

Supporter Access Codes are available to project supporters and may also be gifted to community members who meaningfully contribute to NZXT-ESC.

Usage time is counted only while NZXT-ESC is actively running on the Kraken display.

</details>

**More FAQ:** [nzxt-esc.com/faq/](https://nzxt-esc.com/faq/)

<a id="license"></a>
## License

NZXT-ESC is released under the **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** license.

**Allowed:** using, sharing, and adapting NZXT-ESC for non-commercial purposes, with clear credit to the original project and a link to the license.

**Commercial use:** selling, bundling, renting, integrating into a paid product, or any other monetized use is not covered by the license and requires prior written permission from the project owner.

**Name and logo:** the license does not cover the NZXT-ESC name and logo. Modified or shared versions must not be presented as the official project or as endorsed by it.

See [LICENSE](LICENSE) and the [full license text](https://creativecommons.org/licenses/by-nc/4.0/legalcode).

## Support and community

- **Website:** [nzxt-esc.com](https://nzxt-esc.com/)
- **FAQ:** [nzxt-esc.com/faq/](https://nzxt-esc.com/faq/)
- **Preset Gallery:** [NZXT Kraken LCD presets and community layouts](https://nzxt-esc.com/gallery/)
- **YouTube:** [@nzxt-esc](https://youtube.com/@nzxt-esc)
- **Instagram:** [@nzxtesc](https://www.instagram.com/nzxtesc/)
- **Latest release:** [GitHub Releases](https://github.com/mrgogo7/nzxt-esc/releases/latest)
- **Bug reports and ideas:** [GitHub Issues](https://github.com/mrgogo7/nzxt-esc/issues)

Follow NZXT-ESC on YouTube and Instagram for showcases, new features, tutorials, community setups, and project updates.

If NZXT-ESC has earned a place in your setup, there are many ways to support the project: share feedback and ideas, report bugs, help others discover NZXT-ESC, contribute to the community or simply buy me a coffee.

Every kind of contribution helps NZXT-ESC move forward, while coffee support helps cover server, API, hosting, and maintenance costs.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

Built by **Gökhan AKGÜL (mRGogo)** - powered by coffee and questionable sleep schedules.

</div>
