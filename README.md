# Calendar Engine

![HTML: arquivo único](https://img.shields.io/badge/HTML-arquivo%20%C3%BAnico-E34F26?style=flat-square&logo=html5&logoColor=white) ![Folha: A4](https://img.shields.io/badge/folha-A4-59636e?style=flat-square) ![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-59636e?style=flat-square)

Gerador de calendários para imprimir em A4, com imagens por mês, feriados e fases da lua, em um único arquivo HTML que abre no navegador.

<!-- cartoes: logotipo=docs/images/logo.svg; arquivo=calendar-engine.html; site=diogocarvalhoinfo.github.io/calendar-engine; cor=#0f766e -->
<a href="https://github.com/diogocarvalhoinfo/calendar-engine/releases/latest/download/calendar-engine.html"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/card-download-dark.svg"><img src="docs/images/card-download-light.svg" alt="Download do Calendar Engine: calendar-engine.html" width="300" height="78"></picture></a><br>
<a href="https://diogocarvalhoinfo.github.io/calendar-engine/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/card-site-dark.svg"><img src="docs/images/card-site-light.svg" alt="Abrir o site do Calendar Engine: diogocarvalhoinfo.github.io" width="300" height="78"></picture></a>

## Índice

1. [O que é](#1-o-que-é)
2. [Para quem é](#2-para-quem-é)
3. [Stack](#3-stack)
4. [Conceitos](#4-conceitos)
5. [Início rápido](#5-início-rápido)
6. [Usar o gerador](#6-usar-o-gerador)
7. [Exportar uma versão](#7-exportar-uma-versão)
8. [Privacidade](#8-privacidade)
9. [Limitações conhecidas](#9-limitações-conhecidas)
10. [Resolução de problemas](#10-resolução-de-problemas)
11. [Perguntas frequentes](#11-perguntas-frequentes)
12. [Requisitos](#12-requisitos)
13. [Estrutura de arquivos](#13-estrutura-de-arquivos)
14. [Arquitetura](#14-arquitetura)
15. [Licença](#15-licença)

## 1. O que é

<!-- imagem-anotada: url=http://127.0.0.1:8841/calendar-engine.html; saida=docs/images/overview.svg; navegador=chromium; preparo=calendar-engine-overview; colunas=topo -->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/overview-dark.svg"><img src="docs/images/overview.svg" alt="Primeira tela do Calendar Engine, com o painel de opções, a prévia das folhas A4 e o botão de imprimir anotados"></picture>

1. **Meses**: os meses do calendário, de qualquer ano, e as imagens do mês aberto. <!-- anotação: alvo=section.sec:has(#mCount) .sec-hdr; lado=esquerda; ponto=0,0.5 -->
2. **Imprimir**: abre a janela de impressão do navegador, onde também se salva em PDF. <!-- anotação: alvo=#btnPrint; lado=esquerda; ponto=0,0.5 -->
3. **Prévia**: as folhas A4 como saem no papel; um clique em um dia escreve nele. <!-- anotação: alvo=#stage .sheet; lado=direita; ponto=1,0.4 -->

O Calendar Engine é um arquivo HTML que monta calendários para imprimir em folhas A4: um por folha, ou dois, um em cima do outro ou lado a lado. Cada mês leva até 4 imagens, os feriados do Brasil ou de Portugal, as fases da lua e a estação do ano. Não precisa de instalação nem de servidor.

Funciona como uma gráfica que viaja em um arquivo: as escolhas ficam guardadas, e o "Exportar versão" grava um arquivo novo que já abre com elas.

<details>
<summary>Casos de uso</summary>

| Situação | Como o Calendar Engine ajuda |
|---|---|
| Calendário de parede com fotos da família | Uma imagem por mês, em mosaico, impressa em A4 |
| Calendário de mesa | Dois calendários por folha, para cortar ao meio |
| Datas da equipe ou da escola | Os feriados e um texto em cada dia marcado |
| Presente para alguém | Uma cópia exportada que a pessoa abre e imprime |

</details>

## 2. Para quem é

- **Quem monta o calendário:** escolhe os meses, as imagens, a folha e o estilo, e imprime ou salva em PDF.
- **Quem recebe uma cópia:** abre o arquivo exportado, que já vem com as escolhas de quem o montou.
- **Quem edita o código:** muda o `calendar-engine.html` seguindo as regras do `AGENTS.md`.

Veja também: [`AGENTS.md`](AGENTS.md).

## 3. Stack

HTML, CSS e JavaScript em um único arquivo, o `calendar-engine.html`, sem bibliotecas. As letras do calendário vêm do Google Fonts. Não há manifesto nem gerenciador de pacotes: o próprio arquivo é a aplicação.

## 4. Conceitos

- **Motor:** o arquivo `calendar-engine.html`, de onde saem todas as cópias.
- **Cópia exportada:** o arquivo que o "Exportar versão" grava. É o Motor com as escolhas de quem o exportou, como uma fotografia do painel.
- **Bloco de imagem:** um dos 4 lugares de imagem de cada mês. O arranjo diz como os blocos dividem o espaço: mosaico, 4 blocos ou lado a lado.
- **Prévia:** as folhas A4 desenhadas na tela, no tamanho do papel, com o zoom da barra de cima.

## 5. Início rápido

1. Abra o `calendar-engine.html` com um clique duplo: ele abre no navegador.
2. Em **Imagens**, clique em "Adicionar imagens" e escolha as imagens, quantas quiser. Elas ficam soltas na bandeja.
3. Em **Meses**, clique nos meses do calendário, de qualquer ano. Um clique marca o mês, e outro o desmarca.
4. Arraste uma imagem da bandeja para o mês aberto, ou clique na imagem e depois no bloco. Um mês leva até 4 imagens.
5. Clique em **Imprimir**. Na janela de impressão, escolha o papel A4, as margens "Nenhuma", a escala de 100% e ligue os gráficos de segundo plano. Para ter o arquivo, escolha "Salvar como PDF".

As escolhas ficam guardadas no navegador, e o calendário abre como ficou.

## 6. Usar o gerador

O painel segue a ordem da tarefa, de cima para baixo: Imagens, Meses, Ajustes (Imagem, Folha e Estilo) e Imprimir.

### Imagens

- **A bandeja:** as imagens entram pelo "+" da bandeja, pelo Ctrl+V ou arrastadas do computador para o painel ou para a folha. Com 4 ou mais, a bandeja vira uma fileira que desliza, com o "+" no fim. A metade da quinta imagem mostra que há mais; as setas, o mouse ou o dedo mostram o resto.
- **Levar uma imagem a um mês:** arraste a imagem para um mês da grade, para um bloco do mês aberto ou para um mês da folha. Sem arrastar, clique na imagem e depois no mês ou no bloco; o Esc desfaz a escolha.
- **O ✓:** marca as imagens que já estão em algum mês. A mesma imagem pode ir para mais de um mês. O ✕ remove a imagem da bandeja; os meses que a usam continuam com ela.

### Meses

- **A grade:** os 12 meses do ano. Um clique marca o mês, com um check no canto, e outro o desmarca. O mês aberto tem um contorno; para abrir outro, use as setas de baixo ou a folha na prévia.
- **Outros anos:** a seta do ano mostra quantos meses estão marcados nos outros anos.
- **O mês aberto:** as setas ao lado do nome passam para o mês anterior ou o seguinte do calendário.
- **Os blocos:** os 4 blocos do mês. Um clique escolhe o bloco, o ✕ remove a imagem, e o arrasto muda a ordem, com as outras miniaturas deslizando para o lugar, como no Capture Engine. Pelo dedo, o arrasto começa com um toque longo; pelo teclado, o Alt + setas.
- **Na folha:** com o mouse sobre uma imagem aparecem o "×" e o zoom (lupa −, porcentagem e lupa +; um clique na porcentagem volta a 100%). O clique direito abre um menu com zoom, imagem inteira, trocar e remover. No telefone, os controles aparecem na imagem tocada. Um arrasto curto muda o enquadramento. Puxada além da borda, a imagem flutua: no mesmo mês, muda de ordem; em outro mês, troca a imagem de baixo ou entra junto, até 4.

O botão **Imagem**, em Ajustes, abre a vista das imagens. Ela tem a arrumação (mosaico, 4 blocos ou lado a lado), a altura da faixa e a mesma imagem em todos os meses. Para a imagem escolhida, tem o encaixe e o zoom.

<details>
<summary>Folha, Estilo, dias, prévia e barra do topo</summary>

### Folha

O botão **Folha**, em Ajustes, abre a vista da folha:

- **Folha A4:** retrato, paisagem, 2 empilhados (um em cima do outro) ou 2 lado a lado. Com dois por folha, os meses seguidos ou o mesmo mês repetido, e a linha de corte entre os dois. A margem é de 6, 10 ou 15 mm; uma impressora a jato de tinta corta perto da borda, e com 15 mm nada se perde.
- **Calendário:** o dia em que a semana começa, os feriados do Brasil ou de Portugal, as fases da lua e as estações do ano.
- **Feriados personalizados:** a linha "Feriados personalizados", embaixo dos feriados do país, mostra quantos há e abre uma lista com um feriado por linha, no formato `dia/mês/ano - nome`. Sem o ano, o feriado se repete todo ano: `13/06 - Santo António`. Uma linha com erro aparece embaixo, com o número dela. Um feriado da lista aparece como os nacionais e, no mesmo dia, o nome dele vale.

### Estilo

O botão **Estilo**, em Ajustes, abre a vista do estilo:

- **Título:** as letras Manuscrito, Clássico ou Simples, o título abaixo ou sobre a imagem e o tamanho (P, M ou G). Com o título sobre a imagem, vale também o clarear sob o título.
- **Cores:** a cor do título e o fundo dos feriados, nas cores dos Engines. O último círculo abre "Outra cor", com o quadro de tons, a barra de cores e o código HEX.
- **Dias:** os dias da semana com borda ou fundo, as linhas da grade, os números ao centro e os domingos e feriados em vermelho.

Uma opção que não se aplica fica apagada no lugar, em vez de sumir, para nada mudar de posição.

### Dias

Um clique em um dia da prévia abre uma janela para escrever um texto curto e pintar o fundo do dia. Os feriados já vêm escritos, e o texto deles pode mudar.

### A prévia

A prévia mostra as folhas como saem no papel. Mudar uma opção não muda a rolagem: o mês que estava à vista continua no lugar. No ajuste à janela, cada folha ocupa a altura do painel, e cada giro do mouse passa uma folha.

### Barra do topo

- **Restaurar padrão:** volta às escolhas de fábrica, ou às da cópia exportada, e remove as imagens e as anotações.
- **Tema:** o tema claro ou escuro da tela. A folha fica branca nos dois.

</details>

## 7. Exportar uma versão

O "Exportar versão" fica no modo administrador. São 6 cliques no logo em até 3 segundos para mostrar o botão verde no alto, ao lado do tema. Com 3 cliques em 1 segundo, ele some. O botão grava um arquivo como `CALENDAR-ENGINE-21h11m-19-dez-2026.html`, com a hora e a data, como nos outros Engines. Ele é igual ao Motor, com as escolhas da tela: as opções, as anotações dos dias e as imagens de cada mês e bloco. Quem abre a cópia vê o calendário como ficou, e o "Restaurar padrão" dela volta a essas escolhas.

Cada cópia guarda as suas mudanças à parte, mesmo no mesmo navegador: duas cópias abertas não mudam uma a outra. Uma cópia também exporta, e a cópia dela mantém a configuração.

> [!NOTE]
> **As imagens vão dentro do arquivo.**
> Uma cópia com muitas imagens fica maior. As imagens grandes já entram reduzidas, com até 2400 pixels no lado maior.

## 8. Privacidade

- **O que vai para a rede:** ao abrir, o pedido das letras ao Google Fonts (`fonts.googleapis.com` e `fonts.gstatic.com`). Mais nada: as imagens não saem do computador, e não há telemetria.
- **O que fica gravado:** as opções, as anotações e as imagens, no armazenamento local do navegador; cada cópia exportada guarda as suas à parte. O tema escolhido também fica gravado.

As imagens de uma cópia exportada ficam dentro do arquivo: quem recebe a cópia recebe as imagens.

Veja também: [`AGENTS.md`](AGENTS.md), seção "Armazenamento do navegador".

## 9. Limitações conhecidas

| Limitação | Detalhe |
|---|---|
| Letras sem internet | Sem internet, a folha usa as letras do sistema, e o título muda de aparência. |
| Borda da impressora | Algumas impressoras não imprimem perto da borda; use a margem de 15 mm. |
| Armazenamento do navegador | O navegador guarda poucos megabytes por página. Com muitas imagens grandes, uma mudança nova pode não ficar gravada. |
| Feriados nacionais | Só os do Brasil e de Portugal, sem os estaduais e os municipais. |

<details>
<summary>Outras limitações</summary>

| Limitação | Detalhe |
|---|---|
| Firefox antes da 126 | Em telas largas, a interface não cresce com a tela. |
| Um idioma | A interface é em português neutro. |
| Leitores de tela | Não foram testados. |

</details>

## 10. Resolução de problemas

| Sintoma | Causa | Solução |
|---|---|---|
| A linha da esquerda ou o J de janeiro somem no papel | A impressora não imprime perto da borda | Use a margem de 15 mm. |
| A folha sai sem as cores | Os gráficos de segundo plano estão desligados | Ligue "Gráficos de segundo plano" na janela de impressão. |
| A folha sai pequena ou em duas páginas | A escala ou o papel não estão certos | Escolha A4, margens "Nenhuma" e escala de 100%. |
| O título está com outra letra | Sem internet, o Google Fonts não carregou | Abra o arquivo com internet. |
| Uma imagem nova some ao recarregar | O armazenamento do navegador encheu | Tire imagens que não usa, ou use imagens menores. |

<details>
<summary>Como confirmar a causa</summary>

- **As letras:** abra as ferramentas do navegador (F12), na aba Rede, e procure os pedidos ao `fonts.gstatic.com`.
- **O armazenamento:** na aba Console, um `QuotaExceededError` indica o armazenamento cheio.

</details>

## 11. Perguntas frequentes

**Posso abrir duas cópias exportadas ao mesmo tempo?**
Sim. Cada uma guarda as suas escolhas à parte, e uma não muda a outra.

**A cópia exportada funciona em outro computador?**
Sim. As imagens e as escolhas vão dentro do arquivo.

**Como volto ao calendário de fábrica em uma cópia?**
O "Restaurar padrão" de uma cópia volta às escolhas com que ela foi exportada. Para o de fábrica, abra o Motor.

## 12. Requisitos

**Versão:** 1.6.0. As mudanças de cada versão estão no [CHANGELOG.md](CHANGELOG.md).

- **Navegadores:** Chrome, Edge e Firefox 126 ou mais novo, no computador.
- **Sistemas:** Windows, macOS e Linux, com um desses navegadores.
- **Instalação:** nenhuma. A internet só é usada para as letras do calendário.
- **Impressão:** papel A4.

## 13. Estrutura de arquivos

```text
calendar-engine/
├── calendar-engine.html   ← o Motor: a aplicação inteira
├── index.html             ← entrada do GitHub Pages; abre o Motor
├── README.md              ← este guia
├── AGENTS.md              ← regras para quem edita o projeto
├── CHANGELOG.md           ← as versões, da mais nova à mais antiga
├── design-tokens.md       ← os tokens visuais e os do Quine
├── .gitattributes         ← fim de linha LF em qualquer computador
├── .gitignore             ← pastas locais das ferramentas de IA
├── docs/images/           ← o logo e as imagens deste README
└── LICENSE                ← licença MIT
```

## 14. Arquitetura

Esta seção é para quem edita o código.

### O arquivo único

```text
calendar-engine.html
│
├── <head>
│   ├── <meta> da CSP     → o que a página pode carregar
│   ├── kit do aplicativo → favicon, ícones e manifest embutidos
│   └── <style>           → tokens, temas, moldura, painel e folha A4
│
├── <body>
│   ├── tema              → liga o tema escuro antes da primeira pintura
│   ├── Barra do topo     → logo, nome, restaurar e tema
│   ├── Painel            → Imagens, Meses, Ajustes e Imprimir
│   ├── Prévia            → as folhas A4
│   ├── Rodapé            → o texto do rodapé
│   └── Janela do dia     → o texto e o fundo de um dia
│
└── IIFE principal
    │
    ├── TOKEN_*           → a configuração que o export grava
    ├── PRISTINE_HTML     → o próprio arquivo, tirado ao abrir
    ├── DEFAULTS e SK()   → as escolhas e as chaves do armazenamento
    ├── Feriados e lua    → as datas calculadas de cada ano
    ├── render()          → as folhas e os meses
    ├── Imagens           → os blocos, o arrasto e o enquadramento
    └── exportVersion()   → grava a cópia com as escolhas
```

### Componentes

<!-- diagrama: forma=componentes; saida=docs/images/architecture-components.svg; cor=#0f766e
grade: Gravam no navegador
  Meses | meses e imagens
  Folha | formato e feriados
  Estilo | letras e cores
  Dias | anotações
destino: localStorage | com o prefixo da cópia | ícone=database
cadeia: Escolhas
  Painel | coluna e dias | ícone=settings
  `DEFAULTS` | de fábrica
  `TOKEN_*` | da cópia
fila: Saída
  Imprimir | PDF ou papel | ícone=file
  Exportar | cópia do arquivo | ícone=save
  Quine | autocópia | ícone=copy-plus
liga: TOKEN_* -> Quine
-->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-components-dark.svg"><img src="docs/images/architecture-components.svg" alt="Componentes: as abas e os dias gravam no armazenamento do navegador; o TOKEN_CONFIG guarda as escolhas de uma cópia exportada."></picture>

### Fluxo do export

<!-- diagrama: forma=fluxo; saida=docs/images/architecture-export.svg; cor=#0f766e
passo: Exportar | clique do admin | ícone=upload
passo: `pristinePromise` | ao abrir o arquivo
decisão: `fetch` | lê o próprio arquivo?
  sim: HTML original | igual ao arquivo
  não (file://): `outerHTML` | antes dos scripts | tracejado
passo: `TOKEN_CONFIG` | grava as escolhas
passo: `TOKEN_STORE` | armazenamento próprio
fim: Download | `calendar-engine.html` | ícone=download
-->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-export-dark.svg"><img src="docs/images/architecture-export.svg" alt="Fluxo do export: lê o próprio arquivo, grava as escolhas no TOKEN_CONFIG e um armazenamento próprio no TOKEN_STORE."></picture>

Veja também: [`AGENTS.md`](AGENTS.md), seções "Regras" e "Fechar uma versão".

## 15. Licença

© 2026 Calendar Engine · [Diogo Carvalho](https://diogocarvalhoinfo.com) · [GitHub](https://github.com/diogocarvalhoinfo)

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para os termos completos.

A imagem de exemplo foi gerada com o Gemini, inspirada em *A ponte de Six* (1645), gravura de Rembrandt van Rijn em domínio público.
