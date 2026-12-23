# NZXT-ESC - Den bästa NZXT Web Integration

### Avancerad layout- och skärmanpassningsredigerare för NZXT Kraken AIO

Anpassa din NZXT Kraken-LCD med dra-och-släpp-layouter, CPU-/GPU-temperaturer och systemdata, sensorgrafik, väder i realtid, bilder, GIF:ar, videor, klockor, datum, nedräkningar, Now Playing, omslagsbilder och ljudvisualiserare via **NZXT CAM Web Integration**. Nu kan du även [spela spel på din Kraken-LCD](#games).

[![Latest Release](https://img.shields.io/github/v/release/mrgogo7/nzxt-esc?style=flat-square&label=release&color=8b5cf6)](https://github.com/mrgogo7/nzxt-esc/releases/latest)
[![NZXT CAM](https://img.shields.io/badge/NZXT%20CAM-Web%20Integration-8b5cf6?style=flat-square)](https://nzxt-esc.com/)
[![Languages](https://img.shields.io/badge/languages-25-22c55e?style=flat-square)](#languages)
[![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)](#license)

[Öppna i NZXT CAM](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)
· [Öppna webbredigeraren](https://nzxt-esc.com/)
· [Spel](#games)
· [Kraken-modeller som stöds](#supported-nzxt-kraken-lcd-models)
· [Funktioner](#features)
· [Snabbstart](#quick-start)
· [Vanliga frågor](#faq)

  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/nzxt-esc-editor.png"
       alt="NZXT-ESC dra-och-släpp-redigerare för NZXT Kraken LCD-layout"
       width="70%" />

> [!NOTE]
> **NZXT-ESC är ett oberoende communityprojekt.** Det är inte anslutet till, sponsrat av eller godkänt av NZXT.

Om NZXT-ESC förbättrade din setup kan du stödja den fortsatta utvecklingen:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

## Anpassa NZXT Kraken LCD utan fasta layouter

NZXT-ESC förvandlar NZXT Kraken-skärmen till en fri arbetsyta. Placera varje sensor, grafik, klocka, väderruta, bild eller mediaelement precis där du vill. Ändra storlek, rotera, ordna om, byt namn, lås och styla direkt i förhandsvisningen och se resultatet live i NZXT CAM.

Grundredigeraren kräver **inget konto** och **ingen separat installation för slutanvändaren**. Presets och lokala medier stannar i webbläsarens lagring. Valfria musiköverlägg använder den lokala Windows-kompanjonappen [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket).

<a id="games"></a>

## Spela spel på NZXT Kraken LCD

<a href="https://nzxt-esc.com/">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Block-Breaker-v6.12.23.webp"
       alt="Block Breaker, ett Kraken LCD-spel på en rund AIO-kylarskärm med bågformade block, lasrar, bomber och kombos, spelat med NZXT-ESC"
       align="right"
       width="36%" />
</a>

Skärmen på din AIO-kylare kan mer än att visa temperaturer. Spela **Block Breaker** direkt på din Kraken: spelet körs på den runda LCD-skärmen och NZXT-ESC-fönstret i NZXT CAM blir din handkontroll.

Det är gjort för den runda skärmen: skärmens kant är väggen, blocken är bågar och racket rör sig längs kanten. Fånga power-ups, bygg kombos, avfyra lasrar och bomber och se hur långt du kommer när banorna blir svårare.

Börja genom att öppna ditt NZXT-ESC-kort i NZXT CAM, välj **Configure** och tryck på **Spel** bredvid **Utforska**. Spela med musen eller <kbd>A</kbd> / <kbd>D</kbd>. Fler spel är planerade.

<sub>Kräver en bildfrekvens på minst 20 FPS för Web Integration i NZXT CAM och fungerar därför inte på skärmar i Kraken Z-serien (Z53, Z63, Z73).</sub>

<br clear="right" />

<a id="supported-nzxt-kraken-lcd-models"></a>

## NZXT Kraken LCD-modeller som stöds

NZXT-ESC stöder NZXT Kraken AIO-vätskekylare med LCD-skärmar och NZXT CAM Web Integration, inklusive nuvarande och tidigare generationers Kraken Elite, Kraken Plus, Kraken och Kraken Z-modeller.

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

NZXT-ESC anpassar automatiskt layouten efter Kraken LCD-skärmens upplösning, storlek och skärmform som rapporteras via NZXT CAM API, vilket gör att anpassade layouter, sensoröverlägg, animerade bakgrunder, grafik och medier kan renderas via NZXT CAM Web Integration.

<a id="quick-start"></a>
## Snabbstart

### Öppna direkt i NZXT CAM

[![Open NZXT-ESC in NZXT CAM](https://img.shields.io/badge/Open%20NZXT--ESC%20in-NZXT%20CAM-8b5cf6?style=for-the-badge)](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)

1. Klicka på **Open NZXT-ESC in NZXT CAM**.
2. Tillåt webbläsaren att öppna NZXT CAM.
3. Bekräfta **Load Web Integration**.
4. Öppna det nya Web Integration-kortet och välj **Configure**.
5. Skapa din layout; ändringarna synkroniseras med Kraken-skärmen.

<details>
<summary><strong>Manuell installation i NZXT CAM</strong></summary>

1. Öppna **NZXT CAM**.
2. Gå till **Lighting → Kraken → LCD Display**.
3. Välj **Web Integration**.
4. Öppna inställningarna för **Custom Web Integration**.
5. Ange:

   ```text
   https://nzxt-esc.com/
   ```

6. Välj **Apply** och därefter **Add as Card**.
7. Öppna det nya kortet och välj **Configure**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/40ddafa3-77b9-4320-b50a-9df137cfd4e7"
       alt="Inställningsskärm för NZXT CAM Web Integration"
       width="48%" />
  <img src="https://github.com/user-attachments/assets/445b8470-219a-45b2-b4e4-b10ba034ee99"
       alt="Lägg till NZXT-ESC som ett NZXT CAM Web Integration-kort"
       width="48%" />
</p>

</details>

## Se det i praktiken

<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo1.gif"
       alt="Anpassat NZXT Kraken LCD-preset skapat med NZXT-ESC"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo2.gif"
       alt="Animerad NZXT Kraken-skärmlayout i NZXT-ESC"
       width="48%" />
</p>
<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live1.gif"
       alt="Liveöverlägg med NZXT CAM-sensordata på en Kraken LCD"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live2.gif"
       alt="Anpassad animerad Kraken LCD-skärm via NZXT CAM"
       width="48%" />
</p>

<a id="features"></a>
## Funktioner

| Funktion | Vad du får |
|---|---|
| **Friformsredigerare** | Dra, skala, rotera, lagerordna, lås, byt namn och placera varje element exakt. |
| **Snabbredigering i förhandsvisningen** | Dubbelklicka på ett element för att ändra utseendet på plats, eller använd verktygsfältet som visas bredvid det markerade elementet. |
| **Live-sensordata från NZXT CAM** | Bygg egna displayer för CPU, GPU, RAM, vätsketemperatur, effekt, frekvens och fläkthastighet. |
| **Sensorgrafik i många stilar** | Kombinera radiell grafik, stapel-, cirkel-, triangel- och historikgrafik i en och samma layout. |
| **Färger som följer dina sensorer** | Låt text, sensorvärden, ikoner och grafik byta färg när temperatur och belastning stiger. |
| **Väder i realtid** | Visa aktuellt väder, temperatur och en prognos för flera dagar för din stad. |
| **Klockor, datum och timers** | Digitala och analoga klockor, egna datumformat, nedräkning och uppräkning. |
| **Animerade bakgrunder** | Använd färger, gradienter, lokala bilder, GIF:ar, MP4-video, GIPHY, direkta medie-URL:er, YouTube och Pinterest. |
| **Now Playing-integration** | Visa omslagsbild, spårinfo, spårförlopp och ljudreaktiva visuella effekter från en lokal Windows-klient. |
| **Spel på Kraken-skärmen** | Spela [Block Breaker](#games) på kylarens runda skärm, med NZXT CAM-fönstret som handkontroll. |
| **Explore och Library** | Bläddra bland communityns presets, gilla dina favoriter, redigera varje del och håll din egen samling. |
| **Dela med communityn** | Skicka in din egen layout för granskning och se den publiceras i Explore och i Preset-galleriet. |
| **Lokal lagring först** | Presets använder LocalStorage; lokala medier använder IndexedDB och stannar på enheten. |
| **Flerspråkig redigerare** | Använd gränssnittet på 25 språk. |

### Överläggselement

Menyn Lägg till överlagring delar in elementen i fyra tydliga kategorier:

| Innehåll | Data | Tid | Ljud |
|---|---|---|---|
| Text | Sensor | Klocka | Omslagsbild |
| Form | Väder | Analog klocka | Nu spelas text |
| Ikon | Radiell Grafik | Datum | Förloppsgrafik |
| Klistermärke | Stapelgrafik | Nedräkning | Visualizer-staplar |
| Bilder och GIF:ar | Cirkelgrafik | Uppräkning | Visualizer-våg |
|  | Sensordiagram |  | Visualizer-cirkel |
|  | Triangelgrafik |  |  |

- **Text** rubriker, etiketter och bildtexter med Google Fonts, gradientfyllning, kontur och skugga.
- **Form** paneler, avdelare och ramar med fyllning, gradient, kant och mjukt ljus.
- **Ikon** ett stort, sökbart ikonbibliotek.
- **Klistermärke** sök och placera animerade klistermärken från GIPHY.
- **Bilder och GIF:ar** använd en bild som helskärmsbakgrund eller som fritt placerad förgrundsbild.
- **Sensor** valfritt hårdvaruvärde i realtid, med full kontroll över enheter och format.
- **Väder** temperatur, väderläge, känns som, högsta och lägsta, luftfuktighet, vind, risk för regn, UV-index, lufttryck, soluppgång och solnedgång, för nu, i dag, i morgon eller kommande dagar.
- **Radiell Grafik, Stapelgrafik, Cirkelgrafik och Triangelgrafik** sensormätare i realtid i många stilar, med gradienter, kanter, skuggor och justerbara segment.
- **Sensordiagram** ett historikdiagram för en sensor i realtid.
- **Nedräkning och Uppräkning** tiden kvar till ett datum (eller nästa upprepning) och tiden sedan ett startdatum.
- **Omslagsbild** omslaget till spåret som spelas i fem stilar, med effekter och ring.
- **Förloppsgrafik** förloppet för spåret som spelas i många stilar.
- **Visualizer-staplar, -våg och -cirkel** ljudspektrum i realtid.

Där det är möjligt använder alla element samma visuella arbetsflöde: välj elementet i förhandsvisningen eller lagerlistan och justera sedan position, storlek, rotation, ordning, stil och typspecifika inställningar. En egen Lager-panel gör det enkelt att hitta, visa, dölja och ordna om alla element och bakgrunden.

### Färger som följer dina sensorer

Text-, Sensor-, Ikon- och grafikelement kan hämta sin färg från ett sensorvärde i realtid. Välj en färdig skala som Klassisk, Is och eld, Vitt till rött eller Neon, eller bygg en egen: lägg till färgstopp, dra dem på plats och välj mjuka eller stegvisa övergångar. En CPU-avläsning kan då vara isblå i vila och bli röd under belastning, utan någon extra inställning.

### Hårdvaruövervakning

Skapa live-layouter med tillgängliga övervakningsdata från NZXT CAM, bland annat:

`CPU-temperatur` · `CPU-belastning` · `CPU-frekvens` · `CPU-effekt` · `CPU-fläkthastighet` · `GPU-temperatur` · `GPU-belastning` · `GPU-frekvens` · `GPU-effekt` · `GPU-fläkthastighet` · `RAM-användning` · `vätsketemperatur` · `CPU- + GPU-effekt` · `CPU- och GPU-namn`

System med flera GPU:er kan automatiskt välja den aktiva GPU:n eller använda en bestämd GPU. Webbläsarredigeraren visar även exempelvärden när NZXT CAM API inte är tillgängligt, så layouter kan fortfarande skapas och förhandsgranskas.

### Bakgrunder och medier

Använd en solid färg eller gradient som bas och lägg sedan till medier från:

- Lokala PNG-, JPG-, GIF-, WebP- eller MP4-filer
- Animerade GIF:ar från GIPHY
- Direkta bild- och video-URL:er
- YouTube-videor
- Pinterest-medielänkar
- Färdiga designer från Explore

Bakgrundsmedier kan placeras, skalas, passas in och kombineras med valfri överläggslayout. Lokala filer lagras i IndexedDB och laddas inte upp av NZXT-ESC.

### Presets, Explore och Library

- Spara och organisera upp till **20 egna presets** i det lokala Library.
- Bygg varje preset med upp till **40 överläggselement**.
- Importera och exportera redigerbara presetfiler för säkerhetskopiering eller delning.
- Upptäck communityns layouter i **Explore**, med urvalen Trendar och Populär.
- Gilla designerna du tycker om och öppna detaljvyn innan du lägger till dem.
- Lägg till en preset från Explore, anpassa varje del och gör den till din egen.
- **Dela med communityn:** skicka in din egen preset för granskning och följ statusen i din lista över inskick.
- Upptäck nedladdningsbara designer i [NZXT Kraken LCD Preset-galleriet](https://nzxt-esc.com/gallery/).
- Håll redigering och Kraken-rendering synkroniserade mellan de två NZXT CAM-vyerna.

### Inbyggd vägledning

Korta "Så använder du"-tips och guider finns direkt i editorn, kopplade till elementet du har markerat, så att du lär dig varje verktyg medan du skapar.

## Now Playing och ljudvisualiserare

Den valfria Windows-klienten [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket) körs lokalt och skickar mediesessions- och ljudspektrumdata till NZXT-ESC via en lokal WebSocket-anslutning.

Använd den för att lägga till:

- **Omslagsbild** omslaget till aktuellt spår i fem stilar, med effekter och ring
- **Nu spelas text** titel, artist eller album med rullande text för långa namn
- **Förloppsgrafik** förloppet för spåret som spelas i många stilar
- **Visualizer-staplar, -våg och -cirkel** anpassningsbara spektrum- och vågformseffekter i realtid

Integrationen är inte begränsad till Spotify. Kompanjonappen läser kompatibla Windows-mediesessioner och systemljud från webbläsare, mediespelare och andra appar.

<a id="languages"></a>
## Språk

Redigeraren stöder för närvarande:

`English` · `Türkçe` · `Español` · `Deutsch` · `Português` · `Français`
· `Italiano` · `日本語` · `ไทย` · `Polski` · `Svenska` · `Nederlands`
· `한국어` · `Русский` · `हिन्दी` · `Bahasa Indonesia` · `Čeština`
· `Filipino` · `العربية` · `Bahasa Melayu` · `Ελληνικά` · `繁體中文` · `Tiếng Việt` · `Українська` · `Magyar`

**Översatt dokumentation:**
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

## Integritet och lokal lagring

NZXT-ESC är byggt kring lokal webbläsarlagring:

- Presetkonfiguration sparas i **LocalStorage**.
- Lokala bilder och videor sparas i **IndexedDB**.
- NZXT CAM-sensorvärden och användarskapade presets skickas inte till analystjänster.
- Appen samlar inte avsiktligt in personligt identifierbar information.

Produktionswebbplatsen använder **Google Tag Manager** och **Google Analytics 4** för valfri anonym produktanalys. **CookieYes** hanterar samtycke där det krävs, och Google Analytics-cookies aktiveras enligt användarens samtyckesval.

Den driftsatta webbplatsen använder även **Cloudflare Web Analytics**, aktiverat via Cloudflare Pages och fristående från Google Tag Manager. Det ger integritetsvänlig webbplatstrafik- och prestandaanalys utan att använda cookies eller LocalStorage.

### Bidra

Bidrag och fokuserade pull requests är välkomna. Läs följande innan du gör arkitekturändringar:

- [CONTRIBUTING.md](../CONTRIBUTING.md)
- [Uppförandekod](../CODE_OF_CONDUCT.md)
- [Säkerhetspolicy](../SECURITY.md)

<a id="faq"></a>
## Vanliga frågor

<details>
<summary><strong>Måste jag installera NZXT-ESC?</strong></summary>

Grundredigeraren kräver ingen separat installation. Öppna den via NZXT CAM Web Integration. Endast de valfria musiköverläggen kräver den lokala Windows-klienten NowPlaying.WebSocket.

</details>

<details>
<summary><strong>Fungerar NZXT-ESC utan NZXT CAM?</strong></summary>

Redigeraren kan öppnas i en vanlig webbläsare och använder simulerade sensorvärden för design. Liveövervakning av hårdvara och visning på Kraken-skärmen kräver NZXT CAM Web Integration.

</details>

<details>
<summary><strong>Vilka NZXT Kraken-modeller stöds?</strong></summary>

NZXT-ESC stöder LCD-utrustade **NZXT Kraken Elite, Kraken Plus, Kraken (2023) och Kraken Z-serien**-kylare som har visningsläget NZXT CAM Web Integration.

Se den fullständiga listan över [modeller som stöds för NZXT Kraken LCD](#supported-nzxt-kraken-lcd-models).

</details>

<details>
<summary><strong>Var lagras presets och lokala medier?</strong></summary>

Presets lagras i webbläsarens LocalStorage. Lokala bilder och videor lagras i IndexedDB. Exportera viktiga presets regelbundet när du byter webbläsare, Windows-installation eller dator.

</details>

<details>
<summary><strong>Kräver Now Playing Spotify?</strong></summary>

Nej. NowPlaying.WebSocket använder kompatibla Windows-mediesessioner och systemljud och kan därför fungera med webbläsare och andra kompatibla medieappar.

</details>

<details>
<summary><strong>Kan communitypresets redigeras?</strong></summary>

Ja. Presets som importeras från Explore är helt redigerbara efter att de lagts till i Library.

</details>

<details>
<summary><strong>Kan jag dela min egen layout?</strong></summary>

Ja. Använd **Dela med communityn** i editorn för att skicka in din preset för granskning. Godkända designer visas i Explore och i [Preset-galleriet](https://nzxt-esc.com/gallery/).

</details>

<details>
<summary><strong>Varifrån hämtar Väder-elementet sina data?</strong></summary>

Lägg till ett Väder-element och ange din stad en gång. NZXT-ESC visar sedan aktuellt väder och prognosen för den staden på din Kraken-skärm.

</details>

<details>
<summary><strong>Hur spelar jag spel på en NZXT Kraken LCD?</strong></summary>

Öppna NZXT-ESC via NZXT CAM Web Integration, välj **Configure** och tryck på **Spel** bredvid **Utforska**. Block Breaker visas på din Kraken-skärm och NZXT-ESC-fönstret blir handkontrollen. Spelet spelas på Kraken-skärmen och fungerar därför inte i en vanlig webbläsare.

</details>

<details>
<summary><strong>Vilka Kraken-kylare kan köra Block Breaker?</strong></summary>

Kraken-modeller med LCD där NZXT CAM låter dig ställa in Web Integration på 20 FPS eller mer, till exempel Kraken Elite, Kraken Plus och Kraken (2023). Skärmar i Kraken Z-serien når inte den bildfrekvensen.

</details>

<details>
<summary><strong>Hur fungerar Supporter Access?</strong></summary>

NZXT-ESC utvecklas och underhålls oberoende. När du har haft tillräckligt med tid för att på riktigt prova projektet kan NZXT-ESC fråga om du vill stödja dess fortsatta utveckling eller ta lite mer tid på dig att bestämma dig.

Att stödja projektet behöver inte betyda pengar. Feedback, felrapporter, idéer, att dela projektet, att hjälpa andra upptäcka det och andra meningsfulla bidrag från communityn hjälper alla NZXT-ESC att växa.

Supporter Access-koder är tillgängliga för projektets supportrar och kan även skänkas till communitymedlemmar som bidrar på ett meningsfullt sätt till NZXT-ESC.

Använd tid räknas endast medan NZXT-ESC aktivt körs på Kraken-skärmen.

</details>

<a id="license"></a>
## Licens

NZXT-ESC publiceras under licensen **Creative Commons Erkännande-IckeKommersiell 4.0 Internationell (CC BY-NC 4.0)**.

**Tillåtet:** att använda, dela och bearbeta NZXT-ESC i icke-kommersiellt syfte, med tydligt erkännande av originalprojektet och en länk till licensen.

**Kommersiell användning:** försäljning, paketering, uthyrning, integrering i en betald produkt eller annan intäktsgivande användning omfattas inte av licensen och kräver skriftligt förhandstillstånd från projektets ägare.

**Namn och logotyp:** licensen omfattar inte namnet och logotypen NZXT-ESC. Ändrade eller delade versioner får inte presenteras som det officiella projektet eller som godkända av det.

Se [LICENSE](../LICENSE) och den [fullständiga licenstexten](https://creativecommons.org/licenses/by-nc/4.0/legalcode).

## Support och gemenskap

- **Webbplats:** [nzxt-esc.com](https://nzxt-esc.com/)
- **YouTube:** [@nzxt-esc](https://youtube.com/@nzxt-esc)
- **Instagram:** [@nzxtesc](https://www.instagram.com/nzxtesc/)
- **Senaste version:** [GitHub Releases](https://github.com/mrgogo7/nzxt-esc/releases/latest)
- **Felrapporter och idéer:** [GitHub Issues](https://github.com/mrgogo7/nzxt-esc/issues)

Följ NZXT-ESC på YouTube och Instagram för showcase, nya funktioner, handledningar, community-uppsättningar och projektuppdateringar.

Om NZXT-ESC har förtjänat en plats i din setup finns det många sätt att stödja projektet: dela feedback och idéer, rapportera buggar, hjälp andra att upptäcka NZXT-ESC, bidra till communityn - eller bjud mig helt enkelt på en kopp kaffe.

Alla typer av bidrag hjälper NZXT-ESC att gå framåt, medan kaffestöd hjälper till att täcka kostnader för server, API, hosting och underhåll.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

Byggt av **Gökhan AKGÜL (mRGogo)** - drivs av kaffe och tveksamma sovscheman.
