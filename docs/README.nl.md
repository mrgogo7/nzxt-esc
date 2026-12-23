# NZXT-ESC - De beste NZXT Web Integration

### Geavanceerde editor voor schermindeling en aanpassing voor NZXT Kraken AIO

Pas je NZXT Kraken-lcd aan met drag-and-drop-indelingen, CPU-/GPU-temperaturen en systeemgegevens, sensorgrafieken, live weer, afbeeldingen, GIF's, video's, klokken, datums, aftellers, Now Playing, hoesafbeeldingen en audiovisualizers via **NZXT CAM Web Integration**. Nu kun je ook [games spelen op je Kraken-lcd](#games).

[![Latest Release](https://img.shields.io/github/v/release/mrgogo7/nzxt-esc?style=flat-square&label=release&color=8b5cf6)](https://github.com/mrgogo7/nzxt-esc/releases/latest)
[![NZXT CAM](https://img.shields.io/badge/NZXT%20CAM-Web%20Integration-8b5cf6?style=flat-square)](https://nzxt-esc.com/)
[![Languages](https://img.shields.io/badge/languages-25-22c55e?style=flat-square)](#languages)
[![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)](#license)

[Openen in NZXT CAM](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)
· [Webeditor openen](https://nzxt-esc.com/)
· [Games](#games)
· [Ondersteunde Kraken-modellen](#supported-nzxt-kraken-lcd-models)
· [Functies](#features)
· [Snel starten](#quick-start)
· [Veelgestelde vragen](#faq)

  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/nzxt-esc-editor.png"
       alt="NZXT-ESC versleepbare editor voor NZXT Kraken LCD-indelingen"
       width="70%" />

> [!NOTE]
> **NZXT-ESC is een onafhankelijk communityproject.** Het is niet verbonden met, gesponsord door of goedgekeurd door NZXT.

Als NZXT-ESC je setup heeft verbeterd, kun je de verdere ontwikkeling ondersteunen:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

## NZXT Kraken LCD aanpassen zonder vaste indelingen

NZXT-ESC maakt van het NZXT Kraken-scherm een vrij canvas. Plaats elke sensor, grafiek, klok, weerweergave, afbeelding of mediaelement precies waar jij wilt. Wijzig grootte, draai, volgorde, naam, vergrendeling en stijl direct in het voorbeeld en zie het resultaat live in NZXT CAM.

De hoofdeditor vereist **geen account** en **geen afzonderlijke installatie voor eindgebruikers**. Presets en lokale media blijven in de browseropslag. Optionele muziekoverlays gebruiken de lokale Windows-companionapp [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket).

<a id="games"></a>

## Speel games op het NZXT Kraken-lcd

<a href="https://nzxt-esc.com/">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Block-Breaker-v6.12.23.webp"
       alt="Block Breaker, een Kraken-lcd-game op een rond AIO-koelerscherm met boogvormige blokken, lasers, bommen en combo’s, gespeeld met NZXT-ESC"
       align="right"
       width="36%" />
</a>

Het scherm van je AIO-koeler kan meer dan temperaturen tonen. Speel **Block Breaker** gewoon op je Kraken: het spel draait op het ronde lcd en het NZXT-ESC-venster in NZXT CAM wordt je controller.

Het is gemaakt voor het ronde scherm: de rand van het display is de muur, de blokken zijn bogen en het batje beweegt langs de rand. Vang power-ups, rijg combo’s aaneen, vuur lasers en bommen af en kijk hoe ver je komt terwijl de levels moeilijker worden.

Open om te beginnen je NZXT-ESC-kaart in NZXT CAM, selecteer **Configure** en klik op **Spel** naast **Ontdekken**. Speel met de muis of met <kbd>A</kbd> / <kbd>D</kbd>. Er staan meer games op de planning.

<sub>Vereist in NZXT CAM een Web Integration-framerate van minstens 20 FPS en werkt daarom niet op schermen van de Kraken Z-serie (Z53, Z63, Z73).</sub>

<br clear="right" />

<a id="supported-nzxt-kraken-lcd-models"></a>

## Ondersteunde NZXT Kraken LCD-modellen

NZXT-ESC ondersteunt NZXT Kraken AIO-waterkoelers met LCD-displays en NZXT CAM Web Integration, waaronder de huidige en vorige generaties Kraken Elite, Kraken Plus, Kraken en Kraken Z-modellen.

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

NZXT-ESC past de indeling automatisch aan de resolutie, grootte en vorm van het Kraken LCD-display aan, zoals gerapporteerd via de NZXT CAM API, zodat aangepaste indelingen, sensoroverlays, geanimeerde achtergronden, afbeeldingen en media via NZXT CAM Web Integration kunnen worden weergegeven.

<a id="quick-start"></a>
## Snel starten

### Rechtstreeks openen in NZXT CAM

[![Open NZXT-ESC in NZXT CAM](https://img.shields.io/badge/Open%20NZXT--ESC%20in-NZXT%20CAM-8b5cf6?style=for-the-badge)](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)

1. Klik op **Open NZXT-ESC in NZXT CAM**.
2. Sta toe dat je browser NZXT CAM opent.
3. Bevestig **Load Web Integration**.
4. Open de nieuwe Web Integration-kaart en selecteer **Configure**.
5. Maak je indeling; wijzigingen worden gesynchroniseerd met het Kraken-display.

<details>
<summary><strong>Handmatige configuratie in NZXT CAM</strong></summary>

1. Open **NZXT CAM**.
2. Ga naar **Lighting → Kraken → LCD Display**.
3. Selecteer **Web Integration**.
4. Open de instellingen van **Custom Web Integration**.
5. Voer in:

   ```text
   https://nzxt-esc.com/
   ```

6. Selecteer **Apply** en daarna **Add as Card**.
7. Open de nieuwe kaart en selecteer **Configure**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/40ddafa3-77b9-4320-b50a-9df137cfd4e7"
       alt="Configuratiescherm van NZXT CAM Web Integration"
       width="48%" />
  <img src="https://github.com/user-attachments/assets/445b8470-219a-45b2-b4e4-b10ba034ee99"
       alt="NZXT-ESC toevoegen als NZXT CAM Web Integration-kaart"
       width="48%" />
</p>

</details>

## Bekijk het in actie

<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo1.gif"
       alt="Aangepaste NZXT Kraken LCD-preset gemaakt met NZXT-ESC"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo2.gif"
       alt="Geanimeerde NZXT Kraken-display-indeling in NZXT-ESC"
       width="48%" />
</p>
<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live1.gif"
       alt="Live NZXT CAM-sensoroverlay op een Kraken LCD"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live2.gif"
       alt="Aangepast geanimeerd Kraken LCD-scherm via NZXT CAM"
       width="48%" />
</p>

<a id="features"></a>
## Functies

| Mogelijkheid | Wat je eraan hebt |
|---|---|
| **Vrije indelingseditor** | Versleep, schaal, roteer, rangschik in lagen, vergrendel, hernoem en positioneer elk element nauwkeurig. |
| **Snel bewerken in het voorbeeld** | Dubbelklik op een element om het uiterlijk ter plekke aan te passen, of gebruik de werkbalk naast het geselecteerde element. |
| **Live NZXT CAM-sensordata** | Maak aangepaste weergaven voor CPU, GPU, RAM, vloeistoftemperatuur, vermogen, frequentie en ventilatorsnelheid. |
| **Sensorgrafieken in veel stijlen** | Combineer radiale, balk-, cirkel-, driehoek- en geschiedenisgrafieken in één indeling. |
| **Kleuren die je sensoren volgen** | Laat tekst, sensorwaarden, pictogrammen en grafieken van kleur veranderen als temperatuur en belasting stijgen. |
| **Live weer** | Toon actuele omstandigheden, temperatuur en een meerdaagse verwachting voor jouw stad. |
| **Klokken, datums en timers** | Digitale en analoge klokken, eigen datumnotaties, aftellen en optellen. |
| **Geanimeerde achtergronden** | Gebruik kleuren, verlopen, lokale afbeeldingen, GIF's, MP4-video, GIPHY, directe media-URL's, YouTube en Pinterest. |
| **Now Playing-integratie** | Toon hoesafbeelding, trackinfo, trackvoortgang en geluidsreactieve visuals via een lokale Windows-client. |
| **Games op het Kraken-lcd** | Speel [Block Breaker](#games) op het ronde koelerscherm, met het NZXT CAM-venster als controller. |
| **Explore en Library** | Blader door community-presets, like je favorieten, bewerk elk onderdeel en beheer je eigen collectie. |
| **Delen met de community** | Stuur je eigen indeling in ter beoordeling en zie hem gepubliceerd in Explore en in de Preset-galerij. |
| **Lokale opslag voorop** | Presets gebruiken LocalStorage; lokale media gebruiken IndexedDB en blijven op je apparaat. |
| **Meertalige editor** | Gebruik de interface in 25 ondersteunde talen. |

### Overlay-elementen

Het menu Overlay toevoegen deelt de elementen in vier duidelijke categorieën in:

| Inhoud | Gegevens | Tijd | Audio |
|---|---|---|---|
| Tekst | Sensor | Klok | Hoesafbeelding |
| Vorm | Weer | Analoge klok | Nu afspelende tekst |
| Pictogram | Radiale Grafiek | Datum | Voortgangsgrafiek |
| Sticker | Balkgrafiek | Aftellen | Visualizer-balken |
| Afbeeldingen & GIF's | Cirkelgrafiek | Optellen | Visualizer-golf |
|  | Sensorgrafiek |  | Visualizer-cirkel |
|  | Driehoekgrafiek |  |  |

- **Tekst** titels, labels en bijschriften met Google Fonts, verloopvulling, omlijning en schaduw.
- **Vorm** panelen, scheidingslijnen en kaders met vulling, verloop, rand en zacht licht.
- **Pictogram** een grote, doorzoekbare pictogrammenbibliotheek.
- **Sticker** zoek en plaats geanimeerde stickers van GIPHY.
- **Afbeeldingen & GIF's** gebruik een afbeelding als achtergrond op volledig scherm of als vrij te plaatsen voorgrondafbeelding.
- **Sensor** elke live hardwarewaarde, met volledige controle over eenheden en notatie.
- **Weer** temperatuur, omstandigheden, gevoelstemperatuur, maximum en minimum, luchtvochtigheid, wind, kans op regen, UV-index, luchtdruk, zonsopkomst en zonsondergang, voor nu, vandaag, morgen of de komende dagen.
- **Radiale Grafiek, Balkgrafiek, Cirkelgrafiek en Driehoekgrafiek** live sensormeters in veel stijlen, met verlopen, randen, schaduwen en instelbare segmenten.
- **Sensorgrafiek** een live geschiedenisgrafiek van een sensor.
- **Aftellen en Optellen** de tijd tot een datum (of de volgende herhaling ervan) en de tijd sinds een startdatum.
- **Hoesafbeelding** de hoes van de spelende track in vijf stijlen, met effecten en een ring.
- **Voortgangsgrafiek** de voortgang van de spelende track in veel stijlen.
- **Visualizer-balken, -golf en -cirkel** realtime audiospectrum-visuals.

Waar mogelijk gebruiken alle elementen dezelfde visuele workflow: selecteer het element in de preview of lagenlijst en pas daarna positie, grootte, rotatie, volgorde, stijl en typespecifieke instellingen aan. Een eigen Lagen-paneel houdt alle elementen en de achtergrond overzichtelijk: vinden, tonen, verbergen en herschikken.

### Kleuren die je sensoren volgen

Tekst-, Sensor-, Pictogram- en grafiekelementen kunnen hun kleur uit een live sensorwaarde halen. Kies een kant-en-klare schaal zoals Klassiek, IJs en vuur, Van wit naar rood of Neon, of maak je eigen schaal: voeg kleurpunten toe, sleep ze op hun plek en kies vloeiende of getrapte overgangen. Zo blijft een CPU-waarde ijsblauw in rust en kleurt hij rood onder belasting, zonder extra instellingen.

### Hardwaremonitoring

Maak live-indelingen met beschikbare NZXT CAM-monitoringgegevens, waaronder:

`CPU-temperatuur` · `CPU-belasting` · `CPU-frequentie` · `CPU-vermogen` · `CPU-ventilatorsnelheid` · `GPU-temperatuur` · `GPU-belasting` · `GPU-frequentie` · `GPU-vermogen` · `GPU-ventilatorsnelheid` · `RAM-gebruik` · `vloeistoftemperatuur` · `CPU- + GPU-vermogen` · `CPU- en GPU-namen`

Systemen met meerdere GPU's kunnen automatisch de actieve GPU selecteren of een specifieke GPU gebruiken. De browsereditor toont ook voorbeeldwaarden wanneer de NZXT CAM API niet beschikbaar is, zodat indelingen nog steeds kunnen worden ontworpen en bekeken.

### Achtergronden en media

Gebruik een effen kleur of verloop als basis en voeg vervolgens media toe uit:

- Lokale PNG-, JPG-, GIF-, WebP- of MP4-bestanden
- Geanimeerde GIF's van GIPHY
- Directe afbeeldings- en video-URL's
- YouTube-video's
- Pinterest-medialinks
- Kant-en-klare ontwerpen uit Explore

Achtergrondmedia kunnen worden gepositioneerd, geschaald, passend gemaakt en gecombineerd met elke overlay-indeling. Lokale bestanden worden opgeslagen in IndexedDB en niet door NZXT-ESC geüpload.

### Presets, Explore en Library

- Sla maximaal **20 aangepaste presets** op en organiseer ze in de lokale Library.
- Bouw elke preset met maximaal **40 overlay-elementen**.
- Importeer en exporteer bewerkbare presetbestanden voor back-up of delen.
- Ontdek community-indelingen in **Explore**, met Trending- en Populair-selecties.
- Like de ontwerpen die je mooi vindt en bekijk ze in de detailweergave voordat je ze toevoegt.
- Voeg een Explore-preset toe, pas elk onderdeel aan en maak hem helemaal van jou.
- **Delen met de community:** stuur je eigen preset in ter beoordeling en volg de status in je lijst met inzendingen.
- Ontdek downloadbare ontwerpen in de [NZXT Kraken LCD Preset-galerij](https://nzxt-esc.com/gallery/).
- Houd bewerking en Kraken-rendering gesynchroniseerd tussen de twee NZXT CAM-weergaven.

### Hulp in de editor

Korte "Hoe gebruik je dit"-tips en tutorials staan direct in de editor, gekoppeld aan het geselecteerde element, zodat je elk hulpmiddel leert kennen terwijl je ontwerpt.

## Now Playing en audiovisualizer

De optionele Windows-client [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket) draait lokaal en stuurt mediasessie- en audiospectrumgegevens via een lokale WebSocket-verbinding naar NZXT-ESC.

Gebruik deze om toe te voegen:

- **Hoesafbeelding** de hoes van de huidige track in vijf stijlen, met effecten en een ring
- **Nu afspelende tekst** titel, artiest of album met scrollende tekst voor lange namen
- **Voortgangsgrafiek** de voortgang van de spelende track in veel stijlen
- **Visualizer-balken, -golf en -cirkel** aanpasbare realtime spectrum- en golfvormvisuals

De integratie is niet beperkt tot Spotify. De companionapp leest ondersteunde Windows-mediasessies en systeemgeluid uit browsers, mediaspelers en andere apps.

<a id="languages"></a>
## Talen

De editor ondersteunt momenteel:

`English` · `Türkçe` · `Español` · `Deutsch` · `Português` · `Français`
· `Italiano` · `日本語` · `ไทย` · `Polski` · `Svenska` · `Nederlands`
· `한국어` · `Русский` · `हिन्दी` · `Bahasa Indonesia` · `Čeština`
· `Filipino` · `العربية` · `Bahasa Melayu` · `Ελληνικά` · `繁體中文` · `Tiếng Việt` · `Українська` · `Magyar`

**Vertaalde documentatie:**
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

## Privacy en lokale opslag

NZXT-ESC is ontworpen rond lokale browseropslag:

- Presetconfiguratie wordt opgeslagen in **LocalStorage**.
- Lokale afbeeldingen en video's worden opgeslagen in **IndexedDB**.
- NZXT CAM-sensorwaarden en door gebruikers gemaakte presets worden niet naar analytics gestuurd.
- De app verzamelt niet bewust persoonlijk identificeerbare informatie.

De productiewebsite gebruikt **Google Tag Manager** en **Google Analytics 4** voor optionele anonieme productanalyse. **CookieYes** beheert toestemming waar dat vereist is, en Google Analytics-cookies worden ingeschakeld op basis van de toestemmingskeuzes van de gebruiker.

De gepubliceerde website gebruikt ook **Cloudflare Web Analytics**, ingeschakeld via Cloudflare Pages en onafhankelijk van Google Tag Manager. Dit biedt privacyvriendelijke website-verkeer- en prestatieanalyse zonder gebruik van cookies of LocalStorage.

### Bijdragen

Bijdragen en gerichte pull requests zijn welkom. Lees vóór architectuurwijzigingen:

- [CONTRIBUTING.md](../CONTRIBUTING.md)
- [Gedragscode](../CODE_OF_CONDUCT.md)
- [Beveiligingsbeleid](../SECURITY.md)

<a id="faq"></a>
## Veelgestelde vragen

<details>
<summary><strong>Moet ik NZXT-ESC installeren?</strong></summary>

De hoofdeditor vereist geen aparte installatie. Open hem via NZXT CAM Web Integration. Alleen de optionele muziekoverlays vereisen de lokale Windows-client NowPlaying.WebSocket.

</details>

<details>
<summary><strong>Werkt NZXT-ESC zonder NZXT CAM?</strong></summary>

De editor kan in een gewone browser worden geopend en gebruikt gesimuleerde sensorwaarden voor het ontwerpen. Live hardwaremonitoring en uitvoer op het Kraken-display vereisen NZXT CAM Web Integration.

</details>

<details>
<summary><strong>Welke NZXT Kraken-modellen worden ondersteund?</strong></summary>

NZXT-ESC ondersteunt LCD-uitgeruste **NZXT Kraken Elite-, Kraken Plus-, Kraken (2023)- en Kraken Z-serie**-koelers die de weergavemodus NZXT CAM Web Integration bieden.

Bekijk de volledige lijst met [ondersteunde NZXT Kraken LCD-modellen](#supported-nzxt-kraken-lcd-models).

</details>

<details>
<summary><strong>Waar worden presets en lokale media opgeslagen?</strong></summary>

Presets worden opgeslagen in LocalStorage van de browser. Lokale afbeeldingen en video's worden opgeslagen in IndexedDB. Exporteer belangrijke presets regelmatig wanneer je van browser, Windows-installatie of computer wisselt.

</details>

<details>
<summary><strong>Vereist Now Playing Spotify?</strong></summary>

Nee. NowPlaying.WebSocket gebruikt ondersteunde Windows-mediasessies en systeemgeluid en kan daardoor met browsers en andere compatibele media-apps werken.

</details>

<details>
<summary><strong>Kunnen communitypresets worden bewerkt?</strong></summary>

Ja. Presets die vanuit Explore zijn geïmporteerd, zijn volledig bewerkbaar nadat ze aan de Library zijn toegevoegd.

</details>

<details>
<summary><strong>Kan ik mijn eigen indeling delen?</strong></summary>

Ja. Gebruik **Delen met de community** in de editor om je preset ter beoordeling in te sturen. Goedgekeurde ontwerpen verschijnen in Explore en in de [Preset-galerij](https://nzxt-esc.com/gallery/).

</details>

<details>
<summary><strong>Waar haalt het Weer-element zijn gegevens vandaan?</strong></summary>

Voeg een Weer-element toe en vul één keer je stad in. NZXT-ESC toont dan de actuele omstandigheden en de verwachting voor die stad op je Kraken-scherm.

</details>

<details>
<summary><strong>Hoe speel ik games op een NZXT Kraken-lcd?</strong></summary>

Open NZXT-ESC via NZXT CAM Web Integration, selecteer **Configure** en klik op **Spel** naast **Ontdekken**. Block Breaker verschijnt op je Kraken-scherm en het NZXT-ESC-venster wordt de controller. Je speelt op het scherm van de Kraken, dus in een gewone browser werkt het niet.

</details>

<details>
<summary><strong>Op welke Kraken-koelers draait Block Breaker?</strong></summary>

Op Kraken-modellen met lcd waarbij je in NZXT CAM de Web Integration op 20 FPS of hoger kunt zetten, zoals Kraken Elite, Kraken Plus en Kraken (2023). Schermen van de Kraken Z-serie halen die framerate niet.

</details>

<details>
<summary><strong>Hoe werkt Supporter Access?</strong></summary>

NZXT-ESC wordt onafhankelijk ontwikkeld en onderhouden. Nadat je genoeg tijd hebt gehad om het project echt te ervaren, kan NZXT-ESC je vragen of je de voortdurende ontwikkeling ervan wilt steunen of liever nog wat extra bedenktijd wilt.

Steun hoeft geen geld te zijn. Feedback, bugmeldingen, ideeën, het project delen, anderen helpen het te ontdekken en andere waardevolle bijdragen aan de community helpen NZXT-ESC allemaal om te groeien.

Supporter Access-codes zijn beschikbaar voor supporters van het project en kunnen ook worden weggegeven aan community-leden die op een waardevolle manier bijdragen aan NZXT-ESC.

Gebruikstijd wordt alleen geteld terwijl NZXT-ESC actief op het Kraken-display draait.

</details>

<a id="license"></a>
## Licentie

NZXT-ESC wordt uitgebracht onder de licentie **Creative Commons Naamsvermelding-NietCommercieel 4.0 Internationaal (CC BY-NC 4.0)**.

**Toegestaan:** NZXT-ESC gebruiken, delen en aanpassen voor niet-commerciële doeleinden, met duidelijke vermelding van het oorspronkelijke project en een link naar de licentie.

**Commercieel gebruik:** verkopen, bundelen, verhuren, integreren in een betaald product of elk ander gebruik met winstoogmerk valt niet onder de licentie en vereist voorafgaande schriftelijke toestemming van de projecteigenaar.

**Naam en logo:** de licentie geldt niet voor de naam en het logo van NZXT-ESC. Aangepaste of gedeelde versies mogen niet worden gepresenteerd als het officiële project of als door het project goedgekeurd.

Bekijk [LICENSE](../LICENSE) en de [volledige licentietekst](https://creativecommons.org/licenses/by-nc/4.0/legalcode).

## Ondersteuning en community

- **Website:** [nzxt-esc.com](https://nzxt-esc.com/)
- **YouTube:** [@nzxt-esc](https://youtube.com/@nzxt-esc)
- **Instagram:** [@nzxtesc](https://www.instagram.com/nzxtesc/)
- **Nieuwste release:** [GitHub Releases](https://github.com/mrgogo7/nzxt-esc/releases/latest)
- **Bugmeldingen en ideeën:** [GitHub Issues](https://github.com/mrgogo7/nzxt-esc/issues)

Volg NZXT-ESC op YouTube en Instagram voor showcases, nieuwe functies, tutorials, community-opstellingen en projectupdates.

Als NZXT-ESC een vaste plek in je setup heeft veroverd, zijn er veel manieren om het project te steunen: deel feedback en ideeën, meld bugs, help anderen NZXT-ESC te ontdekken, draag bij aan de community - of trakteer me gewoon op een kopje koffie.

Elke vorm van bijdrage helpt NZXT-ESC vooruit, terwijl koffiesteun helpt de kosten voor server, API, hosting en onderhoud te dekken.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

Gebouwd door **Gökhan AKGÜL (mRGogo)** - aangedreven door koffie en twijfelachtige slaapschema's.
