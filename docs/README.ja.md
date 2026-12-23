# NZXT-ESC - 最高のNZXT Web Integration

### NZXT Kraken AIO向け高度な画面カスタマイズ・レイアウトエディター

**NZXT CAM Web Integration** を通じて、ドラッグ＆ドロップのレイアウト、CPU/GPU温度やシステム情報、センサーグラフィック、ライブ天気、画像、GIF、動画、時計、日付、カウントダウン、Now Playing、カバーアート、オーディオビジュアライザーでNZXT Kraken LCDをカスタマイズできます。[Kraken LCDでゲームを遊ぶ](#games)こともできるようになりました。

[![Latest Release](https://img.shields.io/github/v/release/mrgogo7/nzxt-esc?style=flat-square&label=release&color=8b5cf6)](https://github.com/mrgogo7/nzxt-esc/releases/latest)
[![NZXT CAM](https://img.shields.io/badge/NZXT%20CAM-Web%20Integration-8b5cf6?style=flat-square)](https://nzxt-esc.com/)
[![Languages](https://img.shields.io/badge/languages-25-22c55e?style=flat-square)](#languages)
[![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)](#license)

[NZXT CAMで開く](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)
· [Webエディターを開く](https://nzxt-esc.com/)
· [ゲーム](#games)
· [対応Krakenモデル](#supported-nzxt-kraken-lcd-models)
· [機能](#features)
· [クイックスタート](#quick-start)
· [FAQ](#faq)

  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/nzxt-esc-editor.png"
       alt="NZXT-ESCのドラッグ＆ドロップ式NZXT Kraken LCDレイアウトエディター"
       width="70%" />

> [!NOTE]
> **NZXT-ESCは独立したコミュニティプロジェクトです。** NZXTとの提携、スポンサー関係、公式承認はありません。

NZXT-ESCがあなたの環境をより良くしたなら、継続的な開発を支援できます：

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

## 固定レイアウトに縛られないNZXT Kraken LCDカスタマイズ

NZXT-ESCは、NZXT Krakenのディスプレイを自由なキャンバスに変えます。センサー、グラフィック、時計、天気、画像、メディアの各要素を好きな位置に配置できます。プレビュー上で直接サイズ変更、回転、並べ替え、名前変更、ロック、スタイル設定を行い、結果をNZXT CAMでリアルタイムに確認できます。

コアエディターには**アカウント登録も、エンドユーザー向けの個別インストールも不要**です。プリセットとローカルメディアはブラウザー内に保存されます。音楽関連のオプションオーバーレイでは、ローカルで動作するWindows用コンパニオンアプリ[NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket)を使用します。

<a id="games"></a>

## NZXT Kraken LCDでゲームを遊ぶ

<a href="https://nzxt-esc.com/">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Block-Breaker-v6.12.23.webp"
       alt="丸いAIOクーラーの画面で動くKraken LCDゲーム Block Breaker。弧の形のブロック、レーザー、爆弾、コンボをNZXT-ESCで遊ぶ"
       align="right"
       width="36%" />
</a>

AIOクーラーの画面は、温度を表示するだけではありません。**Block Breaker** をKrakenでそのまま遊べます。ゲームは丸いLCDで動き、NZXT CAM内のNZXT-ESCウィンドウがコントローラーになります。

丸い画面のために作られています。画面の縁が壁になり、ブロックは弧の形で、パドルは縁に沿って動きます。パワーアップを取り、コンボをつなぎ、レーザーや爆弾を放ちながら、難しくなるステージでどこまで進めるか挑戦してください。

始めるには、NZXT CAMでNZXT-ESCのカードを開いて **Configure** を選び、**探索** の横にある **ゲーム** を押します。マウスまたは <kbd>A</kbd> / <kbd>D</kbd> で操作します。今後、ほかのゲームも予定しています。

<sub>NZXT CAMのWeb Integrationで20 FPS以上のフレームレートが必要なため、Kraken Zシリーズ (Z53、Z63、Z73) の画面では動作しません。</sub>

<br clear="right" />

<a id="supported-nzxt-kraken-lcd-models"></a>

## 対応NZXT Kraken LCDモデル

NZXT-ESCは、現行および旧世代のKraken Elite、Kraken Plus、Kraken、Kraken Zシリーズを含む、LCDディスプレイとNZXT CAM Web Integrationに対応したNZXT Kraken AIO水冷クーラーをサポートしています。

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

NZXT-ESCは、NZXT CAM API経由で通知されるKraken LCDの解像度、サイズ、画面形状に合わせてレイアウトを自動的に調整し、カスタムレイアウト、センサーオーバーレイ、アニメーション背景、グラフィック、メディアをNZXT CAM Web Integration経由で表示できるようにします。

<a id="quick-start"></a>
## クイックスタート

### NZXT CAMで直接開く

[![Open NZXT-ESC in NZXT CAM](https://img.shields.io/badge/Open%20NZXT--ESC%20in-NZXT%20CAM-8b5cf6?style=for-the-badge)](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)

1. **Open NZXT-ESC in NZXT CAM**をクリックします。
2. ブラウザーからNZXT CAMを開くことを許可します。
3. **Load Web Integration**を確認します。
4. 新しいWeb Integrationカードを開き、**Configure**を選択します。
5. レイアウトを作成します。変更内容はKrakenディスプレイに同期されます。

<details>
<summary><strong>NZXT CAM内で手動設定する</strong></summary>

1. **NZXT CAM**を開きます。
2. **Lighting → Kraken → LCD Display**へ移動します。
3. **Web Integration**を選択します。
4. **Custom Web Integration**の設定を開きます。
5. 次のURLを入力します：

   ```text
   https://nzxt-esc.com/
   ```

6. **Apply**を選択し、続けて**Add as Card**を選択します。
7. 新しいカードを開き、**Configure**を選択します。

<p align="center">
  <img src="https://github.com/user-attachments/assets/40ddafa3-77b9-4320-b50a-9df137cfd4e7"
       alt="NZXT CAM Web Integrationの設定画面"
       width="48%" />
  <img src="https://github.com/user-attachments/assets/445b8470-219a-45b2-b4e4-b10ba034ee99"
       alt="NZXT-ESCをNZXT CAM Web Integrationカードとして追加"
       width="48%" />
</p>

</details>

## 動作イメージ

<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo1.gif"
       alt="NZXT-ESCで作成したカスタムNZXT Kraken LCDプリセット"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo2.gif"
       alt="NZXT-ESCのアニメーション付きNZXT Krakenディスプレイレイアウト"
       width="48%" />
</p>
<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live1.gif"
       alt="Kraken LCDに表示されたNZXT CAMのリアルタイムセンサーオーバーレイ"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live2.gif"
       alt="NZXT CAM経由で動作するカスタムアニメーションKraken LCD画面"
       width="48%" />
</p>

<a id="features"></a>
## 機能

| 機能 | できること |
|---|---|
| **自由配置レイアウトエディター** | すべての要素をドラッグ、サイズ変更、回転、重ね順変更、ロック、名称変更、精密配置できます。 |
| **プレビュー上ですばやく編集** | 要素をダブルクリックしてその場で見た目を変更したり、選択中の要素の横に表示されるツールバーを使ったりできます。 |
| **NZXT CAMのリアルタイムセンサーデータ** | CPU、GPU、RAM、液温、消費電力、周波数、ファン速度のカスタム表示を作成できます。 |
| **多彩なスタイルのセンサーグラフィック** | ラジアル、バー、サークル、トライアングル、履歴グラフを1つのレイアウトで組み合わせられます。 |
| **センサーに合わせて変わる色** | 温度や負荷が上がるにつれて、テキスト、センサー値、アイコン、グラフィックの色が変わります。 |
| **ライブ天気** | お住まいの都市の現在の天気、気温、数日分の予報を表示します。 |
| **時計、日付、タイマー** | デジタル時計とアナログ時計、カスタム日付形式、カウントダウンとカウントアップ。 |
| **アニメーション背景** | 色、グラデーション、ローカル画像、GIF、MP4動画、GIPHY、メディアの直接URL、YouTube、Pinterestを使用できます。 |
| **Now Playing連携** | ローカルのWindowsクライアントから、カバーアート、曲情報、再生の進行状況、音に反応するビジュアルを表示します。 |
| **Kraken LCDでゲーム** | [Block Breaker](#games) をクーラーの丸い画面で遊べます。NZXT CAMのウィンドウがコントローラーになります。 |
| **ExploreとLibrary** | コミュニティのプリセットを閲覧し、お気に入りにいいねを付け、あらゆる部分を編集して、自分だけのコレクションを管理できます。 |
| **コミュニティと共有** | 自分のレイアウトを審査に送信すると、承認後にExploreとプリセットギャラリーで公開されます。 |
| **ローカル優先の保存** | プリセットはLocalStorage、ローカルメディアはIndexedDBを使用し、データは端末内に保持されます。 |
| **多言語エディター** | 25の対応言語でインターフェースを利用できます。 |

### オーバーレイ要素

「オーバーレイを追加」メニューでは、要素が4つのわかりやすいカテゴリに分かれています。

| コンテンツ | データ | 時刻 | オーディオ |
|---|---|---|---|
| テキスト | センサー | 時計 | カバーアート |
| シェイプ | 天気 | アナログ時計 | 再生中テキスト |
| アイコン | ラジアルグラフィック | 日付 | プログレスグラフィック |
| ステッカー | バーグラフィック | カウントダウン | ビジュアライザーバー |
| 画像とGIF | サークルグラフィック | カウントアップ | ビジュアライザーウェーブ |
|  | センサーチャート |  | ビジュアライザーサークル |
|  | トライアングルグラフィック |  |  |

- **テキスト** Google Fonts、グラデーション塗り、アウトライン、シャドウを使った見出し、ラベル、キャプション。
- **シェイプ** 塗り、グラデーション、枠線、ソフトライトを備えたパネル、区切り線、フレーム。
- **アイコン** 検索できる大規模なアイコンライブラリ。
- **ステッカー** GIPHYのアニメーションステッカーを検索して配置。
- **画像とGIF** 画像を全画面の背景として、または自由に配置できる前景画像として使用。
- **センサー** 単位と表示形式を自由に設定できる、あらゆるライブハードウェア値。
- **天気** 気温、天気、体感温度、最高・最低気温、湿度、風、降水確率、UV指数、気圧、日の出と日の入りを、現在、今日、明日、またはその先の日について表示。
- **ラジアル、バー、サークル、トライアングルグラフィック** グラデーション、枠線、シャドウ、調整可能なセグメントを備えた、多彩なスタイルのライブセンサーゲージ。
- **センサーチャート** センサーの履歴をリアルタイムで表示するグラフ。
- **カウントダウンとカウントアップ** 指定日（またはその次の繰り返し）までの残り時間と、開始日時からの経過時間。
- **カバーアート** 再生中の曲のカバーを5つのスタイルで、エフェクトとリング付きで表示。
- **プログレスグラフィック** 再生中の曲の進行状況を多彩なスタイルで表示。
- **ビジュアライザーバー、ウェーブ、サークル** リアルタイムのオーディオスペクトラム表示。

可能な限り、各要素は共通の操作フローを使用します。プレビューまたはレイヤー一覧で要素を選択し、位置、サイズ、回転、順序、スタイル、要素固有の設定を調整します。 専用のレイヤーパネルで、すべての要素と背景を簡単に見つけ、表示・非表示を切り替え、並べ替えられます。

### センサーに合わせて変わる色

テキスト、センサー、アイコン、グラフィックの各要素は、ライブのセンサー値から色を取得できます。クラシック、氷と炎、白から赤、ネオンなどの既成スケールを選ぶか、独自のスケールを作成できます。カラーストップを追加してドラッグで配置し、滑らかな変化か段階的な変化かを選びます。これで、CPUの表示はアイドル時はアイスブルー、高負荷時は赤に変わります。追加の設定は不要です。

### ハードウェアモニタリング

NZXT CAMで利用可能なモニタリングデータを使って、次のようなリアルタイムレイアウトを作成できます：

`CPU温度` · `CPU使用率` · `CPU周波数` · `CPU消費電力` · `CPUファン速度` · `GPU温度` · `GPU使用率` · `GPU周波数` · `GPU消費電力` · `GPUファン速度` · `RAM使用率` · `液温` · `CPU + GPU消費電力` · `CPUとGPUの名前`

複数GPU環境では、使用中のGPUを自動選択するか、特定のGPUを指定できます。NZXT CAM APIが利用できない場合でも、ブラウザーエディターはモック値を表示するため、レイアウトの作成とプレビューを続けられます。

### 背景とメディア

単色またはグラデーションをベースにして、次のソースからメディアを追加できます：

- ローカルのPNG、JPG、GIF、WebP、MP4ファイル
- GIPHYのアニメーションGIF
- 画像・動画の直接URL
- YouTube動画
- Pinterestのメディアリンク
- Exploreの既成デザイン

背景メディアは位置、拡大縮小、フィット方法を調整し、任意のオーバーレイレイアウトと組み合わせられます。ローカルファイルはIndexedDBに保存され、NZXT-ESCからアップロードされることはありません。

### プリセット、Explore、Library

- ローカルLibraryに最大**20個のカスタムプリセット**を保存・整理できます。
- 各プリセットには最大**40個のオーバーレイ要素**を配置できます。
- 編集可能なプリセットファイルをバックアップや共有用にインポート・エクスポートできます。
- **Explore**でコミュニティのレイアウトを探せます。トレンドや人気のピックアップもあります。
- 気に入ったデザインにいいねを付け、追加する前に詳細ビューで確認できます。
- Exploreのプリセットを追加し、あらゆる部分をカスタマイズして自分のものにできます。
- **コミュニティと共有：** 自分のプリセットを審査に送信し、送信リストで状況を確認できます。
- [NZXT Kraken LCDプリセットギャラリー](https://nzxt-esc.com/gallery/)でダウンロードできるデザインを見つけられます。
- NZXT CAMの2つのビュー間で編集内容とKrakenレンダリングを同期できます。

### エディター内ガイド

選択中の要素に合わせた短い「使い方」のヒントとチュートリアルがエディター内に用意されているので、デザインしながら各ツールを覚えられます。

## Now Playingとオーディオビジュアライザー

オプションのWindowsクライアント[NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket)はローカルで動作し、メディアセッション情報とオーディオスペクトラムデータをローカルWebSocket接続でNZXT-ESCへ送信します。

次の要素を追加できます：

- **カバーアート** 現在の曲のカバーを5つのスタイルで、エフェクトとリング付きで表示
- **再生中テキスト** 長いテキストのスクロールに対応した曲名、アーティスト、アルバム
- **プログレスグラフィック** 再生中の曲の進行状況を多彩なスタイルで表示
- **ビジュアライザーバー、ウェーブ、サークル** カスタマイズ可能なリアルタイムのスペクトラムと波形のビジュアル

Spotify専用ではありません。コンパニオンアプリは、ブラウザー、メディアプレーヤー、その他のアプリから、対応するWindowsメディアセッションとシステム音声出力を取得します。

<a id="languages"></a>
## 対応言語

現在、エディターは次の言語に対応しています：

`English` · `Türkçe` · `Español` · `Deutsch` · `Português` · `Français`
· `Italiano` · `日本語` · `ไทย` · `Polski` · `Svenska` · `Nederlands`
· `한국어` · `Русский` · `हिन्दी` · `Bahasa Indonesia` · `Čeština`
· `Filipino` · `العربية` · `Bahasa Melayu` · `Ελληνικά` · `繁體中文` · `Tiếng Việt` · `Українська` · `Magyar`

**翻訳済みドキュメント：**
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

## プライバシーとローカル保存

NZXT-ESCはブラウザーのローカル保存を中心に設計されています：

- プリセット設定は**LocalStorage**に保存されます。
- ローカル画像と動画は**IndexedDB**に保存されます。
- NZXT CAMのセンサー値やユーザー作成プリセットは分析サービスへ送信されません。
- アプリは個人を特定できる情報を意図的に収集しません。

本番サイトでは、匿名の製品分析に**Google Tag Manager**と**Google Analytics 4**を使用します。必要な地域では**CookieYes**が同意を管理し、任意の分析Cookieはユーザーの選択に応じて有効化されます。

公開サイトでは、Cloudflare Pagesを通じて有効化され、Google Tag Managerとは独立して動作する**Cloudflare Web Analytics**も使用しています。これは、CookieやLocalStorageを使用せずに、プライバシーを重視したウェブサイトのトラフィックとパフォーマンス分析を提供します。

### コントリビューション

コントリビューションや目的を絞ったPull Requestを歓迎します。アーキテクチャを変更する前に、次の文書をお読みください：

- [CONTRIBUTING.md](../CONTRIBUTING.md)
- [行動規範](../CODE_OF_CONDUCT.md)
- [セキュリティポリシー](../SECURITY.md)

<a id="faq"></a>
## よくある質問

<details>
<summary><strong>NZXT-ESCをインストールする必要がありますか？</strong></summary>

コアエディターに個別インストールは不要です。NZXT CAM Web Integrationから開いてください。ローカルのNowPlaying.WebSocket Windowsクライアントが必要なのは、オプションの音楽オーバーレイのみです。

</details>

<details>
<summary><strong>NZXT CAMなしでもNZXT-ESCは動作しますか？</strong></summary>

エディターは通常のブラウザーで開くことができ、デザイン用にモックセンサー値を使用します。リアルタイムのハードウェア監視とKrakenディスプレイへの出力にはNZXT CAM Web Integrationが必要です。

</details>

<details>
<summary><strong>どのNZXT Krakenモデルに対応していますか？</strong></summary>

NZXT-ESCは、NZXT CAM Web Integration表示モードに対応する**Kraken Elite、Kraken Plus、Kraken (2023)、Kraken Zシリーズ**のLCD搭載クーラーに対応しています。

対応モデルの一覧は[対応NZXT Kraken LCDモデル](#supported-nzxt-kraken-lcd-models)をご覧ください。

</details>

<details>
<summary><strong>プリセットとローカルメディアはどこに保存されますか？</strong></summary>

プリセットはブラウザーのLocalStorageに、ローカル画像と動画はIndexedDBに保存されます。ブラウザー、Windows環境、PCを変更する場合は、重要なプリセットを定期的にエクスポートしてください。

</details>

<details>
<summary><strong>Now PlayingにはSpotifyが必要ですか？</strong></summary>

いいえ。NowPlaying.WebSocketは対応するWindowsメディアセッションとシステム音声を利用するため、ブラウザーや他の対応メディアアプリでも動作します。

</details>

<details>
<summary><strong>コミュニティプリセットは編集できますか？</strong></summary>

はい。Exploreからインポートしたプリセットは、Libraryへ追加した後にすべて編集できます。

</details>

<details>
<summary><strong>自分のレイアウトを共有できますか？</strong></summary>

はい。エディターの**コミュニティと共有**からプリセットを審査に送信できます。承認されたデザインはExploreと[プリセットギャラリー](https://nzxt-esc.com/gallery/)に掲載されます。

</details>

<details>
<summary><strong>天気要素のデータはどこから取得されますか？</strong></summary>

天気要素を追加し、都市を一度入力するだけです。以降、NZXT-ESCがその都市の現在の天気と予報をKrakenのディスプレイに表示します。

</details>

<details>
<summary><strong>NZXT Kraken LCDでゲームを遊ぶには？</strong></summary>

NZXT CAM Web IntegrationでNZXT-ESCを開き、**Configure** を選んで、**探索** の横にある **ゲーム** を押します。Block BreakerがKrakenの画面に表示され、NZXT-ESCのウィンドウがコントローラーになります。ゲームはKrakenの画面で遊ぶため、通常のブラウザでは動きません。

</details>

<details>
<summary><strong>Block Breakerが動くKrakenクーラーは？</strong></summary>

NZXT CAMでWeb Integrationのフレームレートを20 FPS以上に設定できるLCD搭載のKrakenです。たとえばKraken Elite、Kraken Plus、Kraken (2023) です。Kraken Zシリーズの画面はこのフレームレートに届きません。

</details>

<details>
<summary><strong>サポーターアクセスはどのように機能しますか？</strong></summary>

NZXT-ESCは個人により独立して開発・維持されています。プロジェクトを十分に体験できるだけの時間が経つと、NZXT-ESCは継続的な開発を応援したいか、それとももう少し判断の時間が欲しいかを尋ねることがあります。

支援は必ずしもお金である必要はありません。フィードバック、不具合報告、アイデア、プロジェクトの共有、他の人が見つける手助け、その他コミュニティによる意義ある貢献はすべて、NZXT-ESCの成長につながります。

サポーターアクセスコードはプロジェクトの支援者に提供されるほか、NZXT-ESCに意義ある貢献をしたコミュニティメンバーに贈られることもあります。

利用時間は、NZXT-ESCがKrakenディスプレイ上で実際に動作している間のみカウントされます。

</details>

<a id="license"></a>
## ライセンス

NZXT-ESCは**クリエイティブ・コモンズ 表示-非営利 4.0 国際 (CC BY-NC 4.0)**ライセンスの下で公開されています。

**許可される利用:** 元のプロジェクトを明確にクレジットし、ライセンスへのリンクを示すことを条件に、非営利目的でNZXT-ESCを利用、共有、改変できます。

**商用利用:** 販売、バンドル、貸与、有料製品への組み込み、その他の収益化を伴う利用はライセンスの対象外であり、プロジェクト所有者による事前の書面による許可が必要です。

**名称とロゴ:** ライセンスはNZXT-ESCの名称とロゴには適用されません。改変版や共有版を、公式プロジェクトまたはプロジェクトが承認したものとして提示することはできません。

[LICENSE](../LICENSE)と[ライセンスの全文](https://creativecommons.org/licenses/by-nc/4.0/legalcode)をご覧ください。

## サポートとコミュニティ

- **Webサイト:** [nzxt-esc.com](https://nzxt-esc.com/)
- **YouTube:** [@nzxt-esc](https://youtube.com/@nzxt-esc)
- **Instagram:** [@nzxtesc](https://www.instagram.com/nzxtesc/)
- **最新リリース:** [GitHub Releases](https://github.com/mrgogo7/nzxt-esc/releases/latest)
- **不具合報告・アイデア:** [GitHub Issues](https://github.com/mrgogo7/nzxt-esc/issues)

作品紹介、新機能、チュートリアル、コミュニティの実例、プロジェクトの最新情報については、YouTubeとInstagramでNZXT-ESCをフォローしてください。

NZXT-ESCがあなたの環境に欠かせない存在になったなら、プロジェクトを支援する方法はたくさんあります。フィードバックやアイデアを共有する、不具合を報告する、NZXT-ESCを見つける手助けをする、コミュニティに貢献する、あるいは単純にコーヒーをおごる、といった形です。

どんな形の貢献もNZXT-ESCの前進を後押しし、コーヒーによる支援はサーバー、API、ホスティング、保守にかかる費用を賄う助けになります。

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

**Gökhan AKGÜL (mRGogo)**が開発 - コーヒーと疑わしい睡眠スケジュールで稼働中。
