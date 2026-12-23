# NZXT-ESC - La mejor NZXT Web Integration

### Editor avanzado de diseños y personalización de pantalla para NZXT Kraken AIO

Personaliza la pantalla LCD de tu NZXT Kraken con diseños de arrastrar y soltar, temperaturas de CPU/GPU y datos del sistema, gráficos de sensores, clima en vivo, imágenes, GIF, vídeos, relojes, fechas, cuentas atrás, Now Playing, portadas y visualizadores de audio a través de **NZXT CAM Web Integration**. Ahora también puedes [jugar en la pantalla LCD de tu Kraken](#games).

[![Latest Release](https://img.shields.io/github/v/release/mrgogo7/nzxt-esc?style=flat-square&label=release&color=8b5cf6)](https://github.com/mrgogo7/nzxt-esc/releases/latest)
[![NZXT CAM](https://img.shields.io/badge/NZXT%20CAM-Web%20Integration-8b5cf6?style=flat-square)](https://nzxt-esc.com/)
[![Languages](https://img.shields.io/badge/languages-25-22c55e?style=flat-square)](#languages)
[![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)](#license)

[Abrir en NZXT CAM](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)
· [Abrir vista previa en vivo](https://nzxt-esc.com/)
· [Juegos](#games)
· [Modelos Kraken compatibles](#supported-nzxt-kraken-lcd-models)
· [Funciones](#features)
· [Inicio rápido](#quick-start)
· [Preguntas frecuentes](#faq)

  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/nzxt-esc-editor.png"
       alt="Editor de diseños LCD NZXT Kraken con arrastrar y soltar de NZXT-ESC"
       width="70%" />

> [!NOTE]
> **NZXT-ESC es un proyecto comunitario independiente.** No está afiliado, patrocinado ni respaldado por NZXT.

Si NZXT-ESC mejoró tu configuración, puedes apoyar su desarrollo continuo:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

## Personalización del LCD de NZXT Kraken sin diseños fijos

NZXT-ESC convierte la pantalla del NZXT Kraken en un lienzo libre. Coloca cada sensor, gráfico, reloj, clima, imagen o elemento multimedia exactamente donde quieras. Cambia el tamaño, gira, reordena, renombra, bloquea y aplica estilos directamente sobre la vista previa mientras ves el resultado en vivo en NZXT CAM.

El editor principal **no requiere una cuenta** ni **una instalación independiente para el usuario final**. Los presets y los archivos multimedia locales permanecen en el almacenamiento del navegador. Las capas de música opcionales utilizan la aplicación complementaria local para Windows [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket).

<a id="games"></a>

## Juega en la pantalla LCD de NZXT Kraken

<a href="https://nzxt-esc.com/">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Block-Breaker-v6.12.23.webp"
       alt="Block Breaker, juego para la pantalla LCD de Kraken en un refrigerador AIO redondo, con bloques en arco, láseres, bombas y combos, jugado con NZXT-ESC"
       align="right"
       width="36%" />
</a>

La pantalla de tu refrigeración líquida AIO puede hacer más que mostrar temperaturas. Juega a **Block Breaker** directamente en tu Kraken: el juego se ejecuta en la pantalla LCD redonda y la ventana de NZXT-ESC en NZXT CAM se convierte en tu mando.

Está hecho para la pantalla redonda: el borde de la pantalla es la pared, los bloques son arcos y la pala se mueve por el borde. Atrapa potenciadores, encadena combos, dispara láseres y bombas y comprueba hasta dónde llegas a medida que los niveles se complican.

Para empezar, abre tu tarjeta de NZXT-ESC en NZXT CAM, selecciona **Configure** y pulsa **Juego** junto a **Explorar**. Juega con el ratón o con <kbd>A</kbd> / <kbd>D</kbd>. Hay más juegos previstos.

<sub>Necesita una frecuencia de Web Integration de al menos 20 FPS en NZXT CAM, por lo que no funciona en las pantallas de la serie Kraken Z (Z53, Z63, Z73).</sub>

<br clear="right" />

<a id="supported-nzxt-kraken-lcd-models"></a>

## Modelos NZXT Kraken LCD compatibles

NZXT-ESC es compatible con refrigeradores líquidos AIO NZXT Kraken con pantalla LCD y NZXT CAM Web Integration, incluidos los modelos Kraken Elite, Kraken Plus, Kraken y Kraken Z actuales y de generaciones anteriores.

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

NZXT-ESC adapta automáticamente el diseño a la resolución, el tamaño y la forma de pantalla del LCD Kraken indicados por la API de NZXT CAM, lo que permite renderizar diseños personalizados, capas de sensores, fondos animados, gráficos y contenido multimedia mediante NZXT CAM Web Integration.

<a id="quick-start"></a>
## Inicio rápido

### Abrir directamente en NZXT CAM

[![Open NZXT-ESC in NZXT CAM](https://img.shields.io/badge/Open%20NZXT--ESC%20in-NZXT%20CAM-8b5cf6?style=for-the-badge)](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)

1. Haz clic en **Open NZXT-ESC in NZXT CAM**.
2. Permite que el navegador abra NZXT CAM.
3. Confirma **Load Web Integration**.
4. Abre la nueva tarjeta de Web Integration y selecciona **Configure**.
5. Crea tu diseño; los cambios se sincronizan con la pantalla Kraken.

<details>
<summary><strong>Configuración manual dentro de NZXT CAM</strong></summary>

1. Abre **NZXT CAM**.
2. Ve a **Lighting → Kraken → LCD Display**.
3. Selecciona **Web Integration**.
4. Abre la configuración de **Custom Web Integration**.
5. Introduce:

   ```text
   https://nzxt-esc.com/
   ```

6. Selecciona **Apply** y después **Add as Card**.
7. Abre la nueva tarjeta y selecciona **Configure**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/40ddafa3-77b9-4320-b50a-9df137cfd4e7"
       alt="Pantalla de configuración de NZXT CAM Web Integration"
       width="48%" />
  <img src="https://github.com/user-attachments/assets/445b8470-219a-45b2-b4e4-b10ba034ee99"
       alt="Añadir NZXT-ESC como tarjeta de NZXT CAM Web Integration"
       width="48%" />
</p>

</details>

## Míralo en acción

<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo1.gif"
       alt="Preset LCD personalizado para NZXT Kraken creado con NZXT-ESC"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo2.gif"
       alt="Diseño animado para la pantalla NZXT Kraken en NZXT-ESC"
       width="48%" />
</p>
<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live1.gif"
       alt="Capa de sensores de NZXT CAM en tiempo real sobre un LCD Kraken"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live2.gif"
       alt="Pantalla LCD Kraken animada y personalizada ejecutándose mediante NZXT CAM"
       width="48%" />
</p>

<a id="features"></a>
## Funciones

| Capacidad | Qué te ofrece |
|---|---|
| **Editor de formato libre** | Arrastra, cambia el tamaño, gira, superpone, bloquea, renombra y coloca con precisión cada elemento. |
| **Edición rápida en la vista previa** | Haz doble clic en un elemento para cambiar su aspecto en el mismo lugar, o usa la barra de herramientas que aparece junto al elemento seleccionado. |
| **Datos de sensores de NZXT CAM en tiempo real** | Crea pantallas personalizadas de CPU, GPU, RAM, temperatura del líquido, potencia, frecuencia y velocidad de ventiladores. |
| **Gráficos de sensores en muchos estilos** | Combina gráficos radiales, de barra, circulares, triangulares y de historial en un mismo diseño. |
| **Colores que siguen a tus sensores** | Haz que textos, valores, iconos y gráficos cambien de color a medida que suben la temperatura y la carga. |
| **Clima en vivo** | Muestra las condiciones actuales, la temperatura y un pronóstico de varios días para tu ciudad. |
| **Relojes, fechas y temporizadores** | Relojes digitales y analógicos, formatos de fecha personalizados, cuentas atrás y cuentas adelante. |
| **Fondos animados** | Usa colores, degradados, imágenes locales, GIF, vídeo MP4, GIPHY, URL de medios directas, YouTube y Pinterest. |
| **Integración de reproducción** | Muestra la portada, la información y el progreso de la pista, y visuales reactivos al sonido desde un cliente local de Windows. |
| **Juegos en la pantalla Kraken** | Juega a [Block Breaker](#games) en la pantalla redonda del refrigerador, con la ventana de NZXT CAM como mando. |
| **Explore y Library** | Explora presets de la comunidad, marca tus favoritos con un me gusta, edita cada parte y mantén tu propia colección. |
| **Comparte con la comunidad** | Envía tu propio diseño a revisión y míralo publicado en Explore y en la Galería de presets. |
| **Almacenamiento local primero** | Los presets usan LocalStorage; los medios locales usan IndexedDB y permanecen en tu dispositivo. |
| **Editor multilingüe** | Utiliza la interfaz en 25 idiomas compatibles. |

### Elementos de capa

El menú Añadir overlay agrupa los elementos en cuatro categorías claras:

| Contenido | Datos | Tiempo | Audio |
|---|---|---|---|
| Texto | Sensor | Reloj | Imagen de portada |
| Forma | Clima | Reloj analógico | Texto en Reproducción |
| Icono | Gráfico Radial | Fecha | Gráfico de progreso |
| Sticker | Gráfico de barra | Cuenta atrás | Visualizador de Barras |
| Imágenes y GIF | Gráfico circular | Cuenta adelante | Visualizador de Onda |
|  | Gráfico de sensor |  | Visualizador Circular |
|  | Gráfico triangular |  |  |

- **Texto** títulos, etiquetas y leyendas con Google Fonts, rellenos degradados, contornos y sombras.
- **Forma** paneles, separadores y marcos con relleno, degradado, borde y luz suave.
- **Icono** una gran biblioteca de iconos con búsqueda.
- **Sticker** busca y coloca stickers animados de GIPHY.
- **Imágenes y GIF** usa una imagen como fondo a pantalla completa o como imagen libre en primer plano.
- **Sensor** cualquier valor de hardware en vivo con control total de unidades y formato.
- **Clima** temperatura, condiciones, sensación térmica, máxima y mínima, humedad, viento, probabilidad de lluvia, índice UV, presión, amanecer y atardecer, para ahora, hoy, mañana o los próximos días.
- **Gráfico Radial, de barra, circular y triangular** indicadores de sensores en vivo en muchos estilos, con degradados, bordes, sombras y segmentos ajustables.
- **Gráfico de sensor** un gráfico en vivo del historial de un sensor.
- **Cuenta atrás y Cuenta adelante** el tiempo que falta para una fecha (o su próxima repetición) y el tiempo transcurrido desde una fecha de inicio.
- **Imagen de portada** la portada de la pista en reproducción en cinco estilos, con efectos y un anillo.
- **Gráfico de progreso** el progreso de la pista en reproducción en muchos estilos.
- **Visualizador de Barras, de Onda y Circular** visuales del espectro de audio en tiempo real.

Siempre que es posible, todos los elementos utilizan el mismo flujo visual: selecciónalos en la vista previa o en la lista de capas y ajusta su posición, tamaño, rotación, orden, estilo y opciones específicas. Un panel de Capas propio mantiene todos los elementos y el fondo fáciles de encontrar, mostrar, ocultar y reordenar.

### Colores que siguen a tus sensores

Los elementos de Texto, Sensor, Icono y gráficos pueden tomar su color de un valor de sensor en vivo. Elige una escala lista como Clásico, Hielo y fuego, De blanco a rojo o Neón, o crea la tuya: añade paradas de color, arrástralas a su sitio y elige transiciones suaves o escalonadas. Así, una lectura de CPU puede quedarse en azul hielo en reposo y pasar a rojo bajo carga, sin ninguna configuración extra.

### Supervisión de hardware

Crea diseños en tiempo real con los datos de supervisión disponibles de NZXT CAM, incluidos:

`temperatura de CPU` · `carga de CPU` · `frecuencia de CPU` · `potencia de CPU` · `velocidad del ventilador de CPU` · `temperatura de GPU` · `carga de GPU` · `frecuencia de GPU` · `potencia de GPU` · `velocidad del ventilador de GPU` · `uso de RAM` · `temperatura del líquido` · `potencia CPU + GPU` · `nombres de CPU y GPU`

Los sistemas con varias GPU pueden seleccionar automáticamente la GPU activa o utilizar una GPU específica. El editor del navegador también proporciona valores simulados cuando la API de NZXT CAM no está disponible, de modo que los diseños se pueden seguir creando y previsualizando.

### Fondos y contenido multimedia

Utiliza un color sólido o un degradado como base y añade contenido desde:

- Archivos locales PNG, JPG, GIF, WebP o MP4
- GIF animados de GIPHY
- URL directas de imágenes y vídeos
- Vídeos de YouTube
- Enlaces multimedia de Pinterest
- Diseños listos de Explore

El contenido de fondo puede posicionarse, escalarse, ajustarse y combinarse con cualquier diseño de capas. Los archivos locales se guardan en IndexedDB y NZXT-ESC no los sube.

### Presets, Explore y Library

- Guarda y organiza hasta **20 presets personalizados** en la Library local.
- Crea cada preset con hasta **40 elementos de capa**.
- Importa y exporta archivos de preset editables para hacer copias de seguridad o compartirlos.
- Descubre diseños de la comunidad en **Explore**, con selecciones de Tendencias y Popular.
- Dale me gusta a los diseños que te encanten y ábrelos en vista detallada antes de añadirlos.
- Añade un preset de Explore, personaliza cada parte y hazlo tuyo.
- **Comparte con la comunidad:** envía tu propio preset a revisión y sigue su estado desde tu lista de envíos.
- Descubre diseños descargables en la [Galería de presets para NZXT Kraken LCD](https://nzxt-esc.com/gallery/).
- Mantén sincronizados la edición y el renderizado de Kraken entre las dos vistas de NZXT CAM.

### Ayuda integrada

Breves consejos de "Cómo usar" y tutoriales viven dentro del editor, ligados al elemento que tienes seleccionado, para que aprendas cada herramienta mientras diseñas.

## Reproducción y visualizador de audio

El cliente opcional para Windows [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket) se ejecuta localmente y envía datos de sesión multimedia y espectro de audio a NZXT-ESC mediante una conexión WebSocket local.

Úsalo para añadir:

- **Imagen de portada** la portada de la pista actual en cinco estilos, con efectos y un anillo
- **Texto en Reproducción** título, artista o álbum con desplazamiento para textos largos
- **Gráfico de progreso** el progreso de la pista en reproducción en muchos estilos
- **Visualizador de Barras, de Onda y Circular** visuales de espectro y forma de onda en tiempo real personalizables

No está limitado a Spotify. La aplicación complementaria lee las sesiones multimedia de Windows compatibles y la salida de audio del sistema desde navegadores, reproductores multimedia y otras aplicaciones.

<a id="languages"></a>
## Idiomas

Actualmente, el editor es compatible con:

`English` · `Türkçe` · `Español` · `Deutsch` · `Português` · `Français`
· `Italiano` · `日本語` · `ไทย` · `Polski` · `Svenska` · `Nederlands`
· `한국어` · `Русский` · `हिन्दी` · `Bahasa Indonesia` · `Čeština`
· `Filipino` · `العربية` · `Bahasa Melayu` · `Ελληνικά` · `繁體中文` · `Tiếng Việt` · `Українська` · `Magyar`

**Documentación traducida:**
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

## Privacidad y almacenamiento local

NZXT-ESC está diseñado en torno al almacenamiento local del navegador:

- La configuración de los presets se guarda en **LocalStorage**.
- Las imágenes y los vídeos locales se guardan en **IndexedDB**.
- Las lecturas de sensores de NZXT CAM y los presets creados por el usuario no se envían a los sistemas de analítica.
- La aplicación no recopila intencionadamente información de identificación personal.

El sitio de producción utiliza **Google Tag Manager** y **Google Analytics 4** para analítica anónima del producto. **CookieYes** gestiona el consentimiento cuando es necesario, y las cookies de Google Analytics se habilitan según las preferencias de consentimiento del usuario.

El sitio web publicado también utiliza **Cloudflare Web Analytics**, habilitado mediante Cloudflare Pages y funcionando de forma independiente de Google Tag Manager. Ofrece analítica de tráfico y rendimiento del sitio web centrada en la privacidad, sin utilizar cookies ni LocalStorage.

### Contribuir

Las contribuciones y los pull requests concretos son bienvenidos. Antes de realizar cambios de arquitectura, lee:

- [CONTRIBUTING.md](../CONTRIBUTING.md)
- [Código de conducta](../CODE_OF_CONDUCT.md)
- [Política de seguridad](../SECURITY.md)

<a id="faq"></a>
## Preguntas frecuentes

<details>
<summary><strong>¿Necesito instalar NZXT-ESC?</strong></summary>

El editor principal no necesita una instalación independiente. Ábrelo mediante NZXT CAM Web Integration. Solo las capas de música opcionales requieren el cliente local NowPlaying.WebSocket para Windows.

</details>

<details>
<summary><strong>¿NZXT-ESC funciona sin NZXT CAM?</strong></summary>

El editor puede abrirse en un navegador normal y utiliza valores de sensores simulados para diseñar. La supervisión de hardware en tiempo real y la salida en la pantalla Kraken requieren NZXT CAM Web Integration.

</details>

<details>
<summary><strong>¿Qué modelos NZXT Kraken son compatibles?</strong></summary>

NZXT-ESC es compatible con refrigeradores con pantalla LCD de las series **NZXT Kraken Elite, Kraken Plus, Kraken (2023) y Kraken Z** que ofrecen el modo de pantalla NZXT CAM Web Integration.

Consulta la lista completa en [Modelos NZXT Kraken LCD compatibles](#supported-nzxt-kraken-lcd-models).

</details>

<details>
<summary><strong>¿Dónde se guardan los presets y los medios locales?</strong></summary>

Los presets se guardan en LocalStorage del navegador. Las imágenes y los vídeos locales se guardan en IndexedDB. Exporta periódicamente los presets importantes al cambiar de navegador, instalación de Windows u ordenador.

</details>

<details>
<summary><strong>¿La función de reproducción requiere Spotify?</strong></summary>

No. NowPlaying.WebSocket utiliza las sesiones multimedia de Windows compatibles y el audio del sistema, por lo que puede funcionar con navegadores y otras aplicaciones multimedia compatibles.

</details>

<details>
<summary><strong>¿Se pueden editar los presets de la comunidad?</strong></summary>

Sí. Los presets importados desde Explore son totalmente editables después de añadirlos a la Library.

</details>

<details>
<summary><strong>¿Puedo compartir mi propio diseño?</strong></summary>

Sí. Usa **Comparte con la comunidad** en el editor para enviar tu preset a revisión. Los diseños aprobados aparecen en Explore y en la [Galería de presets](https://nzxt-esc.com/gallery/).

</details>

<details>
<summary><strong>¿De dónde obtiene sus datos el elemento Clima?</strong></summary>

Añade un elemento Clima e introduce tu ciudad una sola vez. NZXT-ESC mostrará las condiciones actuales y el pronóstico de esa ciudad en la pantalla de tu Kraken.

</details>

<details>
<summary><strong>¿Cómo se juega en la pantalla LCD de un NZXT Kraken?</strong></summary>

Abre NZXT-ESC mediante NZXT CAM Web Integration, selecciona **Configure** y pulsa **Juego** junto a **Explorar**. Block Breaker aparece en la pantalla de tu Kraken y la ventana de NZXT-ESC se convierte en el mando. Se juega en la pantalla del Kraken, así que no funciona en un navegador normal.

</details>

<details>
<summary><strong>¿En qué refrigeradores Kraken funciona Block Breaker?</strong></summary>

En los modelos Kraken con LCD en los que NZXT CAM permite ajustar la Web Integration a 20 FPS o más, como Kraken Elite, Kraken Plus y Kraken (2023). Las pantallas de la serie Kraken Z no alcanzan esa frecuencia.

</details>

<details>
<summary><strong>¿Cómo funciona el acceso de patrocinador?</strong></summary>

NZXT-ESC se desarrolla y mantiene de forma independiente. Después de que hayas tenido tiempo suficiente para probar el proyecto de verdad, NZXT-ESC puede preguntarte si quieres apoyar su desarrollo continuo o tomarte un poco más de tiempo para decidir.

El apoyo no tiene por qué implicar dinero. Los comentarios, los informes de errores, las ideas, compartir el proyecto, ayudar a otros a descubrirlo y otras contribuciones significativas de la comunidad también ayudan a que NZXT-ESC crezca.

Los códigos de acceso de patrocinador están disponibles para los patrocinadores del proyecto y también pueden regalarse a miembros de la comunidad que contribuyan de forma significativa a NZXT-ESC.

El tiempo de uso solo se cuenta mientras NZXT-ESC se ejecuta activamente en la pantalla Kraken.

</details>

<a id="license"></a>
## Licencia

NZXT-ESC se publica bajo la licencia **Creative Commons Atribución-NoComercial 4.0 Internacional (CC BY-NC 4.0)**.

**Permitido:** usar, compartir y adaptar NZXT-ESC con fines no comerciales, dando crédito claro al proyecto original e incluyendo un enlace a la licencia.

**Uso comercial:** la venta, inclusión en paquetes, alquiler, integración en un producto de pago o cualquier otro uso monetizado no está cubierto por la licencia y requiere permiso previo por escrito del propietario del proyecto.

**Nombre y logotipo:** la licencia no cubre el nombre ni el logotipo de NZXT-ESC. Las versiones modificadas o compartidas no pueden presentarse como el proyecto oficial ni como respaldadas por él.

Consulta [LICENSE](../LICENSE) y el [texto completo de la licencia](https://creativecommons.org/licenses/by-nc/4.0/legalcode).

## Soporte y comunidad

- **Sitio web:** [nzxt-esc.com](https://nzxt-esc.com/)
- **YouTube:** [@nzxt-esc](https://youtube.com/@nzxt-esc)
- **Instagram:** [@nzxtesc](https://www.instagram.com/nzxtesc/)
- **Última versión:** [GitHub Releases](https://github.com/mrgogo7/nzxt-esc/releases/latest)
- **Errores e ideas:** [GitHub Issues](https://github.com/mrgogo7/nzxt-esc/issues)

Sigue a NZXT-ESC en YouTube e Instagram para ver muestras, nuevas funciones, tutoriales, configuraciones de la comunidad y novedades del proyecto.

Si NZXT-ESC se ha ganado un lugar en tu configuración, hay muchas formas de apoyar el proyecto: comparte comentarios e ideas, informa de errores, ayuda a otros a descubrir NZXT-ESC, contribuye a la comunidad - o simplemente invítame a un café.

Cada tipo de contribución ayuda a que NZXT-ESC siga avanzando, mientras que el apoyo mediante café ayuda a cubrir los costes de servidor, API, alojamiento y mantenimiento.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

Creado por **Gökhan AKGÜL (mRGogo)** - impulsado por café y horarios de sueño cuestionables.
