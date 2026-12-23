# NZXT-ESC - A melhor NZXT Web Integration

### Editor avançado de layouts e personalização de tela para NZXT Kraken AIO

Personalize o LCD do seu NZXT Kraken com layouts de arrastar e soltar, temperaturas de CPU/GPU e dados do sistema, gráficos de sensores, clima ao vivo, imagens, GIFs, vídeos, relógios, datas, contagens regressivas, Now Playing, capas e visualizadores de áudio pelo **NZXT CAM Web Integration**. Agora você também pode [jogar no LCD do seu Kraken](#games).

[![Latest Release](https://img.shields.io/github/v/release/mrgogo7/nzxt-esc?style=flat-square&label=release&color=8b5cf6)](https://github.com/mrgogo7/nzxt-esc/releases/latest)
[![NZXT CAM](https://img.shields.io/badge/NZXT%20CAM-Web%20Integration-8b5cf6?style=flat-square)](https://nzxt-esc.com/)
[![Languages](https://img.shields.io/badge/languages-25-22c55e?style=flat-square)](#languages)
[![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)](#license)

[Abrir no NZXT CAM](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)
· [Abrir editor web](https://nzxt-esc.com/)
· [Jogos](#games)
· [Modelos Kraken compatíveis](#supported-nzxt-kraken-lcd-models)
· [Recursos](#features)
· [Início rápido](#quick-start)
· [Perguntas frequentes](#faq)

  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/nzxt-esc-editor.png"
       alt="Editor de layouts LCD NZXT Kraken com arrastar e soltar do NZXT-ESC"
       width="70%" />

> [!NOTE]
> **O NZXT-ESC é um projeto independente da comunidade.** Não é afiliado, patrocinado nem endossado pela NZXT.

Se o NZXT-ESC melhorou seu setup, você pode apoiar o desenvolvimento contínuo:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

## Personalização do LCD NZXT Kraken sem layouts fixos

O NZXT-ESC transforma a tela do NZXT Kraken em uma tela livre de criação. Posicione cada sensor, gráfico, relógio, clima, imagem ou mídia exatamente onde quiser. Redimensione, gire, reordene, renomeie, bloqueie e estilize direto na pré-visualização enquanto vê o resultado ao vivo no NZXT CAM.

O editor principal **não exige conta** nem **instalação separada para o usuário final**. Presets e mídias locais permanecem no armazenamento do navegador. As sobreposições opcionais de música usam o aplicativo complementar local para Windows [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket).

<a id="games"></a>

## Jogue no LCD do NZXT Kraken

<a href="https://nzxt-esc.com/">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Block-Breaker-v6.12.23.webp"
       alt="Block Breaker, jogo para o LCD do Kraken em um water cooler AIO redondo, com blocos em arco, lasers, bombas e combos, jogado com o NZXT-ESC"
       align="right"
       width="36%" />
</a>

A tela do seu water cooler AIO pode fazer mais do que mostrar temperaturas. Jogue **Block Breaker** direto no seu Kraken: o jogo roda no LCD redondo e a janela do NZXT-ESC no NZXT CAM vira o seu controle.

Ele foi feito para a tela redonda: a borda do display é a parede, os blocos são arcos e a raquete se move pela borda. Pegue power-ups, encadeie combos, dispare lasers e bombas e veja até onde você chega conforme as fases ficam mais difíceis.

Para começar, abra o seu cartão do NZXT-ESC no NZXT CAM, selecione **Configure** e clique em **Jogo** ao lado de **Explorar**. Jogue com o mouse ou com <kbd>A</kbd> / <kbd>D</kbd>. Há mais jogos planejados.

<sub>Precisa de uma taxa de quadros da Web Integration de pelo menos 20 FPS no NZXT CAM, por isso não roda nas telas da série Kraken Z (Z53, Z63, Z73).</sub>

<br clear="right" />

<a id="supported-nzxt-kraken-lcd-models"></a>

## Modelos NZXT Kraken LCD compatíveis

O NZXT-ESC é compatível com resfriadores líquidos AIO NZXT Kraken equipados com tela LCD e NZXT CAM Web Integration, incluindo os modelos atuais e de gerações anteriores das linhas Kraken Elite, Kraken Plus, Kraken e Kraken Z.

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

O NZXT-ESC adapta automaticamente o layout à resolução, ao tamanho e ao formato da tela do Kraken LCD informados pela API do NZXT CAM, permitindo que layouts personalizados, sobreposições de sensores, fundos animados, gráficos e mídias sejam renderizados pelo NZXT CAM Web Integration.

<a id="quick-start"></a>
## Início rápido

### Abrir diretamente no NZXT CAM

[![Open NZXT-ESC in NZXT CAM](https://img.shields.io/badge/Open%20NZXT--ESC%20in-NZXT%20CAM-8b5cf6?style=for-the-badge)](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)

1. Clique em **Open NZXT-ESC in NZXT CAM**.
2. Permita que o navegador abra o NZXT CAM.
3. Confirme **Load Web Integration**.
4. Abra o novo cartão de Web Integration e selecione **Configure**.
5. Crie seu layout; as alterações serão sincronizadas com a tela Kraken.

<details>
<summary><strong>Configuração manual dentro do NZXT CAM</strong></summary>

1. Abra o **NZXT CAM**.
2. Acesse **Lighting → Kraken → LCD Display**.
3. Selecione **Web Integration**.
4. Abra as configurações de **Custom Web Integration**.
5. Digite:

   ```text
   https://nzxt-esc.com/
   ```

6. Selecione **Apply** e depois **Add as Card**.
7. Abra o novo cartão e selecione **Configure**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/40ddafa3-77b9-4320-b50a-9df137cfd4e7"
       alt="Tela de configuração do NZXT CAM Web Integration"
       width="48%" />
  <img src="https://github.com/user-attachments/assets/445b8470-219a-45b2-b4e4-b10ba034ee99"
       alt="Adicionar o NZXT-ESC como cartão do NZXT CAM Web Integration"
       width="48%" />
</p>

</details>

## Veja em funcionamento

<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo1.gif"
       alt="Preset LCD personalizado para NZXT Kraken criado com o NZXT-ESC"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo2.gif"
       alt="Layout animado para a tela NZXT Kraken no NZXT-ESC"
       width="48%" />
</p>
<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live1.gif"
       alt="Sobreposição de sensores do NZXT CAM ao vivo em um LCD Kraken"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live2.gif"
       alt="Tela LCD Kraken animada e personalizada executada pelo NZXT CAM"
       width="48%" />
</p>

<a id="features"></a>
## Recursos

| Recurso | O que ele oferece |
|---|---|
| **Editor de layout livre** | Arraste, redimensione, gire, organize em camadas, bloqueie, renomeie e posicione cada elemento com precisão. |
| **Edição rápida na pré-visualização** | Clique duas vezes em um elemento para mudar a aparência no lugar, ou use a barra de ferramentas que aparece ao lado do elemento selecionado. |
| **Dados de sensores do NZXT CAM ao vivo** | Crie telas personalizadas para CPU, GPU, RAM, temperatura do líquido, energia, frequência e velocidade de ventoinhas. |
| **Gráficos de sensores em vários estilos** | Combine gráficos radiais, de barra, circulares, triangulares e de histórico em um só layout. |
| **Cores que acompanham seus sensores** | Textos, valores, ícones e gráficos mudam de cor conforme a temperatura e a carga sobem. |
| **Clima ao vivo** | Mostre as condições atuais, a temperatura e a previsão de vários dias para a sua cidade. |
| **Relógios, datas e timers** | Relógios digitais e analógicos, formatos de data personalizados, contagens regressivas e progressivas. |
| **Fundos animados** | Use cores, gradientes, imagens locais, GIFs, vídeos MP4, GIPHY, URLs diretas de mídia, YouTube e Pinterest. |
| **Integração Now Playing** | Mostre a capa, as informações e o progresso da faixa e visuais que reagem ao som a partir de um cliente local do Windows. |
| **Jogos no LCD do Kraken** | Jogue [Block Breaker](#games) na tela redonda do cooler, usando a janela do NZXT CAM como controle. |
| **Explore e Library** | Navegue pelos presets da comunidade, curta seus favoritos, edite cada parte e mantenha sua própria coleção. |
| **Compartilhe com a comunidade** | Envie seu próprio layout para revisão e veja-o publicado no Explore e na Galeria de presets. |
| **Armazenamento local em primeiro lugar** | Os presets usam LocalStorage; as mídias locais usam IndexedDB e permanecem no seu dispositivo. |
| **Editor multilíngue** | Use a interface em 25 idiomas compatíveis. |

### Elementos de sobreposição

O menu Adicionar overlay agrupa os elementos em quatro categorias claras:

| Conteúdo | Dados | Hora | Áudio |
|---|---|---|---|
| Texto | Sensor | Relógio | Imagem de capa |
| Forma | Clima | Relógio analógico | Texto em Reprodução |
| Ícone | Gráfico Radial | Data | Gráfico de progresso |
| Sticker | Gráfico de barra | Contagem regressiva | Visualizador de Barras |
| Imagens e GIFs | Gráfico circular | Contagem progressiva | Visualizador de Onda |
|  | Gráfico de sensor |  | Visualizador Circular |
|  | Gráfico triangular |  |  |

- **Texto** títulos, rótulos e legendas com Google Fonts, preenchimento em gradiente, contorno e sombra.
- **Forma** painéis, divisores e molduras com preenchimento, gradiente, borda e luz suave.
- **Ícone** uma grande biblioteca de ícones com busca.
- **Sticker** busque e posicione stickers animados do GIPHY.
- **Imagens e GIFs** use uma imagem como fundo em tela cheia ou como imagem livre em primeiro plano.
- **Sensor** qualquer valor de hardware ao vivo, com controle total de unidades e formato.
- **Clima** temperatura, condições, sensação térmica, máxima e mínima, umidade, vento, chance de chuva, índice UV, pressão, nascer e pôr do sol, para agora, hoje, amanhã ou os próximos dias.
- **Gráfico Radial, de barra, circular e triangular** indicadores de sensores ao vivo em vários estilos, com gradientes, bordas, sombras e segmentos ajustáveis.
- **Gráfico de sensor** um gráfico ao vivo do histórico de um sensor.
- **Contagem regressiva e progressiva** o tempo que falta para uma data (ou a próxima repetição dela) e o tempo desde uma data de início.
- **Imagem de capa** a capa da faixa em reprodução em cinco estilos, com efeitos e anel.
- **Gráfico de progresso** o progresso da faixa em reprodução em vários estilos.
- **Visualizador de Barras, de Onda e Circular** visuais do espectro de áudio em tempo real.

Sempre que possível, todos os elementos usam o mesmo fluxo visual: selecione o elemento na prévia ou na lista de camadas e ajuste sua posição, tamanho, rotação, ordem, estilo e opções específicas do tipo. Um painel de Camadas próprio deixa todos os elementos e o fundo fáceis de encontrar, mostrar, ocultar e reordenar.

### Cores que acompanham seus sensores

Elementos de Texto, Sensor, Ícone e gráficos podem pegar a cor de um valor de sensor ao vivo. Escolha uma escala pronta como Clássico, Gelo e fogo, Do branco ao vermelho ou Neon, ou crie a sua: adicione pontos de cor, arraste-os para o lugar e escolha transições suaves ou em degraus. Assim, a leitura da CPU pode ficar azul-gelo em repouso e virar vermelha sob carga, sem nenhuma configuração extra.

### Monitoramento de hardware

Crie layouts ao vivo usando os dados de monitoramento disponíveis do NZXT CAM, incluindo:

`temperatura da CPU` · `carga da CPU` · `frequência da CPU` · `potência da CPU` · `velocidade da ventoinha da CPU` · `temperatura da GPU` · `carga da GPU` · `frequência da GPU` · `potência da GPU` · `velocidade da ventoinha da GPU` · `uso de RAM` · `temperatura do líquido` · `potência CPU + GPU` · `nomes da CPU e da GPU`

Sistemas com várias GPUs podem selecionar automaticamente a GPU ativa ou usar uma GPU específica. O editor do navegador também fornece valores simulados quando a API do NZXT CAM não está disponível, permitindo continuar criando e visualizando layouts.

### Fundos e mídia

Use uma cor sólida ou um gradiente como base e adicione mídia de:

- Arquivos locais PNG, JPG, GIF, WebP ou MP4
- GIFs animados do GIPHY
- URLs diretas de imagem e vídeo
- Vídeos do YouTube
- Links de mídia do Pinterest
- Designs prontos do Explore

A mídia de fundo pode ser posicionada, redimensionada, ajustada e combinada com qualquer layout de sobreposição. Os arquivos locais são armazenados no IndexedDB e não são enviados pelo NZXT-ESC.

### Presets, Explore e Library

- Salve e organize até **20 presets personalizados** na Library local.
- Crie cada preset com até **40 elementos de sobreposição**.
- Importe e exporte arquivos de preset editáveis para backup ou compartilhamento.
- Descubra layouts da comunidade no **Explore**, com as seleções Em alta e Popular.
- Curta os designs de que você gosta e abra a visualização detalhada antes de adicioná-los.
- Adicione um preset do Explore, personalize cada parte e deixe-o com a sua cara.
- **Compartilhe com a comunidade:** envie seu próprio preset para revisão e acompanhe o status na sua lista de envios.
- Descubra designs para baixar na [Galeria de presets para NZXT Kraken LCD](https://nzxt-esc.com/gallery/).
- Mantenha a edição e a renderização do Kraken sincronizadas entre as duas visualizações do NZXT CAM.

### Ajuda integrada

Dicas curtas de "Como usar" e tutoriais ficam dentro do editor, ligados ao elemento selecionado, para você aprender cada ferramenta enquanto cria.

## Now Playing e Visualizador de Áudio

O cliente opcional para Windows [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket) é executado localmente e envia dados da sessão de mídia e do espectro de áudio ao NZXT-ESC por uma conexão WebSocket local.

Use-o para adicionar:

- **Imagem de capa** a capa da faixa atual em cinco estilos, com efeitos e anel
- **Texto em Reprodução** título, artista ou álbum com rolagem para textos longos
- **Gráfico de progresso** o progresso da faixa em reprodução em vários estilos
- **Visualizador de Barras, de Onda e Circular** visuais de espectro e forma de onda em tempo real personalizáveis

Não se limita ao Spotify. O aplicativo complementar lê sessões de mídia compatíveis do Windows e a saída de áudio do sistema de navegadores, players de mídia e outros aplicativos.

<a id="languages"></a>
## Idiomas

Atualmente, o editor oferece suporte a:

`English` · `Türkçe` · `Español` · `Deutsch` · `Português` · `Français`
· `Italiano` · `日本語` · `ไทย` · `Polski` · `Svenska` · `Nederlands`
· `한국어` · `Русский` · `हिन्दी` · `Bahasa Indonesia` · `Čeština`
· `Filipino` · `العربية` · `Bahasa Melayu` · `Ελληνικά` · `繁體中文` · `Tiếng Việt` · `Українська` · `Magyar`

**Documentação traduzida:**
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

## Privacidade e armazenamento local

O NZXT-ESC foi projetado com base no armazenamento local do navegador:

- A configuração dos presets é armazenada no **LocalStorage**.
- Imagens e vídeos locais são armazenados no **IndexedDB**.
- Leituras de sensores do NZXT CAM e presets criados pelo usuário não são enviados para análise.
- O aplicativo não coleta intencionalmente informações de identificação pessoal.

O site de produção usa **Google Tag Manager** e **Google Analytics 4** para análises opcionais e anônimas do produto. O **CookieYes** gerencia o consentimento quando necessário, e os cookies do Google Analytics são ativados de acordo com as escolhas de consentimento do usuário.

O site publicado também usa o **Cloudflare Web Analytics**, ativado pelo Cloudflare Pages e funcionando de forma independente do Google Tag Manager. Ele fornece análises de tráfego e desempenho do site com foco em privacidade, sem usar cookies ou LocalStorage.

### Contribuição

Contribuições e pull requests focados são bem-vindos. Antes de fazer alterações arquiteturais, leia:

- [CONTRIBUTING.md](../CONTRIBUTING.md)
- [Código de Conduta](../CODE_OF_CONDUCT.md)
- [Política de Segurança](../SECURITY.md)

<a id="faq"></a>
## Perguntas frequentes

<details>
<summary><strong>Preciso instalar o NZXT-ESC?</strong></summary>

O editor principal não exige uma instalação separada. Abra-o pelo NZXT CAM Web Integration. Somente as sobreposições opcionais de música exigem o cliente local NowPlaying.WebSocket para Windows.

</details>

<details>
<summary><strong>O NZXT-ESC funciona sem o NZXT CAM?</strong></summary>

O editor pode ser aberto em um navegador comum e usa valores simulados de sensores para criação. O monitoramento de hardware ao vivo e a saída na tela Kraken exigem o NZXT CAM Web Integration.

</details>

<details>
<summary><strong>Quais modelos NZXT Kraken são compatíveis?</strong></summary>

O NZXT-ESC é compatível com resfriadores com tela LCD das linhas **NZXT Kraken Elite, Kraken Plus, Kraken (2023) e Kraken Z** que oferecem o modo de exibição NZXT CAM Web Integration.

Veja a lista completa de [Modelos NZXT Kraken LCD compatíveis](#supported-nzxt-kraken-lcd-models).

</details>

<details>
<summary><strong>Onde os presets e as mídias locais são armazenados?</strong></summary>

Os presets são armazenados no LocalStorage do navegador. Imagens e vídeos locais são armazenados no IndexedDB. Exporte presets importantes regularmente ao mudar de navegador, instalação do Windows ou computador.

</details>

<details>
<summary><strong>O Now Playing exige Spotify?</strong></summary>

Não. O NowPlaying.WebSocket usa sessões de mídia compatíveis do Windows e o áudio do sistema, podendo funcionar com navegadores e outros aplicativos de mídia compatíveis.

</details>

<details>
<summary><strong>Os presets da comunidade podem ser editados?</strong></summary>

Sim. Presets importados de Explore são totalmente editáveis depois de adicionados à Library.

</details>

<details>
<summary><strong>Posso compartilhar meu próprio layout?</strong></summary>

Sim. Use **Compartilhe com a comunidade** no editor para enviar seu preset para revisão. Os designs aprovados aparecem no Explore e na [Galeria de presets](https://nzxt-esc.com/gallery/).

</details>

<details>
<summary><strong>De onde o elemento Clima tira os dados?</strong></summary>

Adicione um elemento Clima e informe sua cidade uma vez. O NZXT-ESC passa a mostrar as condições atuais e a previsão dessa cidade na tela do seu Kraken.

</details>

<details>
<summary><strong>Como jogar no LCD de um NZXT Kraken?</strong></summary>

Abra o NZXT-ESC pelo NZXT CAM Web Integration, selecione **Configure** e clique em **Jogo** ao lado de **Explorar**. O Block Breaker aparece na tela do seu Kraken e a janela do NZXT-ESC vira o controle. O jogo acontece na tela do Kraken, por isso não funciona em um navegador comum.

</details>

<details>
<summary><strong>Em quais coolers Kraken o Block Breaker funciona?</strong></summary>

Nos modelos Kraken com LCD em que o NZXT CAM permite ajustar a Web Integration para 20 FPS ou mais, como Kraken Elite, Kraken Plus e Kraken (2023). As telas da série Kraken Z não chegam a essa taxa de quadros.

</details>

<details>
<summary><strong>Como funciona o Acesso de Apoiador?</strong></summary>

O NZXT-ESC é desenvolvido e mantido de forma independente. Depois que você tiver tempo suficiente para conhecer o projeto de verdade, o NZXT-ESC pode perguntar se você gostaria de apoiar seu desenvolvimento contínuo ou ter um pouco mais de tempo para decidir.

Apoiar não precisa significar dinheiro. Feedback, relatos de bugs, ideias, divulgar o projeto, ajudar outras pessoas a descobri-lo e outras contribuições relevantes da comunidade ajudam o NZXT-ESC a crescer.

Os Códigos de Acesso de Apoiador estão disponíveis para quem apoia o projeto e também podem ser presenteados a membros da comunidade que contribuem de forma significativa com o NZXT-ESC.

O tempo de uso é contado apenas enquanto o NZXT-ESC está em execução ativa na tela do Kraken.

</details>

<a id="license"></a>
## Licença

O NZXT-ESC é distribuído sob a licença **Creative Commons Atribuição-NãoComercial 4.0 Internacional (CC BY-NC 4.0)**.

**Permitido:** usar, compartilhar e adaptar o NZXT-ESC para fins não comerciais, com crédito claro ao projeto original e um link para a licença.

**Uso comercial:** venda, inclusão em pacotes, aluguel, integração a um produto pago ou qualquer outro uso monetizado não é coberto pela licença e exige autorização prévia por escrito do proprietário do projeto.

**Nome e logotipo:** a licença não abrange o nome nem o logotipo do NZXT-ESC. Versões modificadas ou compartilhadas não podem ser apresentadas como o projeto oficial nem como endossadas por ele.

Consulte [LICENSE](../LICENSE) e o [texto completo da licença](https://creativecommons.org/licenses/by-nc/4.0/legalcode).

## Suporte e comunidade

- **Site:** [nzxt-esc.com](https://nzxt-esc.com/)
- **YouTube:** [@nzxt-esc](https://youtube.com/@nzxt-esc)
- **Instagram:** [@nzxtesc](https://www.instagram.com/nzxtesc/)
- **Versão mais recente:** [GitHub Releases](https://github.com/mrgogo7/nzxt-esc/releases/latest)
- **Relatos de bugs e ideias:** [GitHub Issues](https://github.com/mrgogo7/nzxt-esc/issues)

Siga o NZXT-ESC no YouTube e no Instagram para ver demonstrações, novos recursos, tutoriais, configurações da comunidade e novidades do projeto.

Se o NZXT-ESC conquistou um lugar no seu setup, há muitas formas de apoiar o projeto: compartilhe feedback e ideias, relate bugs, ajude outras pessoas a descobrir o NZXT-ESC, contribua com a comunidade - ou simplesmente me pague um café.

Todo tipo de contribuição ajuda o NZXT-ESC a avançar, enquanto o apoio via café ajuda a cobrir os custos de servidor, API, hospedagem e manutenção.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

Criado por **Gökhan AKGÜL (mRGogo)** - movido a café e horários de sono questionáveis.
