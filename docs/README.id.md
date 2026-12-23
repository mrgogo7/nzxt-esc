# NZXT-ESC - NZXT Web Integration Terbaik

### Editor tata letak dan kustomisasi layar tingkat lanjut untuk NZXT Kraken AIO

Kustomisasi LCD NZXT Kraken Anda dengan tata letak seret dan lepas, suhu CPU/GPU dan data sistem, grafik sensor, cuaca langsung, gambar, GIF, video, jam, tanggal, hitung mundur, Now Playing, gambar sampul, dan visualisator audio melalui **NZXT CAM Web Integration**. Sekarang Anda juga bisa [main game di LCD Kraken Anda](#games).

[![Latest Release](https://img.shields.io/github/v/release/mrgogo7/nzxt-esc?style=flat-square&label=release&color=8b5cf6)](https://github.com/mrgogo7/nzxt-esc/releases/latest)
[![NZXT CAM](https://img.shields.io/badge/NZXT%20CAM-Web%20Integration-8b5cf6?style=flat-square)](https://nzxt-esc.com/)
[![Languages](https://img.shields.io/badge/languages-25-22c55e?style=flat-square)](#languages)
[![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)](#license)

[Buka di NZXT CAM](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)
· [Buka editor web](https://nzxt-esc.com/)
· [Main Game](#games)
· [Model Kraken yang didukung](#supported-nzxt-kraken-lcd-models)
· [Fitur](#features)
· [Mulai cepat](#quick-start)
· [FAQ](#faq)

  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/nzxt-esc-editor.png"
       alt="Editor tata letak LCD NZXT Kraken seret-lepas dari NZXT-ESC"
       width="70%" />

> [!NOTE]
> **NZXT-ESC adalah proyek komunitas independen.** Proyek ini tidak berafiliasi, disponsori, atau didukung oleh NZXT.

Jika NZXT-ESC meningkatkan setup Anda, Anda dapat mendukung pengembangannya:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

## Kustomisasi LCD NZXT Kraken tanpa tata letak tetap

NZXT-ESC mengubah layar NZXT Kraken menjadi kanvas bebas. Tempatkan setiap sensor, grafik, jam, cuaca, gambar, atau elemen media tepat di posisi yang Anda inginkan. Ubah ukuran, putar, urutkan, ganti nama, kunci, dan atur gaya langsung di pratinjau sambil melihat hasilnya secara langsung di NZXT CAM.

Editor utama **tidak memerlukan akun** dan **tidak memerlukan instalasi terpisah untuk pengguna akhir**. Preset dan media lokal tetap berada di penyimpanan browser. Overlay musik opsional menggunakan aplikasi pendamping Windows lokal [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket).

<a id="games"></a>

## Main game di LCD NZXT Kraken

<a href="https://nzxt-esc.com/">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Block-Breaker-v6.12.23.webp"
       alt="Block Breaker, game LCD Kraken di layar pendingin AIO bulat, dengan balok busur, laser, bom, dan kombo, dimainkan dengan NZXT-ESC"
       align="right"
       width="36%" />
</a>

Layar pendingin AIO Anda bisa lebih dari sekadar menampilkan suhu. Mainkan **Block Breaker** langsung di Kraken: game berjalan di LCD bulat, dan jendela NZXT-ESC di NZXT CAM menjadi kontroler Anda.

Game ini dibuat untuk layar bulat: tepi layar menjadi dinding, balok berbentuk busur, dan pemukul bergerak di sepanjang tepi. Tangkap power-up, rangkai kombo, tembakkan laser dan bom, lalu lihat sejauh mana Anda bertahan saat level makin sulit.

Untuk mulai, buka kartu NZXT-ESC di NZXT CAM, pilih **Configure**, lalu tekan **Game** di samping **Jelajahi**. Mainkan dengan mouse atau <kbd>A</kbd> / <kbd>D</kbd>. Game lain sedang direncanakan.

<sub>Memerlukan frame rate Web Integration minimal 20 FPS di NZXT CAM, sehingga tidak berjalan di layar Kraken seri Z (Z53, Z63, Z73).</sub>

<br clear="right" />

<a id="supported-nzxt-kraken-lcd-models"></a>

## Model LCD NZXT Kraken yang didukung

NZXT-ESC mendukung pendingin cair AIO NZXT Kraken dengan layar LCD dan NZXT CAM Web Integration, termasuk model Kraken Elite, Kraken Plus, Kraken, dan Kraken Z generasi saat ini maupun sebelumnya.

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

NZXT-ESC secara otomatis menyesuaikan tata letak dengan resolusi, ukuran, dan bentuk layar LCD Kraken yang dilaporkan melalui API NZXT CAM, sehingga tata letak kustom, overlay sensor, latar belakang animasi, grafik, dan media dapat dirender melalui NZXT CAM Web Integration.

<a id="quick-start"></a>
## Mulai cepat

### Buka langsung di NZXT CAM

[![Open NZXT-ESC in NZXT CAM](https://img.shields.io/badge/Open%20NZXT--ESC%20in-NZXT%20CAM-8b5cf6?style=for-the-badge)](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)

1. Klik **Open NZXT-ESC in NZXT CAM**.
2. Izinkan browser membuka NZXT CAM.
3. Konfirmasikan **Load Web Integration**.
4. Buka kartu Web Integration baru lalu pilih **Configure**.
5. Buat tata letak Anda; perubahan akan disinkronkan dengan layar Kraken.

<details>
<summary><strong>Pengaturan manual di dalam NZXT CAM</strong></summary>

1. Buka **NZXT CAM**.
2. Masuk ke **Lighting → Kraken → LCD Display**.
3. Pilih **Web Integration**.
4. Buka pengaturan **Custom Web Integration**.
5. Masukkan:

   ```text
   https://nzxt-esc.com/
   ```

6. Pilih **Apply**, lalu **Add as Card**.
7. Buka kartu baru lalu pilih **Configure**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/40ddafa3-77b9-4320-b50a-9df137cfd4e7"
       alt="Layar pengaturan NZXT CAM Web Integration"
       width="48%" />
  <img src="https://github.com/user-attachments/assets/445b8470-219a-45b2-b4e4-b10ba034ee99"
       alt="Menambahkan NZXT-ESC sebagai kartu NZXT CAM Web Integration"
       width="48%" />
</p>

</details>

## Lihat saat digunakan

<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo1.gif"
       alt="Preset LCD NZXT Kraken kustom yang dibuat dengan NZXT-ESC"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo2.gif"
       alt="Tata letak layar NZXT Kraken animasi di NZXT-ESC"
       width="48%" />
</p>
<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live1.gif"
       alt="Overlay sensor NZXT CAM langsung pada LCD Kraken"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live2.gif"
       alt="Layar LCD Kraken kustom dan animasi melalui NZXT CAM"
       width="48%" />
</p>

<a id="features"></a>
## Fitur

| Kemampuan | Manfaat untuk Anda |
|---|---|
| **Editor tata letak bebas** | Seret, ubah ukuran, putar, susun lapisan, kunci, ganti nama, dan tempatkan setiap elemen secara presisi. |
| **Edit cepat di pratinjau** | Klik dua kali sebuah elemen untuk mengubah tampilannya di tempat, atau gunakan bilah alat yang muncul di samping elemen yang dipilih. |
| **Data sensor NZXT CAM langsung** | Buat tampilan kustom untuk CPU, GPU, RAM, suhu cairan, daya, frekuensi, dan kecepatan kipas. |
| **Grafik sensor dengan banyak gaya** | Gabungkan grafik radial, bilah, lingkaran, segitiga, dan grafik riwayat dalam satu tata letak. |
| **Warna yang mengikuti sensor** | Teks, nilai sensor, ikon, dan grafik berubah warna saat suhu dan beban naik. |
| **Cuaca langsung** | Tampilkan kondisi terkini, suhu, dan prakiraan beberapa hari untuk kota Anda. |
| **Jam, tanggal, dan pengatur waktu** | Jam digital dan analog, format tanggal kustom, hitung mundur, dan hitung maju. |
| **Latar belakang animasi** | Gunakan warna, gradien, gambar lokal, GIF, video MP4, GIPHY, URL media langsung, YouTube, dan Pinterest. |
| **Integrasi Now Playing** | Tampilkan gambar sampul, info lagu, progres lagu, dan visual yang bereaksi terhadap suara dari klien Windows lokal. |
| **Game di LCD Kraken** | Mainkan [Block Breaker](#games) di layar bulat pendingin, dengan jendela NZXT CAM sebagai kontroler. |
| **Explore dan Library** | Jelajahi preset komunitas, sukai favorit Anda, edit setiap bagian, dan kelola koleksi Anda sendiri. |
| **Bagikan ke komunitas** | Kirim tata letak Anda untuk ditinjau dan lihat terbit di Explore dan Galeri Preset. |
| **Penyimpanan lokal sebagai prioritas** | Preset menggunakan LocalStorage; media lokal menggunakan IndexedDB dan tetap berada di perangkat Anda. |
| **Editor multibahasa** | Gunakan antarmuka dalam 25 bahasa yang didukung. |

### Elemen overlay

Menu Tambah overlay mengelompokkan elemen ke dalam empat kategori yang jelas:

| Konten | Data | Waktu | Audio |
|---|---|---|---|
| Teks | Sensor | Jam | Gambar Sampul |
| Bentuk | Cuaca | Jam Analog | Teks Sedang Diputar |
| Ikon | Grafik Radial | Tanggal | Grafik Progres |
| Stiker | Grafik Bilah | Hitung mundur | Visualisator Batang |
| Gambar & GIF | Grafik Lingkaran | Hitung maju | Visualisator Gelombang |
|  | Grafik Sensor |  | Visualisator Lingkaran |
|  | Grafik Segitiga |  |  |

- **Teks** judul, label, dan keterangan dengan Google Fonts, isian gradien, garis tepi, dan bayangan.
- **Bentuk** panel, pemisah, dan bingkai dengan isian, gradien, tepi, dan cahaya lembut.
- **Ikon** pustaka ikon besar yang bisa dicari.
- **Stiker** cari dan tempatkan stiker animasi dari GIPHY.
- **Gambar & GIF** gunakan gambar sebagai latar layar penuh atau sebagai gambar latar depan yang bisa ditempatkan bebas.
- **Sensor** nilai perangkat keras langsung apa pun, dengan kendali penuh atas satuan dan format.
- **Cuaca** suhu, kondisi, terasa seperti, tertinggi dan terendah, kelembapan, angin, peluang hujan, indeks UV, tekanan, matahari terbit dan terbenam, untuk sekarang, hari ini, besok, atau hari-hari berikutnya.
- **Grafik Radial, Bilah, Lingkaran, dan Segitiga** pengukur sensor langsung dengan banyak gaya, lengkap dengan gradien, tepi, bayangan, dan segmen yang dapat diatur.
- **Grafik Sensor** grafik riwayat sensor secara langsung.
- **Hitung mundur dan Hitung maju** sisa waktu menuju suatu tanggal (atau pengulangan berikutnya) dan waktu yang telah berlalu sejak tanggal mulai.
- **Gambar Sampul** sampul lagu yang sedang diputar dalam lima gaya, dengan efek dan cincin.
- **Grafik Progres** progres lagu yang sedang diputar dalam banyak gaya.
- **Visualisator Batang, Gelombang, dan Lingkaran** visual spektrum audio secara real-time.

Jika memungkinkan, semua elemen menggunakan alur kerja visual yang sama: pilih elemen di pratinjau atau daftar lapisan, lalu sesuaikan posisi, ukuran, rotasi, urutan, gaya, dan pengaturan khusus jenisnya. Panel Lapisan tersendiri memudahkan Anda menemukan, menampilkan, menyembunyikan, dan mengurutkan ulang semua elemen beserta latar belakang.

### Warna yang mengikuti sensor

Elemen Teks, Sensor, Ikon, dan grafik dapat mengambil warna dari nilai sensor langsung. Pilih skala siap pakai seperti Klasik, Es dan api, Putih ke merah, atau Neon, atau buat sendiri: tambahkan titik warna, seret ke posisinya, dan pilih transisi halus atau bertingkat. Dengan begitu, angka CPU bisa tetap biru es saat idle dan berubah merah saat beban tinggi, tanpa pengaturan tambahan.

### Pemantauan perangkat keras

Buat tata letak langsung menggunakan data pemantauan NZXT CAM yang tersedia, termasuk:

`suhu CPU` · `beban CPU` · `frekuensi CPU` · `daya CPU` · `kecepatan kipas CPU` · `suhu GPU` · `beban GPU` · `frekuensi GPU` · `daya GPU` · `kecepatan kipas GPU` · `penggunaan RAM` · `suhu cairan` · `daya CPU + GPU` · `nama CPU dan GPU`

Sistem dengan beberapa GPU dapat memilih GPU aktif secara otomatis atau menggunakan GPU tertentu. Editor browser juga menyediakan nilai simulasi saat API NZXT CAM tidak tersedia, sehingga tata letak tetap dapat dirancang dan dipratinjau.

### Latar belakang dan media

Gunakan warna solid atau gradien sebagai dasar, lalu tambahkan media dari:

- File PNG, JPG, GIF, WebP, atau MP4 lokal
- GIF animasi dari GIPHY
- URL gambar dan video langsung
- Video YouTube
- Tautan media Pinterest
- Desain siap pakai dari Explore

Media latar belakang dapat diposisikan, diskalakan, disesuaikan, dan digabungkan dengan tata letak overlay apa pun. File lokal disimpan di IndexedDB dan tidak diunggah oleh NZXT-ESC.

### Preset, Explore, dan Library

- Simpan dan atur hingga **20 preset kustom** di Library lokal.
- Buat setiap preset dengan hingga **40 elemen overlay**.
- Impor dan ekspor file preset yang dapat diedit untuk cadangan atau berbagi.
- Temukan tata letak komunitas di **Explore**, dengan pilihan Sedang tren dan Populer.
- Sukai desain yang Anda gemari dan buka tampilan detail sebelum menambahkannya.
- Tambahkan preset dari Explore, sesuaikan setiap bagian, dan jadikan milik Anda.
- **Bagikan ke komunitas:** kirim preset Anda untuk ditinjau dan pantau statusnya dari daftar kiriman Anda.
- Temukan desain yang bisa diunduh di [Galeri Preset NZXT Kraken LCD](https://nzxt-esc.com/gallery/).
- Pertahankan sinkronisasi pengeditan dan rendering Kraken di antara dua tampilan NZXT CAM.

### Panduan di dalam editor

Tips singkat "Cara menggunakan" dan tutorial tersedia langsung di editor, terkait dengan elemen yang Anda pilih, sehingga Anda mempelajari setiap alat sambil mendesain.

## Now Playing dan visualisator audio

Klien Windows opsional [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket) berjalan secara lokal dan mengirim data sesi media serta spektrum audio ke NZXT-ESC melalui koneksi WebSocket lokal.

Gunakan untuk menambahkan:

- **Gambar Sampul** sampul lagu saat ini dalam lima gaya, dengan efek dan cincin
- **Teks Sedang Diputar** judul, artis, atau album dengan teks bergulir untuk nama panjang
- **Grafik Progres** progres lagu yang sedang diputar dalam banyak gaya
- **Visualisator Batang, Gelombang, dan Lingkaran** visual spektrum dan bentuk gelombang real-time yang dapat disesuaikan

Integrasi ini tidak terbatas pada Spotify. Aplikasi pendamping membaca sesi media Windows yang didukung dan keluaran audio sistem dari browser, pemutar media, dan aplikasi lain.

<a id="languages"></a>
## Bahasa

Editor saat ini mendukung:

`English` · `Türkçe` · `Español` · `Deutsch` · `Português` · `Français`
· `Italiano` · `日本語` · `ไทย` · `Polski` · `Svenska` · `Nederlands`
· `한국어` · `Русский` · `हिन्दी` · `Bahasa Indonesia` · `Čeština`
· `Filipino` · `العربية` · `Bahasa Melayu` · `Ελληνικά` · `繁體中文` · `Tiếng Việt` · `Українська` · `Magyar`

**Dokumentasi terjemahan:**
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

## Privasi dan penyimpanan lokal

NZXT-ESC dirancang dengan penyimpanan lokal browser sebagai dasar:

- Konfigurasi preset disimpan di **LocalStorage**.
- Gambar dan video lokal disimpan di **IndexedDB**.
- Pembacaan sensor NZXT CAM dan preset buatan pengguna tidak dikirim ke layanan analitik.
- Aplikasi tidak sengaja mengumpulkan informasi identitas pribadi.

Situs produksi menggunakan **Google Tag Manager** dan **Google Analytics 4** untuk analitik produk anonim opsional. **CookieYes** mengelola persetujuan jika diperlukan, dan cookie Google Analytics diaktifkan sesuai pilihan persetujuan pengguna.

Situs yang telah dipublikasikan juga menggunakan **Cloudflare Web Analytics**, yang diaktifkan melalui Cloudflare Pages dan beroperasi secara independen dari Google Tag Manager. Layanan ini menyediakan analitik lalu lintas dan performa situs web yang mengutamakan privasi tanpa menggunakan cookie atau LocalStorage.

### Berkontribusi

Kontribusi dan pull request yang terfokus sangat diterima. Sebelum membuat perubahan arsitektur, baca:

- [CONTRIBUTING.md](../CONTRIBUTING.md)
- [Kode Etik](../CODE_OF_CONDUCT.md)
- [Kebijakan Keamanan](../SECURITY.md)

<a id="faq"></a>
## FAQ

<details>
<summary><strong>Apakah saya perlu menginstal NZXT-ESC?</strong></summary>

Editor utama tidak memerlukan instalasi terpisah. Buka melalui NZXT CAM Web Integration. Hanya overlay musik opsional yang memerlukan klien Windows lokal NowPlaying.WebSocket.

</details>

<details>
<summary><strong>Apakah NZXT-ESC dapat digunakan tanpa NZXT CAM?</strong></summary>

Editor dapat dibuka di browser biasa dan menggunakan nilai sensor simulasi untuk desain. Pemantauan perangkat keras langsung dan keluaran ke layar Kraken memerlukan NZXT CAM Web Integration.

</details>

<details>
<summary><strong>Model NZXT Kraken mana yang didukung?</strong></summary>

NZXT-ESC mendukung pendingin ber-LCD dari seri **NZXT Kraken Elite, Kraken Plus, Kraken (2023), dan Kraken Z** yang menyediakan mode layar NZXT CAM Web Integration.

Lihat daftar lengkap [Model LCD NZXT Kraken yang didukung](#supported-nzxt-kraken-lcd-models).

</details>

<details>
<summary><strong>Di mana preset dan media lokal disimpan?</strong></summary>

Preset disimpan di LocalStorage browser. Gambar dan video lokal disimpan di IndexedDB. Ekspor preset penting secara berkala saat berpindah browser, instalasi Windows, atau komputer.

</details>

<details>
<summary><strong>Apakah Now Playing memerlukan Spotify?</strong></summary>

Tidak. NowPlaying.WebSocket menggunakan sesi media Windows yang didukung dan audio sistem, sehingga dapat bekerja dengan browser dan aplikasi media lain yang kompatibel.

</details>

<details>
<summary><strong>Apakah preset komunitas dapat diedit?</strong></summary>

Ya. Preset yang diimpor dari Explore dapat diedit sepenuhnya setelah ditambahkan ke Library.

</details>

<details>
<summary><strong>Bisakah saya membagikan tata letak saya sendiri?</strong></summary>

Bisa. Gunakan **Bagikan ke komunitas** di editor untuk mengirim preset Anda agar ditinjau. Desain yang disetujui akan muncul di Explore dan [Galeri Preset](https://nzxt-esc.com/gallery/).

</details>

<details>
<summary><strong>Dari mana elemen Cuaca mendapatkan datanya?</strong></summary>

Tambahkan elemen Cuaca dan masukkan kota Anda sekali saja. Setelah itu NZXT-ESC menampilkan kondisi terkini dan prakiraan kota tersebut di layar Kraken Anda.

</details>

<details>
<summary><strong>Bagaimana cara main game di LCD NZXT Kraken?</strong></summary>

Buka NZXT-ESC lewat NZXT CAM Web Integration, pilih **Configure**, lalu tekan **Game** di samping **Jelajahi**. Block Breaker muncul di layar Kraken dan jendela NZXT-ESC menjadi kontroler. Game dimainkan di layar Kraken, jadi tidak berjalan di browser biasa.

</details>

<details>
<summary><strong>Pendingin Kraken mana yang bisa menjalankan Block Breaker?</strong></summary>

Model Kraken ber-LCD yang frame rate Web Integration-nya bisa diatur ke 20 FPS atau lebih di NZXT CAM, seperti Kraken Elite, Kraken Plus, dan Kraken (2023). Layar Kraken seri Z tidak bisa mencapai frame rate tersebut.

</details>

<details>
<summary><strong>Bagaimana cara kerja Supporter Access?</strong></summary>

NZXT-ESC dikembangkan dan dikelola secara independen. Setelah Anda memiliki cukup waktu untuk benar-benar mencoba proyek ini, NZXT-ESC mungkin menanyakan apakah Anda ingin mendukung pengembangannya yang berkelanjutan atau ingin sedikit waktu lagi untuk memutuskan.

Dukungan tidak harus berupa uang. Masukan, laporan bug, ide, membagikan proyek ini, membantu orang lain menemukannya, dan kontribusi komunitas lain yang berarti, semuanya membantu NZXT-ESC berkembang.

Supporter Access Code tersedia untuk pendukung proyek dan juga dapat dihadiahkan kepada anggota komunitas yang memberikan kontribusi berarti bagi NZXT-ESC.

Waktu penggunaan hanya dihitung selama NZXT-ESC aktif berjalan di layar Kraken.

</details>

<a id="license"></a>
## Lisensi

NZXT-ESC dirilis berdasarkan lisensi **Creative Commons Atribusi-NonKomersial 4.0 Internasional (CC BY-NC 4.0)**.

**Diizinkan:** menggunakan, membagikan, dan mengadaptasi NZXT-ESC untuk tujuan nonkomersial, dengan mencantumkan proyek asli secara jelas dan menyertakan tautan ke lisensi.

**Penggunaan komersial:** penjualan, bundling, penyewaan, integrasi ke produk berbayar, atau penggunaan lain yang menghasilkan uang tidak dicakup oleh lisensi dan memerlukan izin tertulis terlebih dahulu dari pemilik proyek.

**Nama dan logo:** lisensi tidak mencakup nama dan logo NZXT-ESC. Versi yang diubah atau dibagikan tidak boleh ditampilkan sebagai proyek resmi atau sebagai versi yang didukung oleh proyek.

Lihat [LICENSE](../LICENSE) dan [teks lengkap lisensi](https://creativecommons.org/licenses/by-nc/4.0/legalcode).

## Dukungan dan komunitas

- **Situs web:** [nzxt-esc.com](https://nzxt-esc.com/)
- **YouTube:** [@nzxt-esc](https://youtube.com/@nzxt-esc)
- **Instagram:** [@nzxtesc](https://www.instagram.com/nzxtesc/)
- **Rilis terbaru:** [GitHub Releases](https://github.com/mrgogo7/nzxt-esc/releases/latest)
- **Laporan bug dan ide:** [GitHub Issues](https://github.com/mrgogo7/nzxt-esc/issues)

Ikuti NZXT-ESC di YouTube dan Instagram untuk showcase, fitur baru, tutorial, setup komunitas, dan pembaruan proyek.

Jika NZXT-ESC telah menjadi bagian penting dari setup Anda, ada banyak cara untuk mendukung proyek ini: bagikan masukan dan ide, laporkan bug, bantu orang lain menemukan NZXT-ESC, berkontribusi pada komunitas - atau cukup traktir saya kopi.

Setiap bentuk kontribusi membantu NZXT-ESC terus berkembang, sementara dukungan kopi membantu menutup biaya server, API, hosting, dan pemeliharaan.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

Dibuat oleh **Gökhan AKGÜL (mRGogo)** - ditenagai kopi dan jadwal tidur yang meragukan.
