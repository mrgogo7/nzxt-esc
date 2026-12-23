# NZXT-ESC - La migliore NZXT Web Integration

### Editor avanzato di layout e personalizzazione dello schermo per NZXT Kraken AIO

Personalizza il display LCD del tuo NZXT Kraken con layout drag-and-drop, temperature di CPU/GPU e dati di sistema, grafiche dei sensori, meteo in tempo reale, immagini, GIF, video, orologi, date, conti alla rovescia, Now Playing, copertine e visualizzatori audio tramite **NZXT CAM Web Integration**. Ora puoi anche [giocare sul display LCD del tuo Kraken](#games).

[![Latest Release](https://img.shields.io/github/v/release/mrgogo7/nzxt-esc?style=flat-square&label=release&color=8b5cf6)](https://github.com/mrgogo7/nzxt-esc/releases/latest)
[![NZXT CAM](https://img.shields.io/badge/NZXT%20CAM-Web%20Integration-8b5cf6?style=flat-square)](https://nzxt-esc.com/)
[![Languages](https://img.shields.io/badge/languages-25-22c55e?style=flat-square)](#languages)
[![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)](#license)

[Apri in NZXT CAM](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)
· [Apri l’editor web](https://nzxt-esc.com/)
· [Giochi](#games)
· [Modelli Kraken supportati](#supported-nzxt-kraken-lcd-models)
· [Funzionalità](#features)
· [Avvio rapido](#quick-start)
· [FAQ](#faq)

  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/nzxt-esc-editor.png"
       alt="Editor drag-and-drop di layout LCD NZXT Kraken di NZXT-ESC"
       width="70%" />

> [!NOTE]
> **NZXT-ESC è un progetto indipendente della community.** Non è affiliato, sponsorizzato o approvato da NZXT.

Se NZXT-ESC ha migliorato la tua configurazione, puoi sostenere lo sviluppo continuo:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

## Personalizzazione del display LCD NZXT Kraken senza layout fissi

NZXT-ESC trasforma il display del NZXT Kraken in una tela libera. Posiziona ogni sensore, grafico, orologio, elemento meteo, immagine o contenuto multimediale esattamente dove vuoi. Ridimensiona, ruota, riordina, rinomina, blocca e personalizza lo stile direttamente sull’anteprima mentre vedi il risultato in tempo reale in NZXT CAM.

L’editor principale **non richiede un account** né **un’installazione separata per l’utente finale**. Preset e contenuti multimediali locali rimangono nello spazio di archiviazione del browser. Gli overlay musicali opzionali utilizzano l’applicazione Windows locale [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket).

<a id="games"></a>

## Gioca sul display LCD di NZXT Kraken

<a href="https://nzxt-esc.com/">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Block-Breaker-v6.12.23.webp"
       alt="Block Breaker, gioco per display LCD Kraken su un dissipatore AIO rotondo, con blocchi ad arco, laser, bombe e combo, giocato con NZXT-ESC"
       align="right"
       width="36%" />
</a>

Il display del tuo dissipatore a liquido AIO può fare di più che mostrare le temperature. Gioca a **Block Breaker** direttamente sul tuo Kraken: il gioco gira sull’LCD rotondo e la finestra di NZXT-ESC in NZXT CAM diventa il tuo controller.

È fatto per lo schermo rotondo: il bordo del display è il muro, i blocchi sono archi e la racchetta si muove lungo il bordo. Raccogli i potenziamenti, concatena combo, spara laser e bombe e scopri fin dove arrivi mentre i livelli si fanno più difficili.

Per iniziare, apri la tua scheda NZXT-ESC in NZXT CAM, seleziona **Configure** e premi **Gioco** accanto a **Esplora**. Gioca con il mouse o con <kbd>A</kbd> / <kbd>D</kbd>. Sono in programma altri giochi.

<sub>Richiede un frame rate Web Integration di almeno 20 FPS in NZXT CAM, quindi non funziona sui display della serie Kraken Z (Z53, Z63, Z73).</sub>

<br clear="right" />

<a id="supported-nzxt-kraken-lcd-models"></a>

## Modelli NZXT Kraken LCD supportati

NZXT-ESC supporta i raffreddatori a liquido AIO NZXT Kraken dotati di display LCD e NZXT CAM Web Integration, inclusi i modelli attuali e delle generazioni precedenti delle serie Kraken Elite, Kraken Plus, Kraken e Kraken Z.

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

NZXT-ESC adatta automaticamente il layout alla risoluzione, alle dimensioni e alla forma del display Kraken LCD segnalate tramite l’API NZXT CAM, consentendo di renderizzare layout personalizzati, overlay dei sensori, sfondi animati, grafica e contenuti multimediali tramite NZXT CAM Web Integration.

<a id="quick-start"></a>
## Avvio rapido

### Apri direttamente in NZXT CAM

[![Open NZXT-ESC in NZXT CAM](https://img.shields.io/badge/Open%20NZXT--ESC%20in-NZXT%20CAM-8b5cf6?style=for-the-badge)](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)

1. Fai clic su **Open NZXT-ESC in NZXT CAM**.
2. Consenti al browser di aprire NZXT CAM.
3. Conferma **Load Web Integration**.
4. Apri la nuova scheda Web Integration e seleziona **Configure**.
5. Crea il tuo layout; le modifiche vengono sincronizzate con il display Kraken.

<details>
<summary><strong>Configurazione manuale in NZXT CAM</strong></summary>

1. Apri **NZXT CAM**.
2. Vai a **Lighting → Kraken → LCD Display**.
3. Seleziona **Web Integration**.
4. Apri le impostazioni di **Custom Web Integration**.
5. Inserisci:

   ```text
   https://nzxt-esc.com/
   ```

6. Seleziona **Apply**, quindi **Add as Card**.
7. Apri la nuova scheda e seleziona **Configure**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/40ddafa3-77b9-4320-b50a-9df137cfd4e7"
       alt="Schermata di configurazione NZXT CAM Web Integration"
       width="48%" />
  <img src="https://github.com/user-attachments/assets/445b8470-219a-45b2-b4e4-b10ba034ee99"
       alt="Aggiungere NZXT-ESC come scheda NZXT CAM Web Integration"
       width="48%" />
</p>

</details>

## Guardalo in azione

<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo1.gif"
       alt="Preset LCD NZXT Kraken personalizzato creato con NZXT-ESC"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo2.gif"
       alt="Layout animato del display NZXT Kraken in NZXT-ESC"
       width="48%" />
</p>
<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live1.gif"
       alt="Overlay dei sensori NZXT CAM in tempo reale su un LCD Kraken"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live2.gif"
       alt="Schermata LCD Kraken animata e personalizzata tramite NZXT CAM"
       width="48%" />
</p>

<a id="features"></a>
## Funzionalità

| Funzione | Cosa ti offre |
|---|---|
| **Editor di layout a forma libera** | Trascina, ridimensiona, ruota, sovrapponi, blocca, rinomina e posiziona con precisione ogni elemento. |
| **Modifica rapida sull’anteprima** | Fai doppio clic su un elemento per cambiarne l’aspetto sul posto, oppure usa la barra degli strumenti che compare accanto all’elemento selezionato. |
| **Dati dei sensori NZXT CAM in tempo reale** | Crea schermate personalizzate per CPU, GPU, RAM, temperatura del liquido, potenza, frequenza e velocità delle ventole. |
| **Grafiche dei sensori in tanti stili** | Combina grafici radiali, a barra, circolari, triangolari e di cronologia in un unico layout. |
| **Colori che seguono i sensori** | Testi, valori, icone e grafici cambiano colore quando temperatura e carico salgono. |
| **Meteo in tempo reale** | Mostra condizioni attuali, temperatura e previsioni di più giorni per la tua città. |
| **Orologi, date e timer** | Orologi digitali e analogici, formati data personalizzati, conti alla rovescia e conteggi progressivi. |
| **Sfondi animati** | Usa colori, sfumature, immagini locali, GIF, video MP4, GIPHY, URL multimediali diretti, YouTube e Pinterest. |
| **Integrazione Now Playing** | Mostra copertina, informazioni e avanzamento del brano e visual reattivi al suono da un client Windows locale. |
| **Giochi sul display Kraken** | Gioca a [Block Breaker](#games) sul display rotondo del dissipatore, con la finestra di NZXT CAM come controller. |
| **Explore e Library** | Sfoglia i preset della community, metti mi piace ai preferiti, modifica ogni parte e gestisci la tua collezione. |
| **Condividi con la community** | Invia il tuo layout in revisione e vedilo pubblicato in Explore e nella Galleria dei preset. |
| **Archiviazione locale come priorità** | I preset usano LocalStorage; i contenuti locali usano IndexedDB e restano sul dispositivo. |
| **Editor multilingue** | Usa l’interfaccia in 25 lingue supportate. |

### Elementi overlay

Il menu Aggiungi overlay raggruppa gli elementi in quattro categorie chiare:

| Contenuto | Dati | Ora | Audio |
|---|---|---|---|
| Testo | Sensore | Orologio | Immagine di copertina |
| Forma | Meteo | Orologio analogico | Testo in riproduzione |
| Icona | Grafico Radiale | Data | Grafico di avanzamento |
| Sticker | Grafico a barra | Conto alla rovescia | Visualizzatore a Barre |
| Immagini e GIF | Grafico circolare | Conteggio progressivo | Visualizzatore a Onda |
|  | Grafico sensore |  | Visualizzatore Circolare |
|  | Grafico triangolare |  |  |

- **Testo** titoli, etichette e didascalie con Google Fonts, riempimenti sfumati, contorni e ombre.
- **Forma** pannelli, divisori e cornici con riempimento, sfumatura, bordo e luce morbida.
- **Icona** un’ampia libreria di icone con ricerca.
- **Sticker** cerca e posiziona sticker animati da GIPHY.
- **Immagini e GIF** usa un’immagine come sfondo a schermo intero o come immagine libera in primo piano.
- **Sensore** qualsiasi valore hardware in tempo reale, con pieno controllo su unità e formato.
- **Meteo** temperatura, condizioni, temperatura percepita, massima e minima, umidità, vento, probabilità di pioggia, indice UV, pressione, alba e tramonto, per adesso, oggi, domani o i prossimi giorni.
- **Grafico Radiale, a barra, circolare e triangolare** indicatori dei sensori in tempo reale in tanti stili, con sfumature, bordi, ombre e segmenti regolabili.
- **Grafico sensore** un grafico in tempo reale della cronologia di un sensore.
- **Conto alla rovescia e Conteggio progressivo** il tempo che manca a una data (o alla sua prossima ripetizione) e il tempo trascorso da una data di inizio.
- **Immagine di copertina** la copertina del brano in riproduzione in cinque stili, con effetti e anello.
- **Grafico di avanzamento** l’avanzamento del brano in riproduzione in tanti stili.
- **Visualizzatore a Barre, a Onda e Circolare** visual dello spettro audio in tempo reale.

Quando possibile, tutti gli elementi seguono lo stesso flusso visivo: seleziona l’elemento nell’anteprima o nell’elenco dei livelli, quindi regola posizione, dimensione, rotazione, ordine, stile e impostazioni specifiche. Un pannello Livelli dedicato rende facile trovare, mostrare, nascondere e riordinare tutti gli elementi e lo sfondo.

### Colori che seguono i sensori

Gli elementi Testo, Sensore, Icona e i grafici possono prendere il colore da un valore del sensore in tempo reale. Scegli una scala pronta come Classico, Ghiaccio e fuoco, Dal bianco al rosso o Neon, oppure creane una tua: aggiungi punti colore, trascinali dove servono e scegli transizioni morbide o a gradini. Così una lettura della CPU può restare blu ghiaccio a riposo e diventare rossa sotto carico, senza nessuna configurazione aggiuntiva.

### Monitoraggio hardware

Crea layout in tempo reale usando i dati di monitoraggio disponibili in NZXT CAM, tra cui:

`temperatura CPU` · `carico CPU` · `frequenza CPU` · `potenza CPU` · `velocità ventola CPU` · `temperatura GPU` · `carico GPU` · `frequenza GPU` · `potenza GPU` · `velocità ventola GPU` · `utilizzo RAM` · `temperatura liquido` · `potenza CPU + GPU` · `nomi di CPU e GPU`

I sistemi con più GPU possono selezionare automaticamente la GPU attiva o usare una GPU specifica. L’editor nel browser fornisce anche valori simulati quando l’API NZXT CAM non è disponibile, così i layout possono comunque essere progettati e visualizzati in anteprima.

### Sfondi e contenuti multimediali

Usa un colore pieno o un gradiente come base, quindi aggiungi contenuti da:

- File locali PNG, JPG, GIF, WebP o MP4
- GIF animate da GIPHY
- URL diretti di immagini e video
- Video YouTube
- Collegamenti multimediali Pinterest
- Design pronti da Explore

I contenuti di sfondo possono essere posizionati, ridimensionati, adattati e combinati con qualsiasi layout overlay. I file locali sono salvati in IndexedDB e non vengono caricati da NZXT-ESC.

### Preset, Explore e Library

- Salva e organizza fino a **20 preset personalizzati** nella Library locale.
- Crea ogni preset con un massimo di **40 elementi overlay**.
- Importa ed esporta file preset modificabili per backup o condivisione.
- Scopri i layout della community in **Explore**, con le selezioni Di tendenza e Popolare.
- Metti mi piace ai design che ami e aprili nella vista dettagliata prima di aggiungerli.
- Aggiungi un preset da Explore, personalizza ogni parte e rendilo tuo.
- **Condividi con la community:** invia il tuo preset in revisione e segui lo stato dalla lista dei tuoi invii.
- Scopri design scaricabili nella [Galleria dei preset per NZXT Kraken LCD](https://nzxt-esc.com/gallery/).
- Mantieni sincronizzati modifica e rendering Kraken tra le due viste di NZXT CAM.

### Guida integrata

Brevi suggerimenti "Come si usa" e tutorial sono integrati nell’editor e legati all’elemento selezionato, così impari ogni strumento mentre crei.

## Now Playing e visualizzatore audio

Il client Windows opzionale [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket) viene eseguito localmente e invia a NZXT-ESC i dati della sessione multimediale e dello spettro audio tramite una connessione WebSocket locale.

Usalo per aggiungere:

- **Immagine di copertina** la copertina del brano attuale in cinque stili, con effetti e anello
- **Testo in riproduzione** titolo, artista o album con scorrimento per i testi lunghi
- **Grafico di avanzamento** l’avanzamento del brano in riproduzione in tanti stili
- **Visualizzatore a Barre, a Onda e Circolare** visual di spettro e forma d’onda in tempo reale personalizzabili

Non è limitato a Spotify. L’app complementare legge le sessioni multimediali Windows supportate e l’uscita audio di sistema da browser, lettori multimediali e altre applicazioni.

<a id="languages"></a>
## Lingue

Attualmente l’editor supporta:

`English` · `Türkçe` · `Español` · `Deutsch` · `Português` · `Français`
· `Italiano` · `日本語` · `ไทย` · `Polski` · `Svenska` · `Nederlands`
· `한국어` · `Русский` · `हिन्दी` · `Bahasa Indonesia` · `Čeština`
· `Filipino` · `العربية` · `Bahasa Melayu` · `Ελληνικά` · `繁體中文` · `Tiếng Việt` · `Українська` · `Magyar`

**Documentazione tradotta:**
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

## Privacy e archiviazione locale

NZXT-ESC è progettato attorno all’archiviazione locale del browser:

- La configurazione dei preset è salvata in **LocalStorage**.
- Immagini e video locali sono salvati in **IndexedDB**.
- Le letture dei sensori NZXT CAM e i preset creati dagli utenti non vengono inviati ai servizi di analisi.
- L’app non raccoglie intenzionalmente informazioni personali identificabili.

Il sito di produzione utilizza **Google Tag Manager** e **Google Analytics 4** per analisi anonime e facoltative del prodotto. **CookieYes** gestisce il consenso dove richiesto, e i cookie di Google Analytics vengono attivati in base alle scelte di consenso dell’utente.

Il sito pubblicato utilizza anche **Cloudflare Web Analytics**, abilitato tramite Cloudflare Pages e operante in modo indipendente da Google Tag Manager. Fornisce analisi del traffico e delle prestazioni del sito orientate alla privacy, senza usare cookie o LocalStorage.

### Contribuire

Contributi e pull request mirate sono benvenuti. Prima di apportare modifiche architetturali, leggi:

- [CONTRIBUTING.md](../CONTRIBUTING.md)
- [Codice di condotta](../CODE_OF_CONDUCT.md)
- [Politica di sicurezza](../SECURITY.md)

<a id="faq"></a>
## FAQ

<details>
<summary><strong>Devo installare NZXT-ESC?</strong></summary>

L’editor principale non richiede un’installazione separata. Aprilo tramite NZXT CAM Web Integration. Solo gli overlay musicali opzionali richiedono il client Windows locale NowPlaying.WebSocket.

</details>

<details>
<summary><strong>NZXT-ESC funziona senza NZXT CAM?</strong></summary>

L’editor può essere aperto in un normale browser e usa valori simulati dei sensori per la progettazione. Il monitoraggio hardware in tempo reale e l’output sul display Kraken richiedono NZXT CAM Web Integration.

</details>

<details>
<summary><strong>Quali modelli NZXT Kraken sono supportati?</strong></summary>

NZXT-ESC supporta i raffreddatori con display LCD delle serie **NZXT Kraken Elite, Kraken Plus, Kraken (2023) e Kraken Z** che offrono la modalità display NZXT CAM Web Integration.

Consulta l’elenco completo dei [Modelli NZXT Kraken LCD supportati](#supported-nzxt-kraken-lcd-models).

</details>

<details>
<summary><strong>Dove vengono salvati preset e contenuti locali?</strong></summary>

I preset sono salvati nel LocalStorage del browser. Immagini e video locali sono salvati in IndexedDB. Esporta regolarmente i preset importanti quando cambi browser, installazione Windows o computer.

</details>

<details>
<summary><strong>Now Playing richiede Spotify?</strong></summary>

No. NowPlaying.WebSocket usa le sessioni multimediali Windows supportate e l’audio di sistema, quindi può funzionare con browser e altre applicazioni multimediali compatibili.

</details>

<details>
<summary><strong>I preset della community possono essere modificati?</strong></summary>

Sì. I preset importati da Explore sono completamente modificabili dopo essere stati aggiunti alla Library.

</details>

<details>
<summary><strong>Posso condividere il mio layout?</strong></summary>

Sì. Usa **Condividi con la community** nell’editor per inviare il tuo preset in revisione. I design approvati compaiono in Explore e nella [Galleria dei preset](https://nzxt-esc.com/gallery/).

</details>

<details>
<summary><strong>Da dove prende i dati l’elemento Meteo?</strong></summary>

Aggiungi un elemento Meteo e inserisci la tua città una sola volta. NZXT-ESC mostrerà le condizioni attuali e le previsioni di quella città sul display del tuo Kraken.

</details>

<details>
<summary><strong>Come si gioca sul display LCD di un NZXT Kraken?</strong></summary>

Apri NZXT-ESC tramite NZXT CAM Web Integration, seleziona **Configure** e premi **Gioco** accanto a **Esplora**. Block Breaker compare sul display del tuo Kraken e la finestra di NZXT-ESC diventa il controller. Si gioca sul display del Kraken, quindi in un normale browser non funziona.

</details>

<details>
<summary><strong>Su quali dissipatori Kraken funziona Block Breaker?</strong></summary>

Sui modelli Kraken con LCD per cui NZXT CAM permette di impostare la Web Integration a 20 FPS o più, come Kraken Elite, Kraken Plus e Kraken (2023). I display della serie Kraken Z non raggiungono quel frame rate.

</details>

<details>
<summary><strong>Come funziona l’accesso Supporter?</strong></summary>

NZXT-ESC è sviluppato e mantenuto in modo indipendente. Dopo aver avuto abbastanza tempo per provare davvero il progetto, NZXT-ESC potrebbe chiederti se desideri sostenere il suo sviluppo continuo oppure prenderti ancora un po’ di tempo per decidere.

Sostenere il progetto non significa necessariamente dare denaro. Feedback, segnalazioni di bug, idee, condividere il progetto, aiutare altri a scoprirlo e altri contributi significativi della community aiutano tutti NZXT-ESC a crescere.

I Codici di Accesso Supporter sono disponibili per chi sostiene il progetto e possono anche essere regalati ai membri della community che contribuiscono in modo significativo a NZXT-ESC.

Il tempo di utilizzo viene conteggiato solo mentre NZXT-ESC è in esecuzione attiva sul display Kraken.

</details>

<a id="license"></a>
## Licenza

NZXT-ESC è distribuito con la licenza **Creative Commons Attribuzione-Non commerciale 4.0 Internazionale (CC BY-NC 4.0)**.

**Consentito:** usare, condividere e adattare NZXT-ESC per scopi non commerciali, citando chiaramente il progetto originale e includendo un link alla licenza.

**Uso commerciale:** vendita, distribuzione in bundle, noleggio, integrazione in un prodotto a pagamento o qualsiasi altro uso a scopo di lucro non è coperto dalla licenza e richiede l’autorizzazione scritta preventiva del proprietario del progetto.

**Nome e logo:** la licenza non copre il nome e il logo di NZXT-ESC. Le versioni modificate o condivise non possono essere presentate come il progetto ufficiale né come approvate da esso.

Consulta [LICENSE](../LICENSE) e il [testo completo della licenza](https://creativecommons.org/licenses/by-nc/4.0/legalcode).

## Supporto e community

- **Sito web:** [nzxt-esc.com](https://nzxt-esc.com/)
- **YouTube:** [@nzxt-esc](https://youtube.com/@nzxt-esc)
- **Instagram:** [@nzxtesc](https://www.instagram.com/nzxtesc/)
- **Ultima versione:** [GitHub Releases](https://github.com/mrgogo7/nzxt-esc/releases/latest)
- **Segnalazioni e idee:** [GitHub Issues](https://github.com/mrgogo7/nzxt-esc/issues)

Segui NZXT-ESC su YouTube e Instagram per showcase, nuove funzionalità, tutorial, configurazioni della community e aggiornamenti del progetto.

Se NZXT-ESC si è guadagnato un posto nella tua configurazione, ci sono molti modi per sostenere il progetto: condividi feedback e idee, segnala bug, aiuta altri a scoprire NZXT-ESC, contribuisci alla community - oppure offrimi semplicemente un caffè.

Ogni tipo di contributo aiuta NZXT-ESC ad andare avanti, mentre il supporto in caffè aiuta a coprire i costi di server, API, hosting e manutenzione.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

Creato da **Gökhan AKGÜL (mRGogo)** - alimentato da caffè e discutibili orari di sonno.
