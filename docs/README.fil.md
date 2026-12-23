# NZXT-ESC - Pinakamahusay na NZXT Web Integration

### Advanced na editor ng layout at screen customization para sa NZXT Kraken AIO

I-customize ang LCD ng iyong NZXT Kraken gamit ang drag-and-drop na layout, temperatura ng CPU/GPU at system data, sensor graphics, live na panahon, mga larawan, GIF, video, orasan, petsa, countdown, Now Playing, cover art, at audio visualizer sa pamamagitan ng **NZXT CAM Web Integration**. Puwede ka na ring [maglaro sa LCD ng iyong Kraken](#games).

[![Latest Release](https://img.shields.io/github/v/release/mrgogo7/nzxt-esc?style=flat-square&label=release&color=8b5cf6)](https://github.com/mrgogo7/nzxt-esc/releases/latest)
[![NZXT CAM](https://img.shields.io/badge/NZXT%20CAM-Web%20Integration-8b5cf6?style=flat-square)](https://nzxt-esc.com/)
[![Languages](https://img.shields.io/badge/languages-25-22c55e?style=flat-square)](#languages)
[![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)](#license)

[Buksan sa NZXT CAM](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)
· [Buksan ang web editor](https://nzxt-esc.com/)
· [Maglaro](#games)
· [Sinusuportahang mga Kraken model](#supported-nzxt-kraken-lcd-models)
· [Mga feature](#features)
· [Mabilis na pagsisimula](#quick-start)
· [FAQ](#faq)

  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/nzxt-esc-editor.png"
       alt="NZXT-ESC drag-and-drop NZXT Kraken LCD layout editor"
       width="70%" />

> [!NOTE]
> **Ang NZXT-ESC ay isang independent community project.** Hindi ito affiliated, sponsored, o endorsed ng NZXT.

Kung napaganda ng NZXT-ESC ang setup mo, maaari mong suportahan ang patuloy nitong development:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

## NZXT Kraken LCD customization nang walang fixed layouts

Ginagawang malayang canvas ng NZXT-ESC ang display ng NZXT Kraken. Ilagay ang bawat sensor, graphic, orasan, panahon, larawan, o media element kung saan mo mismo gusto. I-resize, i-rotate, ayusin ang pagkakasunod, palitan ang pangalan, i-lock, at i-style ang mga element mismo sa preview habang nakikita nang live ang resulta sa NZXT CAM.

Ang pangunahing editor ay **hindi nangangailangan ng account** at **walang hiwalay na installation para sa end user**. Nananatili sa browser storage ang presets at local media. Ang optional music overlays ay gumagamit ng lokal na Windows companion app na [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket).

<a id="games"></a>

## Maglaro sa NZXT Kraken LCD

<a href="https://nzxt-esc.com/">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Block-Breaker-v6.12.23.webp"
       alt="Block Breaker, laro sa Kraken LCD sa bilog na screen ng AIO cooler, may pakurbang mga block, laser, bomba at combo, nilalaro gamit ang NZXT-ESC"
       align="right"
       width="36%" />
</a>

Higit pa sa pagpapakita ng temperatura ang kaya ng screen ng iyong AIO cooler. Laruin ang **Block Breaker** mismo sa iyong Kraken: tumatakbo ang laro sa bilog na LCD, at ang NZXT-ESC window sa NZXT CAM ang nagiging controller mo.

Ginawa ito para sa bilog na screen: ang gilid ng display ang pader, pakurba ang mga block, at gumagalaw ang paddle sa gilid. Saluhin ang mga power-up, sunud-sunurin ang combo, magpaputok ng laser at bomba, at tingnan kung hanggang saan ka aabot habang humihirap ang mga level.

Para magsimula, buksan ang iyong NZXT-ESC card sa NZXT CAM, piliin ang **Configure**, saka pindutin ang **Laro** sa tabi ng **Explore**. Maglaro gamit ang mouse o <kbd>A</kbd> / <kbd>D</kbd>. May iba pang larong nakaplano.

<sub>Kailangan ng hindi bababa sa 20 FPS na Web Integration frame rate sa NZXT CAM, kaya hindi ito gumagana sa mga screen ng Kraken Z series (Z53, Z63, Z73).</sub>

<br clear="right" />

<a id="supported-nzxt-kraken-lcd-models"></a>

## Sinusuportahang mga NZXT Kraken LCD Model

Sinusuportahan ng NZXT-ESC ang mga NZXT Kraken AIO liquid cooler na may LCD display at NZXT CAM Web Integration, kabilang ang kasalukuyan at nakaraang henerasyon ng mga modelong Kraken Elite, Kraken Plus, Kraken, at Kraken Z.

NZXT Kraken Elite (2024)
NZXT Kraken Elite 240
NZXT Kraken Elite 360
NZXT Kraken Elite 240 RGB
NZXT Kraken Elite 280 RGB
NZXT Kraken Elite 360 RGB
NZXT Kraken Elite 420 RGB
NZXT Kraken Plus (2025)
NZXT Kraken Plus 240
NZXT Kraken Plus 280
NZXT Kraken Plus 360
NZXT Kraken Plus 240 RGB
NZXT Kraken Plus 360 RGB
NZXT Kraken Elite (2023)
NZXT Kraken Elite 240 (2023)
NZXT Kraken Elite 280 (2023)
NZXT Kraken Elite 360 (2023)
NZXT Kraken Elite 240 RGB (2023)
NZXT Kraken Elite 280 RGB (2023)
NZXT Kraken Elite 360 RGB (2023)
NZXT Kraken (2023)
NZXT Kraken 240
NZXT Kraken 280
NZXT Kraken 360
NZXT Kraken 240 RGB
NZXT Kraken 280 RGB
NZXT Kraken 360 RGB
NZXT Kraken Z Series
NZXT Kraken Z53
NZXT Kraken Z63
NZXT Kraken Z73
NZXT Kraken Z53 RGB
NZXT Kraken Z63 RGB
NZXT Kraken Z73 RGB

Awtomatikong ina-adjust ng NZXT-ESC ang layout batay sa resolution, size, at display shape ng Kraken LCD na iniuulat sa pamamagitan ng NZXT CAM API, na nagbibigay-daan sa custom layouts, sensor overlays, animated backgrounds, graphics, at media na ma-render sa pamamagitan ng NZXT CAM Web Integration.

<a id="quick-start"></a>
## Mabilis na pagsisimula

### Direktang buksan sa NZXT CAM

[![Open NZXT-ESC in NZXT CAM](https://img.shields.io/badge/Open%20NZXT--ESC%20in-NZXT%20CAM-8b5cf6?style=for-the-badge)](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)

1. I-click ang **Open NZXT-ESC in NZXT CAM**.
2. Payagan ang browser na buksan ang NZXT CAM.
3. Kumpirmahin ang **Load Web Integration**.
4. Buksan ang bagong Web Integration card at piliin ang **Configure**.
5. Gawin ang iyong layout; isi-sync ang mga pagbabago sa Kraken display.

<details>
<summary><strong>Manual setup sa loob ng NZXT CAM</strong></summary>

1. Buksan ang **NZXT CAM**.
2. Pumunta sa **Lighting → Kraken → LCD Display**.
3. Piliin ang **Web Integration**.
4. Buksan ang settings ng **Custom Web Integration**.
5. Ilagay ang:

   ```text
   https://nzxt-esc.com/
   ```

6. Piliin ang **Apply**, pagkatapos ay **Add as Card**.
7. Buksan ang bagong card at piliin ang **Configure**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/40ddafa3-77b9-4320-b50a-9df137cfd4e7"
       alt="NZXT CAM Web Integration setup screen"
       width="48%" />
  <img src="https://github.com/user-attachments/assets/445b8470-219a-45b2-b4e4-b10ba034ee99"
       alt="Pagdagdag ng NZXT-ESC bilang NZXT CAM Web Integration card"
       width="48%" />
</p>

</details>

## Tingnan itong gumagana

<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo1.gif"
       alt="Custom NZXT Kraken LCD preset na ginawa sa NZXT-ESC"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo2.gif"
       alt="Animated NZXT Kraken display layout sa NZXT-ESC"
       width="48%" />
</p>
<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live1.gif"
       alt="Live NZXT CAM sensor overlay sa Kraken LCD"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live2.gif"
       alt="Custom animated Kraken LCD screen sa pamamagitan ng NZXT CAM"
       width="48%" />
</p>

<a id="features"></a>
## Mga feature

| Kakayahan | Ano ang makukuha mo |
|---|---|
| **Free-form layout editor** | I-drag, i-resize, i-rotate, i-layer, i-lock, palitan ang pangalan, at eksaktong iposisyon ang bawat element. |
| **Mabilis na pag-edit sa preview** | I-double-click ang isang element para baguhin ang itsura nito sa mismong lugar, o gamitin ang toolbar na lumalabas sa tabi ng napiling element. |
| **Live NZXT CAM sensor data** | Gumawa ng custom displays para sa CPU, GPU, RAM, liquid temperature, power, frequency, at fan speed. |
| **Sensor graphics sa maraming istilo** | Pagsamahin ang radial, bar, circle, triangle, at history graphics sa iisang layout. |
| **Mga kulay na sumusunod sa sensor** | Nagbabago ang kulay ng text, sensor value, icon, at graphics habang tumataas ang temperatura at load. |
| **Live na panahon** | Ipakita ang kasalukuyang panahon, temperatura, at ilang araw na forecast para sa iyong lungsod. |
| **Orasan, petsa, at timer** | Digital at analog na orasan, custom na format ng petsa, countdown, at count up. |
| **Animated na background** | Gumamit ng mga kulay, gradient, lokal na larawan, GIF, MP4 video, GIPHY, direktang media URL, YouTube, at Pinterest. |
| **Now Playing integration** | Ipakita ang cover art, impormasyon ng track, progreso ng track, at visuals na sumasabay sa tunog mula sa lokal na Windows client. |
| **Mga laro sa Kraken LCD** | Laruin ang [Block Breaker](#games) sa bilog na screen ng cooler, gamit ang NZXT CAM window bilang controller. |
| **Explore at Library** | Mag-browse ng community presets, i-like ang mga paborito mo, i-edit ang bawat bahagi, at panatilihin ang sarili mong koleksyon. |
| **Ibahagi sa komunidad** | Ipadala ang sarili mong layout para ma-review at makita itong nai-publish sa Explore at sa Preset Gallery. |
| **Local-first storage** | Gumagamit ang presets ng LocalStorage; gumagamit ang local media ng IndexedDB at nananatili sa device mo. |
| **Multilingual editor** | Gamitin ang interface sa 25 suportadong wika. |

### Mga overlay element

Hinahati ng menu na Magdagdag ng overlay ang mga element sa apat na malinaw na kategorya:

| Nilalaman | Datos | Oras | Tunog |
|---|---|---|---|
| Teksto | Sensor | Orasan | Cover Art |
| Hugis | Panahon | Analog na Orasan | Teksto ng Now Playing |
| Icon | Radial Graphic | Petsa | Progress Graphic |
| Sticker | Bar Graphic | Countdown | Visualizer Bars |
| Larawan at GIF | Circle Graphic | Count Up | Visualizer Wave |
|  | Sensor Chart |  | Visualizer Circle |
|  | Triangle Graphic |  |  |

- **Teksto** mga pamagat, label, at caption na may Google Fonts, gradient fill, outline, at anino.
- **Hugis** mga panel, divider, at frame na may fill, gradient, border, at malambot na liwanag.
- **Icon** malaking icon library na puwedeng hanapan.
- **Sticker** maghanap at maglagay ng animated sticker mula sa GIPHY.
- **Larawan at GIF** gamitin ang isang larawan bilang full-screen na background o bilang malayang nakapuwestong foreground na larawan.
- **Sensor** anumang live na hardware value, na may buong kontrol sa unit at format.
- **Panahon** temperatura, kondisyon, feels like, pinakamataas at pinakamababa, humidity, hangin, tsansa ng ulan, UV index, pressure, pagsikat at paglubog ng araw, para sa ngayon, ngayong araw, bukas, o sa mga susunod na araw.
- **Radial, Bar, Circle, at Triangle Graphic** mga live na sensor gauge sa maraming istilo, na may gradient, border, anino, at naaayos na mga piraso.
- **Sensor Chart** live na graph ng kasaysayan ng sensor.
- **Countdown at Count Up** ang natitirang oras hanggang sa isang petsa (o sa susunod nitong pag-uulit) at ang lumipas na oras mula sa isang petsa ng simula.
- **Cover Art** ang cover ng tumutugtog na track sa limang istilo, may effects at singsing.
- **Progress Graphic** ang progreso ng tumutugtog na track sa maraming istilo.
- **Visualizer Bars, Wave, at Circle** real-time na audio spectrum visuals.

Hangga't maaari, pareho ang visual workflow ng lahat ng element: piliin ito sa preview o layer list, pagkatapos ay ayusin ang position, size, rotation, order, style, at type-specific settings. May sariling Layers panel na nagpapadali sa paghahanap, pagpapakita, pagtatago, at pag-aayos ng lahat ng element at ng background.

### Mga kulay na sumusunod sa sensor

Puwedeng kunin ng mga element na Teksto, Sensor, Icon, at graphics ang kulay nila mula sa live na sensor value. Pumili ng handang scale gaya ng Klasiko, Yelo at apoy, Puti papuntang pula, o Neon, o gumawa ng sarili mo: magdagdag ng mga color stop, i-drag sa puwesto, at pumili ng makinis o paisa-isang transition. Kaya puwedeng manatiling ice blue ang CPU reading kapag idle at maging pula kapag mabigat ang load, nang walang dagdag na setup.

### Hardware monitoring

Gumawa ng live layouts gamit ang available na NZXT CAM monitoring data, kabilang ang:

`CPU temperature` · `CPU load` · `CPU frequency` · `CPU power` · `CPU fan speed` · `GPU temperature` · `GPU load` · `GPU frequency` · `GPU power` · `GPU fan speed` · `RAM usage` · `liquid temperature` · `CPU + GPU power` · `pangalan ng CPU at GPU`

Maaaring awtomatikong piliin ng multi-GPU systems ang aktibong GPU o gumamit ng partikular na GPU. Nagbibigay din ang browser editor ng mock values kapag hindi available ang NZXT CAM API, kaya maaari pa ring magdisenyo at mag-preview ng layouts.

### Mga background at media

Gumamit ng solid color o gradient bilang base, pagkatapos ay magdagdag ng media mula sa:

- Local PNG, JPG, GIF, WebP, o MP4 files
- Mga animated GIF mula sa GIPHY
- Direct image at video URLs
- YouTube videos
- Pinterest media links
- Mga handang disenyo mula sa Explore

Maaaring iposisyon, i-scale, i-fit, at pagsamahin ang background media sa anumang overlay layout. Naka-store ang local files sa IndexedDB at hindi ina-upload ng NZXT-ESC.

### Presets, Explore, at Library

- Mag-save at mag-organize ng hanggang **20 custom presets** sa local Library.
- Bumuo ng bawat preset gamit ang hanggang **40 overlay elements**.
- Mag-import at mag-export ng editable preset files para sa backup o sharing.
- Tuklasin ang mga layout ng komunidad sa **Explore**, kasama ang mga pinili sa Trending at Sikat.
- I-like ang mga disenyong gusto mo at buksan ang detalyadong view bago idagdag ang mga ito.
- Magdagdag ng preset mula sa Explore, i-customize ang bawat bahagi, at gawin itong sa iyo.
- **Ibahagi sa komunidad:** ipadala ang sarili mong preset para ma-review at subaybayan ang status nito sa listahan ng iyong mga ipinadala.
- Tuklasin ang mga nada-download na disenyo sa [NZXT Kraken LCD Preset Gallery](https://nzxt-esc.com/gallery/).
- Panatilihing synchronized ang editing at Kraken rendering sa dalawang NZXT CAM views.

### Gabay sa loob ng editor

Nasa loob mismo ng editor ang maiikling tip na "Paano gamitin" at mga tutorial, nakatali sa element na napili mo, para matutunan mo ang bawat tool habang nagdidisenyo.

## Now Playing at Audio Visualizer

Ang optional Windows client na [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket) ay lokal na tumatakbo at nagpapadala ng media-session at audio-spectrum data sa NZXT-ESC sa pamamagitan ng local WebSocket connection.

Gamitin ito para magdagdag ng:

- **Cover Art** ang cover ng kasalukuyang track sa limang istilo, may effects at singsing
- **Teksto ng Now Playing** pamagat, artist, o album na may scrolling para sa mahahabang teksto
- **Progress Graphic** ang progreso ng tumutugtog na track sa maraming istilo
- **Visualizer Bars, Wave, at Circle** nako-customize na real-time na spectrum at waveform visuals

Hindi ito limitado sa Spotify. Binabasa ng companion app ang suportadong Windows media sessions at system audio output mula sa browsers, media players, at iba pang apps.

<a id="languages"></a>
## Mga wika

Kasalukuyang sinusuportahan ng editor ang:

`English` · `Türkçe` · `Español` · `Deutsch` · `Português` · `Français`
· `Italiano` · `日本語` · `ไทย` · `Polski` · `Svenska` · `Nederlands`
· `한국어` · `Русский` · `हिन्दी` · `Bahasa Indonesia` · `Čeština`
· `Filipino` · `العربية` · `Bahasa Melayu` · `Ελληνικά` · `繁體中文` · `Tiếng Việt` · `Українська` · `Magyar`

**Isinaling dokumentasyon:**
[English](../README.md) ·
[Türkçe](README.tr.md) ·
[Español](README.es.md) ·
[Deutsch](README.de.md) ·
[Português-BR](README.pt-BR.md) ·
[Français](README.fr.md) ·
[Italiano](README.it.md) ·
[日本語](README.ja.md) ·
[ไทย](README.th.md) ·
[Polski](README.pl.md) ·
[Svenska](README.sv.md) ·
[Nederlands](README.nl.md) ·
[한국어](README.ko.md) ·
[Русский](README.ru.md) ·
[हिन्दी](README.hi.md) ·
[Bahasa Indonesia](README.id.md) ·
[Čeština](README.cs.md) ·
[Filipino](README.fil.md) ·
[العربية](README.ar.md) ·
[Bahasa Melayu](README.ms.md) ·
[Ελληνικά](README.el.md) ·
[繁體中文](README.zh-TW.md) ·
[Tiếng Việt](README.vi.md) ·
[Українська](README.uk.md) ·
[Magyar](README.hu.md)

## Privacy at local storage

Idinisenyo ang NZXT-ESC sa paligid ng local browser storage:

- Naka-store ang preset configuration sa **LocalStorage**.
- Naka-store ang local images at videos sa **IndexedDB**.
- Hindi ipinapadala sa analytics ang NZXT CAM sensor readings at user-created presets.
- Hindi sinasadyang mangolekta ang app ng personally identifiable information.

Gumagamit ang production website ng **Google Tag Manager** at **Google Analytics 4** para sa optional na anonymous product analytics. Pinamamahalaan ng **CookieYes** ang consent kung saan kinakailangan, at ine-enable ang Google Analytics cookies ayon sa mga pinili ng user tungkol sa consent.

Ginagamit din ng deployed website ang **Cloudflare Web Analytics**, na pinapagana sa pamamagitan ng Cloudflare Pages at gumagana nang independiyente sa Google Tag Manager. Nagbibigay ito ng privacy-first na website traffic at performance analytics nang hindi gumagamit ng cookies o LocalStorage.

### Pag-ambag

Malugod na tinatanggap ang contributions at focused pull requests. Bago gumawa ng architectural changes, basahin ang:

- [CONTRIBUTING.md](../CONTRIBUTING.md)
- [Code of Conduct](../CODE_OF_CONDUCT.md)
- [Security Policy](../SECURITY.md)

<a id="faq"></a>
## FAQ

<details>
<summary><strong>Kailangan ko bang i-install ang NZXT-ESC?</strong></summary>

Hindi kailangan ng pangunahing editor ng hiwalay na installation. Buksan ito sa NZXT CAM Web Integration. Tanging optional music overlays lamang ang nangangailangan ng lokal na NowPlaying.WebSocket Windows client.

</details>

<details>
<summary><strong>Gumagana ba ang NZXT-ESC nang walang NZXT CAM?</strong></summary>

Maaaring buksan ang editor sa regular na browser at gumagamit ito ng mock sensor values para sa pagdisenyo. Kailangan ang NZXT CAM Web Integration para sa live hardware monitoring at output sa Kraken display.

</details>

<details>
<summary><strong>Aling NZXT Kraken models ang suportado?</strong></summary>

Sinusuportahan ng NZXT-ESC ang mga LCD-equipped na **NZXT Kraken Elite, Kraken Plus, Kraken (2023), at Kraken Z series** cooler na nagbibigay ng NZXT CAM Web Integration display mode.

Tingnan ang kumpletong listahan ng [Sinusuportahang mga NZXT Kraken LCD Model](#supported-nzxt-kraken-lcd-models).

</details>

<details>
<summary><strong>Saan naka-store ang presets at local media?</strong></summary>

Naka-store ang presets sa LocalStorage ng browser. Naka-store ang local images at videos sa IndexedDB. Regular na i-export ang mahahalagang presets kapag lilipat ng browser, Windows installation, o computer.

</details>

<details>
<summary><strong>Kailangan ba ng Spotify para sa Now Playing?</strong></summary>

Hindi. Gumagamit ang NowPlaying.WebSocket ng suportadong Windows media sessions at system audio, kaya maaari itong gumana sa browsers at iba pang compatible media apps.

</details>

<details>
<summary><strong>Mae-edit ba ang community presets?</strong></summary>

Oo. Ganap na nae-edit ang presets na na-import mula sa Explore pagkatapos idagdag sa Library.

</details>

<details>
<summary><strong>Puwede ko bang ibahagi ang sarili kong layout?</strong></summary>

Oo. Gamitin ang **Ibahagi sa komunidad** sa editor para ipadala ang iyong preset para ma-review. Lumalabas ang mga naaprubahang disenyo sa Explore at sa [Preset Gallery](https://nzxt-esc.com/gallery/).

</details>

<details>
<summary><strong>Saan kumukuha ng data ang Panahon element?</strong></summary>

Magdagdag ng Panahon element at ilagay ang iyong lungsod nang isang beses. Pagkatapos, ipapakita ng NZXT-ESC ang kasalukuyang panahon at forecast ng lungsod na iyon sa display ng iyong Kraken.

</details>

<details>
<summary><strong>Paano maglaro sa LCD ng NZXT Kraken?</strong></summary>

Buksan ang NZXT-ESC sa pamamagitan ng NZXT CAM Web Integration, piliin ang **Configure**, saka pindutin ang **Laro** sa tabi ng **Explore**. Lalabas ang Block Breaker sa screen ng iyong Kraken at magiging controller ang NZXT-ESC window. Sa screen ng Kraken nilalaro ang laro, kaya hindi ito gumagana sa karaniwang browser.

</details>

<details>
<summary><strong>Aling mga Kraken cooler ang kayang magpatakbo ng Block Breaker?</strong></summary>

Mga LCD Kraken model na puwedeng itakda sa NZXT CAM ang Web Integration frame rate sa 20 FPS o mas mataas, gaya ng Kraken Elite, Kraken Plus, at Kraken (2023). Hindi naaabot ng mga screen ng Kraken Z series ang frame rate na iyon.

</details>

<details>
<summary><strong>Paano gumagana ang Supporter Access?</strong></summary>

Independiyenteng dinedevelop at pinananatili ang NZXT-ESC. Pagkatapos mong magkaroon ng sapat na oras para talagang masubukan ang proyekto, maaaring tanungin ka ng NZXT-ESC kung gusto mong suportahan ang patuloy nitong development o magbigay sa sarili ng kaunti pang oras para magpasya.

Hindi kailangang pera ang ibig sabihin ng suporta. Ang feedback, bug reports, ideas, pagbabahagi ng proyekto, pagtulong sa iba na madiskubre ito, at iba pang makabuluhang kontribusyon ng komunidad ay tumutulong sa paglago ng NZXT-ESC.

Available ang Supporter Access Codes para sa mga supporter ng proyekto at maaari ding ibigay bilang regalo sa mga miyembro ng komunidad na makabuluhang nag-aambag sa NZXT-ESC.

Binibilang lamang ang usage time habang aktibong tumatakbo ang NZXT-ESC sa Kraken display.

</details>

<a id="license"></a>
## Lisensya

Inilalabas ang NZXT-ESC sa ilalim ng lisensyang **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**.

**Pinapayagan:** gamitin, ibahagi, at i-adapt ang NZXT-ESC para sa mga layuning hindi pangkomersyo, na may malinaw na pagkilala sa orihinal na proyekto at link sa lisensya.

**Commercial use:** ang pagbebenta, bundling, pagpapaupa, pagsasama sa bayad na produkto, o anumang ibang paggamit na pinagkakakitaan ay hindi saklaw ng lisensya at nangangailangan ng naunang nakasulat na pahintulot mula sa may-ari ng proyekto.

**Pangalan at logo:** hindi saklaw ng lisensya ang pangalan at logo ng NZXT-ESC. Hindi puwedeng ipakilala ang binago o ibinahaging bersyon bilang opisyal na proyekto o bilang inendorso nito.

Tingnan ang [LICENSE](../LICENSE) at ang [buong teksto ng lisensya](https://creativecommons.org/licenses/by-nc/4.0/legalcode).

## Suporta at komunidad

- **Website:** [nzxt-esc.com](https://nzxt-esc.com/)
- **YouTube:** [@nzxt-esc](https://youtube.com/@nzxt-esc)
- **Instagram:** [@nzxtesc](https://www.instagram.com/nzxtesc/)
- **Pinakabagong release:** [GitHub Releases](https://github.com/mrgogo7/nzxt-esc/releases/latest)
- **Bug reports at ideas:** [GitHub Issues](https://github.com/mrgogo7/nzxt-esc/issues)

I-follow ang NZXT-ESC sa YouTube at Instagram para sa mga showcase, bagong feature, tutorial, community setup, at project update.

Kung nakakuha ng lugar ang NZXT-ESC sa setup mo, maraming paraan para suportahan ang proyekto: magbahagi ng feedback at ideas, mag-report ng bugs, tumulong sa iba na madiskubre ang NZXT-ESC, mag-ambag sa komunidad - o bilhan lang ako ng kape.

Ang bawat uri ng kontribusyon ay tumutulong sa NZXT-ESC na umusad, habang ang coffee support ay tumutulong masakop ang gastos sa server, API, hosting, at maintenance.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

Ginawa ni **Gökhan AKGÜL (mRGogo)** – pinapagana ng kape at kaduda-dudang sleep schedule.
