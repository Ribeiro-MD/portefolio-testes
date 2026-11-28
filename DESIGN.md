---
name: Caderneta RibeiroMD 2026
description: Portefólio como caderneta de cromos — cada projeto é um cromo numerado que se vira para ler o verso.
colors:
  mesa: "#1d1e22"
  mesa-2: "#2a2c31"
  capa: "#c01f25"
  sol: "#ffcc1a"
  papel: "#ffffff"
  tinta: "#16171a"
  tinta-2: "#55585f"
  apps: "#2148c0"
  web: "#0d7c73"
  auto: "#c4410f"
  mods: "#17803f"
  plugins: "#6b2fc4"
typography:
  display:
    fontFamily: "Big Shoulders Display, Archivo, sans-serif"
    fontSize: "clamp(64px, 9vw, 6rem)"
    fontWeight: 900
    lineHeight: 0.86
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Big Shoulders Display, Archivo, sans-serif"
    fontSize: "clamp(56px, 6.5vw, 6rem)"
    fontWeight: 900
    lineHeight: 0.86
    letterSpacing: "-0.01em"
  number:
    fontFamily: "Big Shoulders Display, Archivo, sans-serif"
    fontSize: "44px"
    fontWeight: 900
    lineHeight: 1
  title:
    fontFamily: "Big Shoulders Display, Archivo, sans-serif"
    fontSize: "26px"
    fontWeight: 900
    lineHeight: 1
    letterSpacing: "0.01em"
  body:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.5
    fontFeature: "tnum"
  label:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 800
    lineHeight: 1.25
    letterSpacing: "0.06em"
rounded:
  badge: "5px"
  arte: "6px"
  separador: "9px"
  botao: "10px"
  raio: "12px"
  cupao: "14px"
  dupla: "16px"
  capa: "18px"
spacing:
  moldura: "7px"
  ranhuras: "clamp(14px, 1.8vw, 24px)"
  mesa: "clamp(10px, 2vw, 24px)"
  entre-paginas: "clamp(18px, 3vw, 36px)"
  pagina: "clamp(28px, 4vw, 56px)"
  capa: "clamp(28px, 5vw, 72px)"
components:
  button-primary:
    backgroundColor: "{colors.sol}"
    textColor: "{colors.tinta}"
    rounded: "{rounded.botao}"
    padding: "15px 24px 14px"
    typography: "{typography.title}"
  separador:
    backgroundColor: "{colors.apps}"
    textColor: "{colors.papel}"
    rounded: "{rounded.separador}"
    padding: "10px 14px 9px"
  cromo:
    backgroundColor: "{colors.papel}"
    textColor: "{colors.tinta}"
    rounded: "{rounded.raio}"
    padding: "{spacing.moldura}"
  cromo-numero:
    backgroundColor: "{colors.papel}"
    textColor: "{colors.tinta}"
    rounded: "{rounded.badge}"
    padding: "4px 6px 3px"
  cromo-stat:
    backgroundColor: "{colors.sol}"
    textColor: "{colors.tinta}"
    rounded: "{rounded.badge}"
    padding: "5px 7px 4px"
  verso-link:
    backgroundColor: "{colors.apps}"
    textColor: "{colors.papel}"
    rounded: "{rounded.arte}"
    padding: "6px 8px 5px"
  verso-link-hover:
    backgroundColor: "{colors.sol}"
    textColor: "{colors.tinta}"
  cupao:
    backgroundColor: "{colors.papel}"
    textColor: "{colors.tinta}"
    rounded: "{rounded.cupao}"
    padding: "26px 32px 18px"
---

# Design System: Caderneta RibeiroMD 2026

## Overview

**Creative North Star: "A Caderneta em Cima da Mesa"**

O sistema é um álbum de cromos físico pousado numa mesa escura. Tudo o que aparece no ecrã é uma peça impressa ou colada: a capa e a contracapa vermelhas, as duplas páginas de cada coleção impressas numa cor saturada com trama de meio-tom, as ranhuras onde os cromos colam e os próprios cromos, de moldura branca e cantos arredondados, com a sombra macia de um autocolante que levanta ligeiramente do papel. A mesa (#1d1e22) é o único fundo; nada flutua fora de um objeto do álbum.

A densidade é a de uma caderneta cheia: muitos cromos por página, cada um pequeno mas legível, com número grande, nome em maiúsculas condensadas e uma única estatística real num selo amarelo. A personalidade é de coleção, não de vitrine: a quantidade e a numeração (#01 a #34) são o argumento. O movimento é físico: o cromo vira em 3D para mostrar o verso, os brilhantes refletem a luz conforme o rato, e na capa os cromos saem da saqueta em leque uma única vez.

Rejeições confirmadas: o hero com grelha de cartões escuros que o conceito substitui, e o mundo anterior de mapa de metro, que foi construído e recusado pelo utilizador. Nenhum dos dois volta como padrão.

**Key Characteristics:**
- Fundo de mesa escuro e plano; todas as superfícies são objetos do álbum com sombra própria.
- Uma cor saturada por coleção, herdada por tudo o que pertence a essa coleção.
- Vermelho e amarelo reservados à capa, à contracapa e à ação.
- Tipografia condensada e pesada em maiúsculas para nomes e números; Archivo para ler.
- Cromos em proporção 5:7 com moldura branca de 7px e cantos de 12px.
- Interação assinatura: virar o cromo (3D) para ver o verso com ficha e links.

## Colors

Paleta de papelaria impressa: um neutro de mesa quase preto, papel branco, um vermelho de capa, um amarelo-sol de ação e cinco cores de coleção saturadas.

### Primary
- **Vermelho Capa** (`capa`): capa e contracapa do álbum, e o cromo #00 do avatar. Só aparece nas extremidades da caderneta; nunca como cor de coleção nem de interface.
- **Amarelo Sol** (`sol`): a cor da ação e do destaque. Botão "Abrir a caderneta", selo da estatística no cromo, contorno de foco, hover dos links do verso, palavra de destaque nos títulos da capa e da contracapa, marcadores da legenda do cromo especial e a seleção de texto.

### Secondary (cores de coleção)
- **Azul Apps** (`apps`): coleção Apps.
- **Verde-Azulado Web** (`web`): coleção Web.
- **Laranja Automações** (`auto`): coleção Automações.
- **Verde Mods** (`mods`): coleção Mods.
- **Roxo Plugins** (`plugins`): coleção Plugins.

Cada cor de coleção entra como a variável `--c` no elemento da coleção e é herdada pelo separador, pela dupla página, pela arte do cromo, pelo cabeçalho do verso e pelos links do verso. Todas suportam texto branco.

### Neutral
- **Mesa** (`mesa`): fundo da página, da barra de separadores e `theme-color`.
- **Mesa Funda** (`mesa-2`): linha inferior da barra de separadores.
- **Papel** (`papel`): moldura e verso dos cromos, cupão, selo do número; também a cor do texto sobre as páginas coloridas.
- **Tinta** (`tinta`): texto sobre papel e sobre amarelo.
- **Tinta Clara** (`tinta-2`): texto secundário sobre papel (tipo do projeto, termos da ficha, rótulos do cupão).

### Named Rules
**The Uma Coleção, Uma Cor Rule.** Tudo o que pertence a uma coleção usa a cor dessa coleção via `--c` e nenhuma outra cor saturada. Uma coleção nova ganha uma sexta cor saturada que suporte texto branco; nunca reutiliza a de outra.

**The Sol É Ação Rule.** O amarelo marca o que se pode fazer ou o número que importa. Não serve de fundo de secção nem de decoração.

**The Vermelho Só nas Capas Rule.** O vermelho fecha o álbum (capa e contracapa) e mais nada.

## Typography

**Display Font:** Big Shoulders Display (com Archivo, sans-serif)
**Body Font:** Archivo (com system-ui, sans-serif)

**Character:** Big Shoulders é a letra impressa de uma caderneta desportiva: condensada, pesada, em maiúsculas, feita para números e nomes de equipa. Archivo é o texto de leitura, sólido e neutro, sempre com algarismos tabulares.

### Hierarchy
- **Display** (900, clamp(64px, 9vw, 6rem), 0.86): "CADERNETA" na capa a amarelo e "Falta-te um cromo?" na contracapa. Maiúsculas.
- **Headline** (900, clamp(56px, 6.5vw, 6rem), 0.86): nome da coleção na página da equipa. Maiúsculas.
- **Number** (900, 40–44px, 1): números reais da capa e das páginas de equipa (cromos, brilhantes, downloads), com legenda Archivo 600 de 13.5–14px por baixo.
- **Title** (900, 26px, 1): cabeçalho do cupão e título da legenda do cromo especial; no cromo, o nome usa a mesma voz a 1.32em do tamanho do cromo. Maiúsculas.
- **Body** (400, 17–20px, 1.5): frase da capa (máx. 34ch), descrição da coleção (18px, máx. 38ch), texto da contracapa. `text-wrap: pretty`.
- **Label** (800, 13px, 0.06em, maiúsculas): rótulos do cupão (Email, LinkedIn, GitHub). O selo de estatística, o número do cromo e o botão usam Big Shoulders 900.

O tamanho de letra dentro do cromo é relativo (`font-size` do cromo entre 12px e 17px, conforme o contexto), e tudo o que está lá dentro escala em `em`, para que o mesmo cromo funcione no leque, na ranhura e como cromo especial.

### Named Rules
**The Grito Condensado Rule.** Nomes, números, separadores e botões são Big Shoulders 800–900 em maiúsculas com entrelinha 0.86–1. Frases nunca são em Big Shoulders.

**The Números Tabulares Rule.** Todo o corpo usa `font-variant-numeric: tabular-nums`; os números são a prova e alinham-se.

## Layout

A página é a mesa: uma coluna centrada até 1480px, com margem fluida (clamp(10px, 2vw, 24px)) e um intervalo entre peças do álbum de clamp(18px, 3vw, 36px). A ordem é fixa: capa, uma dupla página por coleção, contracapa, rodapé.

- **Barra de separadores:** fixa no topo (sticky), separadores coloridos alinhados em baixo como abas de um dossier; o separador da coleção visível fica levantado.
- **Capa:** ocupa a altura do ecrã menos a barra e a margem da mesa; duas colunas (texto 1fr, leque 1.05fr), padding clamp(28px, 5vw, 72px).
- **Dupla página:** duas colunas iguais com a dobra central sombreada (gradiente de 80px). À esquerda, a página da equipa: nome, descrição, números reais separados por um filete branco a 35%, e o cromo especial com legenda. À direita, a grelha de ranhuras: 3 colunas, 2 abaixo de 1100px, ou 2 colunas estreitas (máx. 470px) quando a coleção tem 4 ou menos cromos. Cada página tem o número de folha no canto inferior.
- **Contracapa:** duas colunas (0.9fr / 1.1fr), título e frase à esquerda, cupão à direita.

**Responsivo:** pontos de quebra a 1100px e 820px. Abaixo de 820px a capa e a contracapa passam a uma coluna, o leque encolhe (cromos de 150px), a dupla empilha as páginas e perde a dobra, e as ranhuras passam a uma fila horizontal com scroll-snap (cada ranhura 62% da largura) com a dica "desliza" visível.

## Elevation & Depth

A profundidade é física e sempre descendente: cada objeto do álbum está pousado na mesa ou colado na página e projeta uma sombra macia com espalhamento negativo, como papel real. Não há elevação de interface; há objetos.

### Shadow Vocabulary
- **Álbum na mesa** (`box-shadow: 0 30px 60px -20px rgba(0,0,0,.6)`; na dupla `-24px` e `.65`): capa, contracapa e duplas páginas.
- **Autocolante** (`box-shadow: 0 1px 1px rgba(0,0,0,.18), 0 8px 18px -6px rgba(0,0,0,.42)`): faces do cromo.
- **Cupão** (`box-shadow: 0 20px 40px -16px rgba(0,0,0,.5)`): o cupão de contacto.
- **Botão** (`box-shadow: 0 10px 20px -8px rgba(0,0,0,.45)`, hover `0 14px 24px -8px rgba(0,0,0,.5)`).
- **Imagem impressa** (`box-shadow: 0 6px 14px -4px rgba(0,0,0,.45)`): capa ou ícone dentro da arte do cromo.
- **Ranhura** (`box-shadow: inset 0 0 0 1.5px rgba(255,255,255,.22)` sobre `rgba(0,0,0,.12)`): o rebaixo impresso onde o cromo cola.
- **Dobra** (gradiente vertical de 80px até `rgba(0,0,0,.32)` no centro): a lombada da dupla página.

### Named Rules
**The Sombra de Autocolante Rule.** Sombras são macias, deslocadas só para baixo e com espalhamento negativo. Nunca sombras duras deslocadas, nunca brilho colorido.

**The Trama Impressa Rule.** As superfícies coloridas do álbum (capa, contracapa, duplas páginas, arte dos cromos) levam a trama de meio-tom: pontos brancos a 11% numa grelha de 8px. O papel branco nunca leva trama.

## Shapes

Cantos arredondados em toda a parte, crescendo com o tamanho do objeto: selos de 5px, arte e links de 6px, separadores de 9px (só em cima), botão de 10px, cromo de 12px (`--raio`), cupão de 14px, dupla de 16px, capa e contracapa de 18px. O cromo é sempre 5:7. Os cromos colados têm uma ligeira rotação determinística de -1.5° a +1.5° (derivada do número), como se tivessem sido colados à mão; os do leque da capa abrem em leque até ±14°.

O tracejado é material nativo deste mundo: ranhura "por colar" (2.5px tracejado branco a 60%), contorno do cupão (2.5px tracejado a 75%, afastado 10px) e separadores entre linhas do cupão.

## Components

### Cromo
Peça central do sistema: uma carta 5:7 de papel branco com moldura de 7px e cantos de 12px, sombra de autocolante.
- **Frente:** arte na cor da coleção com trama (capa do projeto, ícone real do mod em pixel art, desenho SVG em traço branco, ou monograma Big Shoulders); selo branco com o número (#07) no canto superior esquerdo; selo amarelo com uma única estatística real (downloads, "ao vivo", loader ou tecnologia) no canto superior direito; rodapé com nome em maiúsculas e tipo em Tinta Clara.
- **Verso:** cabeçalho na cor da coleção com número e nome; descrição em até 4 linhas; ficha (Estado, Tecnologia, Downloads) separada por filete; links em pastilhas da cor da coleção que passam a amarelo no hover; botão circular de voltar.
- **Virar:** toda a frente é um botão; clicar roda o cromo 180° em Y (0.7s, `--ease`), o foco passa para o primeiro link do verso, e Escape vira de volta. Em hover o cromo levanta 3px e roda -0.6°.

### Brilhante
Variante do cromo para projetos em destaque: a moldura é um gradiente holográfico pastel (rosa, amarelo, verde, azul, lilás) e um reflexo branco diagonal segue a posição do rato (`--mx`, `--my`) em ponteiros finos. Sem rato ou com movimento reduzido fica estático.

### Por Colar
Variante para projetos em desenvolvimento: ranhura vazia com contorno tracejado branco, número grande, nome e "por colar · em desenvolvimento". Sem sombra, sem arte, sem rotação.

### Dupla Página
Uma por coleção, com a cor da coleção e trama, cantos de 16px, dobra central sombreada e número de folha em cada página. A página da equipa leva sempre o cromo especial com legenda (título, frase e até três funcionalidades com marcador amarelo).

### Navegação (Separadores)
- **Estilo:** marca (avatar com moldura branca + "RIBEIROMD" em Big Shoulders 900 24px), depois separadores da cor de cada coleção, Big Shoulders 800 17px maiúsculas, com contagem a 75%.
- **Estados:** em repouso descidos 4px; em hover ou quando a coleção está visível sobem para 0 (0.25s, `--ease`).
- **Idioma:** botão PT/EN com contorno cinzento de 1.5px que fica branco sólido no hover.
- **Telemóvel:** o nome da marca esconde-se e os separadores deslizam na horizontal.

### Botões
- **Forma:** cantos de 10px.
- **Primário:** fundo Amarelo Sol, texto Tinta, Big Shoulders 900 22px maiúsculas com 0.03em, seta SVG em traço.
- **Hover / Foco:** sobe 2px e a sombra cresce; foco com contorno amarelo de 3px afastado 3px.

### Cupão
Cupão de contacto em papel branco com contorno tracejado exterior: cabeçalho em Big Shoulders com contagem de cromos em falta, linhas separadas por tracejado, cada linha com rótulo, valor em Big Shoulders 800 e seta que avança 3px no hover; o fundo da linha passa a amarelo pálido (#fff3c4).

### Ícones
Sempre SVG inline em traço (`stroke="currentColor"`, 2.4–2.8, pontas redondas), a 1em ou 22px.

## Do's and Don'ts

### Do:
- **Do** pôr cada projeto num cromo 5:7 com número, arte, nome, tipo e uma única estatística real.
- **Do** passar a cor da coleção como `--c` e deixar o separador, a página, a arte, o verso e os links herdá-la.
- **Do** usar Amarelo Sol só para ação e destaque: botão, selo da estatística, foco, hover de links.
- **Do** usar sombras macias descendentes com espalhamento negativo (ex.: `0 8px 18px -6px rgba(0,0,0,.42)` no cromo).
- **Do** aplicar a trama de meio-tom (pontos a 11% em grelha de 8px) às superfícies coloridas do álbum.
- **Do** mostrar projetos em desenvolvimento como ranhura tracejada "por colar".
- **Do** respeitar `prefers-reduced-motion`: sem leque animado, sem reflexo a seguir o rato, foco imediato ao virar.

### Don't:
- **Don't** voltar ao hero com grelha de cartões escuros nem ao mapa de metro; ambos foram recusados.
- **Don't** usar o gradiente holográfico fora dos brilhantes.
- **Don't** usar sombras duras deslocadas ou brilhos coloridos.
- **Don't** pôr números inventados nos selos ou nas páginas de equipa; a estatística é real ou não aparece.
- **Don't** usar o vermelho da capa como cor de coleção ou de interface.
- **Don't** escrever frases em Big Shoulders nem nomes de cromo em Archivo.
- **Don't** usar emojis ou fontes de ícones; os ícones são SVG inline em traço.
