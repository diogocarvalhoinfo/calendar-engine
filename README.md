# Calendar Engine

![HTML: arquivo único](https://img.shields.io/badge/HTML-arquivo%20%C3%BAnico-E34F26?style=flat-square&logo=html5&logoColor=white) ![Folha: A4](https://img.shields.io/badge/folha-A4-59636e?style=flat-square) ![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-59636e?style=flat-square)

Gerador de calendários para imprimir em A4, com imagens por mês, feriados e fases da lua, em um único arquivo HTML que abre no navegador.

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

<!-- imagem-anotada: url=http://127.0.0.1:8841/calendar-engine.html; saida=docs/images/overview.svg; navegador=chromium -->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/overview-dark.svg"><img src="docs/images/overview.svg" alt="Primeira tela do Calendar Engine, com o painel de opções, a prévia das folhas A4 e o botão de imprimir anotados"></picture>

1. **Opções**: as abas Folha, Imagem e Estilo mudam o calendário. <!-- anotação: alvo=.sb-tabs; lado=esquerda; ponto=0,0.5 -->
2. **Imprimir ou salvar PDF**: abre a janela de impressão do navegador. <!-- anotação: alvo=#btnPrint; lado=esquerda; ponto=0,0.5 -->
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

- **Quem monta o calendário:** escolhe as folhas, as imagens e o estilo, e imprime ou salva em PDF.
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
2. Na aba Folha, escolha o formato, o mês inicial, o ano e quantos meses.
3. Na aba Imagem, clique em "Adicionar imagem" ou cole uma imagem com o Ctrl+V.
4. Clique em "Imprimir ou salvar PDF".
5. Na janela de impressão, escolha o papel A4, as margens "Nenhuma", a escala de 100% e ligue os gráficos de segundo plano.

As escolhas ficam guardadas no navegador, e o calendário abre como ficou.

## 6. Usar o gerador

### Folha

- **Formato:** retrato, paisagem, 2 por folha (um em cima do outro) ou 2 lado a lado.
- **Na mesma folha:** com dois por folha, meses seguidos ou o mesmo mês repetido, e a linha de corte entre os dois.
- **Margem:** 6, 10 ou 15 mm. Uma impressora a jato de tinta corta perto da borda; com 15 mm, nada se perde.
- **Período:** o mês inicial, o ano, quantos meses (de 1 a 12), o dia em que a semana começa e os feriados nacionais. "Hoje" volta ao mês atual.
- **Astronomia:** as fases da lua e as estações do ano, no pé de cada mês.

### Imagem

- **Igual em todos ou uma por mês:** com uma por mês, o seletor "Mês" escolhe o mês que as miniaturas mostram.
- **Miniaturas:** os 4 blocos do mês. Um clique escolhe o bloco, o ✕ tira a imagem, e o arrasto muda a ordem: as outras miniaturas deslizam para o lugar, como no Capture Engine. Pelo dedo, o arrasto começa com um toque longo; pelo teclado, o Alt + setas.
- **Adicionar imagem:** o botão, o Ctrl+V ou uma imagem arrastada para a prévia.
- **Arranjo, altura e zoom:** o mosaico, os 4 blocos ou lado a lado, a altura da faixa das imagens e o zoom. Na prévia, o arrasto dentro de uma imagem muda o enquadramento.

### Estilo

- **Letras do título:** Floral, Clássico, Simples, Manuscrito ou Geométrico, com o título abaixo ou sobre a imagem e o tamanho.
- **Cores:** a cor do título e o fundo dos feriados.
- **Dias:** os dias da semana com borda ou fundo, as linhas da grade, os números centralizados e os domingos e feriados em vermelho.

### Dias

Um clique em um dia da prévia abre uma janela para escrever um texto curto e pintar o fundo do dia. Os feriados já vêm escritos, e o texto deles pode mudar.

### Barra do topo

- **Restaurar padrão:** volta às escolhas de fábrica, ou às da cópia exportada, e tira as imagens e as anotações.
- **Tema:** o tema claro ou escuro da tela. A folha fica branca nos dois.

## 7. Exportar uma versão

O "Exportar versão" fica no modo administrador. São 6 cliques no logo em até 3 segundos para mostrar o botão verde no alto, ao lado do tema. Com 3 cliques em 1 segundo, ele some. O botão grava um arquivo `calendar-engine-AAAA-MM-DD.html`, igual ao Motor, com as escolhas da tela: as opções, as anotações dos dias e as imagens de cada mês e bloco. Quem abre a cópia vê o calendário como ficou, e o "Restaurar padrão" dela volta a essas escolhas.

Cada cópia guarda as suas mudanças à parte, mesmo no mesmo navegador: duas cópias abertas não mudam uma a outra. Uma cópia também exporta, e a cópia dela mantém a configuração.

> [!NOTE]
> **As imagens vão dentro do arquivo.**
> Uma cópia com muitas fotos fica maior. As imagens grandes já entram reduzidas, com até 2400 pixels no lado maior.

## 8. Privacidade

- **O que vai para a rede:** ao abrir, o pedido das letras ao Google Fonts (`fonts.googleapis.com` e `fonts.gstatic.com`). Mais nada: as imagens não saem do computador, e não há telemetria.
- **O que fica gravado:** as opções, as anotações e as imagens, no armazenamento local do navegador; cada cópia exportada guarda as suas à parte. O tema escolhido também fica gravado.

As imagens de uma cópia exportada ficam dentro do arquivo: quem recebe a cópia recebe as fotos.

Veja também: [`AGENTS.md`](AGENTS.md), seção "Armazenamento do navegador".

## 9. Limitações conhecidas

| Limitação | Detalhe |
|---|---|
| Letras sem internet | Sem internet, a folha usa as letras do sistema, e o título muda de aparência. |
| Borda da impressora | Algumas impressoras não imprimem perto da borda; use a margem de 15 mm. |
| Armazenamento do navegador | O navegador guarda poucos megabytes por página. Com muitas fotos grandes, uma mudança nova pode não ficar gravada. |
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

**Versão:** ainda sem versão fechada. As mudanças estão no [CHANGELOG.md](CHANGELOG.md).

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
│   ├── Painel            → abas Folha, Imagem e Estilo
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

<!-- diagrama: forma=componentes; saida=docs/images/architecture-components.svg; cor=#e86b2e
grade: Gravam no navegador
  Folha | formato e período
  Imagem | blocos de cada mês
  Estilo | letras e cores
  Dias | anotações
destino: localStorage | com o prefixo da cópia | ícone=database
cadeia: Escolhas
  Painel | abas e dias | ícone=settings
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

<!-- diagrama: forma=fluxo; saida=docs/images/architecture-export.svg; cor=#e86b2e
passo: Logo | 6 cliques | ícone=lock-open
passo: Exportar | botão verde | ícone=save
passo: `pristinePromise` | tirado ao abrir
decisão: `fetch` | lê o próprio arquivo?
  sim (http): HTML original | igual ao arquivo
  não (file://): `outerHTML` | antes dos scripts | tracejado
passo: `TOKEN_CONFIG` | grava as escolhas
passo: `TOKEN_STORE` | armazenamento próprio
fim: Download | calendar-engine e a data | ícone=download
-->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-export-dark.svg"><img src="docs/images/architecture-export.svg" alt="Fluxo do export: lê o próprio arquivo, grava as escolhas no TOKEN_CONFIG e um armazenamento próprio no TOKEN_STORE."></picture>

Veja também: [`AGENTS.md`](AGENTS.md), seções "Regras" e "Fechar uma versão".

## 15. Licença

© 2026 Calendar Engine · [Diogo Carvalho](https://diogocarvalhoinfo.com) · [GitHub](https://github.com/diogocarvalhoinfo)

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para os termos completos.
