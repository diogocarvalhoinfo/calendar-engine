# Changelog

As versões do projeto, da mais nova para a mais antiga.

Cada entrada diz o que mudou, por que mudou e o impacto real.

## [Unreleased]

### Corrigido

- **O modo compacto liga só com 640 px de altura ou menos:** antes, ligava com 700 px. Em uma tela de 1920 × 1080 com o Windows a 125%, a barra de favoritos do navegador fazia a altura cair abaixo de 700 px. O logo encolhia e a interface ficava apertada, e só o zoom de 90% resolvia. Medido em 641 px: a página não rola e o logo fica com 48 px. A tela de 1280 × 633 continua no compacto.
- **O branco do logo é o `#e4e4e4` em todo lugar:** no tema escuro, o favicon, o cartão de Download e os ícones do app usam a cor do texto. A barra do topo já usava essa cor. É o mesmo branco do capture-engine e do Workpad Engine.
- **Logo do ícone da aba e do cartão de Download do mesmo tamanho do capture-engine:** o desenho ocupava 62% do quadro, e o do capture-engine ocupa 76%. Sobrepostos, os dois agora coincidem nas bordas. Dentro do app o logo já tinha o mesmo tamanho. (D-0032)
- **Ícone do app instalado com o logo atual:** o `apple-touch-icon` e os três ícones do manifest ainda tinham o desenho anterior à D-0032, com as argolas para fora. Por isso, a janela de instalação mostrava um logo diferente do da aba. Agora os quatro saem do mesmo SVG do favicon, no fundo e na posição do capture-engine: o desenho ocupa de 110 a 401 px no ícone de 512.
- **Diagrama "Fluxo do export" do README no padrão do capture-engine:** o diagrama tinha três passos antes da decisão e dava uma volta longa até o Download. Agora segue a ordem do "Fluxo do Quine": dois passos, a decisão na primeira linha e `calendar-engine.html` no Download, como o `capture-engine.html` e o `workpad-engine.html`.
- **Nome do arquivo exportado no padrão dos outros Engines:** era `calendar-engine-AAAA-MM-DD.html`. Agora é como `CALENDAR-ENGINE-21h11m-19-dez-2026.html`, com a hora, como o `CAPTURE-ENGINE-ADMIN-…` e o `WORKPAD-ENGINE-ADMIN-…`. Sem "ADMIN", porque o Calendar tem uma cópia só. Cada arquivo do mesmo dia guarda uma versão. (F-0009)

## [1.6.0] - 2026-12-19

As imagens passam de um mês para outro, o logo ficou com a altura dos outros Engines e a rolagem das folhas não trava mais.

Teste da versão 1.6.0, em 19 de dezembro de 2026, no Chromium, no Firefox e no WebKit, por `file://` e por `http`. A cópia e a cópia da cópia saem iguais ao Motor, fora os dois `TOKEN_*`, e abrem com a opção mudada antes de exportar. Arrastar da bandeja, da folha e das miniaturas do mês troca a imagem no centro. Parado meio segundo na borda ou fora das imagens, abre um bloco novo. Um mês cheio só aceita a troca. O "Girar imagem" do menu gira a imagem, um giro do mouse passa uma folha, e tudo continua depois de recarregar. O PDF tem páginas A4 em retrato e em paisagem: 12 com um mês por folha e 6 com dois. Nenhum erro na página.

### Adicionado

- **Arrastar uma imagem para outro mês:** puxada da folha até outro mês, a imagem muda de mês. Sobre uma imagem do outro mês, ela a substitui, e no resto do mês ela é adicionada, até 4 imagens. O lugar de destino aparece antes de soltar, como no capture-engine e no Workpad Engine. (D-0030)
- **Bloco novo ao parar:** da bandeja ou de outro mês, sobre uma imagem ela é trocada, com contorno e véu verde. Parada meio segundo na borda ou fora das imagens, o mês abre um bloco novo, e as imagens deslizam sem esticar. (D-0030)
- **Arrastar a miniatura do mês para outro mês:** as miniaturas de "Imagens do mês" também vão para outro mês da folha, com a mesma troca e o mesmo bloco novo. Dentro da fileira, elas continuam mudando a ordem. (D-0030)
- **Menu da imagem no padrão do capture-engine:** ícones, zoom em uma linha com − e +, e "Girar imagem", que gira 90° para a direita.

### Alterado

- **Arrastar das miniaturas com um padrão só:** na bandeja e nas miniaturas do mês, o lugar de onde a imagem saiu fica claro, com contorno verde. A cópia sob o mouse também tem o contorno verde. As duas usam as mesmas classes, então uma mudança vale para as duas. (D-0033)
- **Logo com a mesma altura dos outros Engines:** o calendário ficou quadrado, com as argolas por dentro e o traço mais forte. No app, no ícone da aba, nos cartões e na imagem do README. (D-0032)

### Corrigido

- **"×" da bandeja no canto:** com 4 imagens ou mais, a bandeja vira uma fileira que rola, e o "×" entrava na foto. Agora ele fica no canto, metade para fora, como nas miniaturas do mês.
- **A rolagem das folhas não trava mais:** a cada giro do mouse a folha travava até a rolagem parar. Agora a rolagem é livre, e ao parar a folha se encaixa na vista. Um giro curto já passa para a folha seguinte. (D-0031)
- **Sem zoom no toque duplo do telefone:** dois toques seguidos ampliavam a página, e no capture-engine isso não acontece. Agora a página não amplia nem com o toque duplo nem com a pinça, e a rolagem continua. (D-0029)
- **Área de clique maior no "×" e no zoom da imagem:** como no capture-engine, o "×" aceita o clique até 10 px em volta do desenho. As lupas do zoom têm 28 px de altura de clique, e o desenho não mudou.
- **Imagem do README:** a imagem de exemplo aparecia encolhida no canto do bloco. O gerador da imagem fixava o tamanho da imagem pelo tamanho na tela, e a prévia mostra a folha reduzida. O check dos meses aparecia como um quadrado verde no iPhone, e agora é desenhado como vetor.

## [1.5.0] - 2026-12-15

A imagem da folha ganhou zoom e um menu próprio, e os "×" ficaram iguais e só aparecem quando é preciso.

Teste da versão 1.5.0, em 15 de dezembro de 2026, no Chromium, no Firefox e no WebKit, por `file://` e por `http`. Os 6 cliques no logo mostram o "Exportar versão", e os 3 cliques o escondem. A cópia e a cópia da cópia saem iguais ao Motor, fora os dois `TOKEN_*`, e abrem com a opção mudada antes de exportar. O zoom, o menu do clique direito e o Shift + clique direito funcionam nos três navegadores, e no telefone os controles aparecem só na imagem tocada. O PDF tem páginas A4 em retrato e em paisagem: 12 com um mês por folha e 6 com dois. Nenhum erro na página.

### Adicionado

- **Zoom na própria imagem:** com o mouse sobre uma imagem da folha aparece o controle de zoom do capture-engine: lupa −, a porcentagem e lupa +. Um clique na porcentagem volta a 100%. No telefone, o controle aparece na imagem tocada. Antes, o zoom ficava só em Ajustes, longe da imagem. O "×" da imagem ficou vermelho, como o remover das miniaturas do capture-engine, com 20 px. (D-0027)
- **Menu do clique direito na imagem:** aumentar e diminuir o zoom, imagem inteira ou preencher o bloco, trocar a imagem e remover. (D-0027)

### Alterado

- **Clique direito como no capture-engine:** o menu do navegador só abre com Shift + clique direito, ou em um campo de digitar. No resto do app, o clique direito não abre nada, e sobre uma imagem da folha abre o menu da imagem. O Recarregar e o Voltar do menu do navegador fechavam o trabalho sem aviso. (D-0028)

### Corrigido

- **"×" das miniaturas só com o mouse em cima:** na bandeja, depois de um clique, o "×" de remover ficava à vista; nos blocos do mês, ele estava sempre à vista. Agora os dois aparecem só com o mouse sobre a imagem ou ao chegar nela pelo teclado. Na tela de toque, continuam à vista, como o "×" das imagens da folha.
- **"×" das imagens da folha no telefone:** o "×" ficava sempre à vista em todas as imagens. Agora aparece só na imagem tocada, e some ao tocar fora dela. Um "×" escondido não pode ser tocado, para não apagar uma imagem sem querer.
- **Um só "×" nas miniaturas:** o "×" dos blocos do mês era menor, ficava dentro da imagem e tinha um anel branco. Agora é igual ao da bandeja: uma bolinha escura no canto, metade para fora.

## [1.4.0] - 2026-12-15

A imagem de exemplo virou um desenho leve em linhas, o painel diz "Pronto", e o texto da tela não se seleciona mais ao arrastar no telefone.

Teste da versão 1.4.0, em 15 de dezembro de 2026, no Chromium, no Firefox e no WebKit, por `file://` e por `http`. Os 6 cliques no logo mostram o "Exportar versão", e os 3 cliques o escondem. A cópia e a cópia da cópia saem iguais ao Motor, fora os dois `TOKEN_*`, e abrem com a opção mudada antes de exportar. A imagem de exemplo carrega nos 12 meses nos três navegadores. O PDF tem páginas A4 em retrato e em paisagem: 12 com um mês por folha e 6 com dois. Nenhum erro na página.

### Alterado

- **Sem seleção de texto ao arrastar no telefone:** no iPhone, segurar uma imagem para arrastar selecionava o texto da tela. O texto da interface não se seleciona mais, e os campos de digitar continuam selecionáveis, como no capture-engine. (D-0024)
- **"Pronto" embaixo do Imprimir:** o aviso "12 meses ainda sem imagem" deu lugar a "Pronto", em verde, como no capture-engine. O calendário pode ser impresso a qualquer momento, e a contagem de meses só ocupava espaço. (D-0025)
- **Nova imagem de exemplo:** as flores coloridas deram lugar a um desenho em linhas finas cinza: uma ponte, duas pessoas e um barco à vela, inspirado em Rembrandt. A imagem é leve na folha e cabe em qualquer layout sem cortar a cena. O arquivo passou de 206 KB para 379 KB. (D-0026)

### Removido

- **"Folha 1 de 6" em cima das folhas:** a linha saiu também no telefone. A folha à vista fica só na barra da prévia: "Folha 2 de 6" no computador e o total de folhas no telefone.

## [1.3.0] - 2026-12-15

A prévia e o painel ficaram mais claros: a barra diz a folha à vista, as vistas cabem sem rolar no notebook, e a bandeja diz como adicionar imagens.

Teste da versão 1.3.0, em 15 de dezembro de 2026, no Chromium, no Firefox e no WebKit, por `file://` e por `http`. Os 6 cliques no logo mostram o "Exportar versão", e os 3 cliques o escondem. A cópia e a cópia da cópia saem iguais ao Motor, fora os dois `TOKEN_*`, e abrem com a opção mudada antes de exportar. O PDF tem páginas A4 em retrato e em paisagem: 12 com um mês por folha e 6 com dois. Nenhum erro na página.

### Alterado

- **"Adicionar imagens" na bandeja:** sem imagens, a bandeja mostra "+ Adicionar imagens" no meio do bloco, e o "+ Adicionar" verde do título saiu, porque repetia a mesma ação. Com 4 imagens ou mais, um "+" fica no fim da fileira.
- **Prévia mais limpa:** a bolinha verde da barra da prévia saiu, porque estava sempre verde e não informava nada. O "×" das imagens da folha só aparece com o mouse sobre a imagem; na tela de toque, continua à vista.
- **Vistas sem barra de rolagem:** no notebook, a Folha passava 11 px da altura e o Estilo, 147 px. As vistas Imagem, Folha e Estilo ficaram mais densas, e no Estilo, Tamanho e Posição voltaram a dividir a linha. A Posição fica à direita, logo acima de "Clarear sob o título", que depende dela. Agora as três cabem sem rolar. (D-0022)
- **Feriados personalizados em uma linha própria:** o link verde "Personalizados", espremido entre o rótulo e os botões, virou uma linha com o ícone, o nome e quantos feriados há. (D-0022)
- **Botão de ajustar à janela:** o ícone passa a ser uma folha com setas para cima e para baixo, como o "ajustar à página" do leitor de PDF do Chrome. As duas setas para fora pareciam tela cheia. O Ctrl+0 ajusta de novo.
- **Folha atual na barra:** a barra da prévia diz qual folha está à vista ("A4 · lado a lado · Folha 2 de 6") e muda ao rolar. A linha em cima de cada folha saiu, e a folha ganhou esse espaço. No telefone, cada folha mantém a linha dela.

## [1.2.0] - 2026-12-14

A prévia ficou maior: as folhas saem da caixa e vão até a base do painel.

Teste da versão 1.2.0, em 14 de dezembro de 2026, no Chromium, no Firefox e no WebKit, por `file://` e por `http`. Os 6 cliques no logo mostram o "Exportar versão", e os 3 cliques o escondem. A cópia e a cópia da cópia saem iguais ao Motor, fora os dois `TOKEN_*`, e abrem com a opção mudada antes de exportar. O PDF tem páginas A4 em retrato e em paisagem: 12 com um mês por folha e 6 com dois. Nenhum erro na página.

### Alterado

- **Prévia maior e sem caixa:** a barra de cima fica em uma caixa como o painel, e as folhas ficam soltas no fundo do app. A folha vai até a base do painel e, no notebook, passa de 65% para 70%. A folha seguinte não aparece mais embaixo, e cada giro do mouse passa uma folha. (D-0021)

## [1.1.0] - 2026-12-14

O painel ficou mais claro e no tamanho dos outros Engines. Os meses se marcam com um clique, e as opções das imagens têm uma vista própria. O espaço e o tamanho seguem regras fixas.

Teste da versão 1.1.0, em 14 de dezembro de 2026, no Chromium, no Firefox e no WebKit, por `file://` e por `http`. Os 6 cliques no logo mostram o "Exportar versão", e os 3 cliques o escondem. A cópia e a cópia da cópia saem iguais ao Motor, fora os dois `TOKEN_*`, e abrem com a opção mudada antes de exportar. O PDF tem páginas A4 em retrato e em paisagem: 12 com um mês por folha e 6 com dois. Nenhum erro na página.

### Alterado

- **Painel com regras fixas de espaço e tamanho:** os espaços seguem a grade de 8, e os controles do mesmo tipo têm a mesma altura. Os botões de opção ganharam um trilho, e a escolhida fica em destaque nele. As setas ficam dentro do painel, e a contagem dos outros anos virou "+11". (D-0020)
- **Imagens do mês e imagem escolhida:** o mês aberto aparece como "Imagens de Março 2026", com as setas à direita. A vista Imagem mostra a miniatura e o bloco que o encaixe e o zoom mudam. Sem nenhuma imagem, a bandeja é um bloco só, com um "+" no meio; da primeira imagem em diante, voltam os lugares separados, e a altura não muda.
- **Estilo e janela do dia:** Posição e Tamanho ficam em linhas próprias, e as cores têm o mesmo espaço entre si. A janela do dia fica alinhada à esquerda, com os botões juntos à direita.
- **Branco onde ele faz sentido:** com o título abaixo da imagem, a cor branca fica apagada, porque some no papel branco; ela vale com o título sobre a imagem. No fundo dos feriados, o "Sem fundo" passa a ser um círculo branco, a cor do papel, no lugar do círculo riscado.
- **Painel no tamanho dos outros Engines:** o painel não encolhe mais para caber na tela. No notebook ele ficava a 75%, com letras de 9 px, enquanto o Imprimir ficava grande. Agora tem 12 px, como o Capture Engine, e rola só em telas baixas. As opções das imagens foram para o botão **Imagem**, em Ajustes, e os ícones seguem a escala do Capture: 14 px no painel e 16 px no Imprimir. (D-0019, F-0018)
- **Meses mais claros:** um clique sempre marca ou desmarca o mês; antes, o mesmo clique marcava, abria ou tirava, conforme o estado. O mês marcado tem fundo verde-água e um check redondo no canto, e o mês aberto, um contorno. A seta do ano mostra quantos meses estão marcados em outros anos, e o último mês treme em vez de sair.

## [1.0.0] - 2026-12-14

Primeira versão. Um gerador de calendários para imprimir em A4, com uma ou duas folhas por página, imagens por mês e feriados, em um único arquivo HTML que abre no navegador.

O histórico de 6 a 11 de dezembro de 2026 foi reconstruído a partir das conversas no Antigravity, no Claude Code e no OpenCode, com a data de cada pedido. O nome, a estrutura e as regras dos Engines entraram em 12 de dezembro de 2026.

Teste no navegador (`AGENTS.md`, seção 5): o "Exportar versão" foi testado com o Playwright, por `file://`, no Chromium, no Firefox e no WebKit, e por `http` no Chromium. A cópia sai igual ao Motor, fora os dois `TOKEN_*`, abre com as opções, as anotações e as imagens, e uma cópia da cópia mantém a configuração. A moldura passa nas 10 telas da verificação do repositório de referência.

Auditoria de 12 de dezembro de 2026, contra o capture-engine e o Workpad Engine. Cobriu o stylelint do modelo, o `validate.sh`, os ícones e os tokens. Cobriu também a exportação, o histórico do git e a estrutura do repositório. Os 14 achados estão no `AGENTS.md`, em "Pendentes", menos o F-0008 e o F-0014, já corrigidos. O F-0008 reescreveu o histórico local com a identidade do projeto, sem mudar as datas nem o conteúdo de nenhum commit. Não medidos: o contraste, o teclado e os leitores de tela.

Teste da versão 1.0.0, em 14 de dezembro de 2026, no Chromium, no Firefox e no WebKit, por `file://` e por `http`. Os 6 cliques no logo mostram o "Exportar versão", e os 3 cliques o escondem. A cópia e a cópia da cópia saem iguais ao Motor, fora os dois `TOKEN_*`, e abrem com a opção mudada antes de exportar. O PDF tem páginas A4 em retrato e em paisagem: 12 com um mês por folha e 6 com dois. Nenhum erro na página.

### Adicionado

- **Cartões do README:** "Download" e "Abrir o site" no topo, como nos outros Engines.
- **Cor própria e ordem pela folha:** o teal passa a ser a cor principal do Calendar. Na folha, uma imagem puxada além da borda do bloco vai para outro bloco do mesmo mês. O arrasto na folha e o da bandeja seguem o padrão dos blocos do painel: a imagem flutua sob o cursor, e o destino aparece antes de soltar.
- **Bandeja em carrossel:** com mais de 4 imagens, uma fileira que desliza, com a metade da quinta imagem à vista e as setas sobre um degradê. As imagens da bandeja têm o tamanho dos blocos do mês.
- **Textos e espaços:** os textos e as dicas seguem o Capture Engine ("imagem", "Aplicar", "Restaurar", "Remover"), e o painel segue uma escala de espaços. Uma opção que não se aplica fica apagada no lugar, sem mudar a posição do resto.
- **Painel novo:** uma coluna na ordem da tarefa (Imagens, Meses, Ajustes, Imprimir). Traz a bandeja de imagens e os meses livres em qualquer ano. As vistas Folha e Estilo têm as cores dos Engines e a lista de feriados personalizados. A prévia não salta ao mudar uma opção. Configurações e cópias antigas abrem convertidas.
- **Calendário em A4:** retrato ou paisagem, com um ou dois calendários por folha. Com dois, os meses seguem ou o mesmo mês se repete, com a linha de corte. A margem é de 6, 10 ou 15 mm.
- **Meses:** qualquer conjunto de meses, de qualquer ano, com a semana a começar na segunda ou no domingo. Os feriados são os nacionais do Brasil ou de Portugal, mais uma lista de feriados personalizados.
- **Fases da lua e estações do ano** no pé de cada mês, com os ícones do Phosphor.
- **Imagens:** a mesma imagem em todos os meses ou uma por mês, com até 4 blocos em mosaico, 4 blocos ou lado a lado. A altura e o zoom mudam no painel, e o enquadramento, pelo arrasto. As miniaturas mudam de ordem pelo arrasto, com as outras deslizando como no Capture Engine, ou pelo teclado (Alt + setas).
- **Estilo:** três conjuntos de letras, o título abaixo ou sobre a imagem e as cores do título e do fundo dos feriados. Os dias da semana levam borda ou fundo, e há as linhas da grade, os números centralizados e os domingos e feriados em vermelho.
- **Anotações nos dias:** um clique no dia escreve um texto e pinta o fundo.
- **Imprimir:** a folha sai no tamanho exato do A4, com a moldura e as cores, na impressora ou em PDF.
- **Exportar versão:** grava uma cópia do arquivo que abre com as configurações, as anotações e as imagens da tela. Cada cópia guarda as suas escolhas à parte. O botão fica no modo administrador, aberto por 6 cliques no logo, como no Workpad Engine.
- **Restaurar padrão**, os temas claro e escuro e a moldura comum dos Engines, com o logo, o kit do aplicativo e o rodapé da família.
- **Página no GitHub Pages** (`index.html`), que abre o arquivo no navegador.

### Corrigido

- **Folha parada:** ao pôr uma imagem ou mudar uma opção, a folha encolhia 2% e só voltava com o F5. O tamanho agora é calculado sem contar as barras de rolagem.
- **Arrasto sem salto na folha:** a imagem arrastada já sai do tamanho do bloco, sem a miniatura de cantos arredondados que crescia ao soltar. Sobre outro bloco, ela toma o tamanho dele enquanto ainda está segura.
- **Imagem do README:** janeiro mostrava um bloco preto no lugar da imagem de exemplo. A captura agora usa uma cópia opaca da imagem.
- **Linha de corte no telefone:** a prévia encolhe a folha para cerca de 30%, e a linha tracejada sumia. Agora ela é desenhada em traços de 1,5 mm, com pelo menos 1 pixel na tela e por cima do calendário, e continua na impressão.
- **Auditoria de 14 de dezembro de 2026:** as setas do carrossel perderam a sombra do ícone, e o CSS caiu de 269 para 229 problemas no stylelint. A imagem anotada do README foi gerada de novo. Os achados abertos estão no `AGENTS.md`, em "Pendentes".
- **Textos da imagem do README:** as notas da esquerda começam no alto da imagem, e a linha delas dobra com cantos arredondados até o alvo.
- **Ano coerente com o mês:** nas letras Clássico e Simples, o ano passa a ter o mesmo tamanho e o mesmo peso do nome do mês.

### Removido

- **Datas no topo da prévia:** a linha de cima mostra só o formato e o número de folhas, como "A4 · lado a lado · 6 folhas".
- **O primeiro gerador** (`gerador-calendario.html`), que ficou no histórico do git. O projeto tem só o arquivo principal, como os outros Engines. (F-0014)
