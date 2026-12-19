# Regras para agentes

Regras para quem edita este projeto, pessoa ou IA, com a decisão de cada uma.

Toda mudança no `calendar-engine.html` mantém o Quine e a moldura dos Engines e passa no `bash ../referencia/projetos/calendar-engine/validate.sh .`, com 0 FAIL, antes do commit.

## 1. Donos dos fatos

| Fato | Dono |
|---|---|
| A versão do produto | o topo do [`CHANGELOG.md`](CHANGELOG.md) |
| O uso, o comportamento visível e as limitações | o [`README.md`](README.md) |
| A árvore de arquivos e a arquitetura | o README, seções "Estrutura de arquivos" e "Arquitetura" |
| Os valores visuais e os `TOKEN_*` | o `calendar-engine.html`; o [`design-tokens.md`](design-tokens.md) é uma cópia gerada dele |
| As verificações antes do commit | o `projetos/calendar-engine/validate.sh` do repositório de referência |
| A moldura comum dos Engines (barra do topo, área central e rodapé) | o `modelos/moldura/` do repositório de referência (referência D-0082) |
| O ícone de cada conceito | o `icones.md` do repositório de referência |
| O armazenamento do navegador, as regras, as decisões e os pendentes | este arquivo |

**Quem lê o README:** quem usa o gerador e quem distribui uma cópia configurada. Por isso, o README segue a regra do texto para quem usa: a palavra em português vem primeiro.

## 2. O que muda junto

- **Um token CSS novo ou com outro valor:** a tabela do `design-tokens.md`, gerada de novo a partir do `:root` e do `html.dark`.
- **Uma opção nova no painel:** a chave no `DEFAULTS`, a leitura no `syncControls()`, a linha do README em "Usar o gerador" e, se muda a folha impressa, o teste no navegador.
- **Uma chave nova do armazenamento:** o `SK()` em volta do nome, a tabela da seção 4 e o "Restaurar padrão", se ela guarda uma escolha.
- **Uma parte nova do código:** a árvore e os diagramas da arquitetura do README, gerados pelo `diagramas.py`.
- **Uma tela que muda:** a imagem anotada do README, gerada de novo pelo `gerar.py`.
- **A moldura:** o modelo do repositório de referência primeiro, e depois os três Engines (referência D-0082).
- **A versão:** os lugares da seção 5, "Fechar uma versão".

## 3. Regras

### Arquivo único

- Escreva todo o JavaScript, o CSS e os ícones dentro do `calendar-engine.html`, sem script de fora. As letras do calendário vêm do Google Fonts, a única exceção, e a CSP só libera esses dois endereços (P-0001). (D-0003)
- Não use `eval()`, `new Function()` nem `document.write()`. (D-0003)
- Edite em trechos, sem reescrever o arquivo inteiro, em UTF-8 sem BOM e sem formatador automático. (D-0003)
- Mantenha o arquivo na forma em que o navegador o serializa: as tags do SVG fechadas por extenso (`<path …></path>`), o `&amp;` nas URLs e os atributos sem valor escritos com `=""`. É o que faz a cópia exportada por `file://` sair igual ao Motor. (D-0004)
- Não guarde no repositório uma cópia exportada, nem a edite à mão. (D-0004)

### Quine

- Declare o `TOKEN_STORE` e o `TOKEN_CONFIG` em uma linha cada, como `const TOKEN_X = '';`, com aspas simples: a regex do `exportVersion()` casa só essa forma. (D-0004)
- Escreva o nome do token partido nas regex e nos textos do `exportVersion()` (`'const TOKEN_' + 'CONFIG = …'`). Inteiro, uma busca pelo token casa com o próprio código. (D-0004)
- Passe o valor por uma arrow function no segundo argumento do `replace()` (`() => valor`), e nunca como texto. Um `$&` no valor vira outra coisa. (D-0004)
- Trabalhe sempre em uma cópia do `PRISTINE_HTML`, e nunca o mude. (D-0004)
- Guarde a configuração no `TOKEN_CONFIG` em JSON codificado em Base64, e o padrão gerado no `GENERIC_SRC` como o marcador `{ g: 1 }`, para a cópia não repetir os bytes da imagem de exemplo. (D-0004)
- Teste o Quine pelos dois caminhos: por `http`, o arquivo é lido de novo; por `file://`, sai do `outerHTML` tirado antes de qualquer script mudar a página. Ao registrar um teste, diga o protocolo. (D-0004)

### Armazenamento

- Passe toda chave do `localStorage` pelo `SK()`, que põe o prefixo do `TOKEN_STORE` da cópia. Só o tema (`cal_ui_theme`) fica sem prefixo, porque vale para todas as cópias do computador. (D-0004)
- Uma migração de uma vez só (as chaves `cal_*_v14` a `cal_*_v17`) não corre em uma cópia exportada (`BAKED`), para não mudar o mês e o arranjo com que ela foi gravada. (D-0004)

### Código

- Mantenha o script principal na IIFE, com `'use strict'`. (D-0003)
- Ponha um dado do usuário no DOM só pelo `textContent`. O `innerHTML` fica para os ícones SVG escritos no próprio código. (D-0003)
- As imagens entram como `data:` e passam pelo `<canvas>` quando são grandes; o arquivo não guarda endereços de fora. (D-0003)

### CSS e tema

- Use um token em cada cor, raio, sombra, camada e duração, com os nomes do `regras/visual.md` do repositório de referência. (D-0002)
- Escreva os tamanhos de fonte, os espaços e os cortes do layout em `rem`, pelos tokens `--text-*` e `calc(var(--spacing) * n)`. (D-0002)
- Ligue o tema escuro pela classe `dark` no `<html>`. O bloco `html.dark` só redefine tokens, e a folha fica branca nos dois temas. (D-0002)
- Mantenha a moldura do modelo do repositório de referência: a barra do topo, a área central, o rodapé, o zoom das telas largas e o modo compacto até `43.75rem` de altura. O painel de opções pode apertar a partir de `56.25rem`, porque é conteúdo. (D-0001)
- Meça a folha em `mm` e as letras do calendário em unidades do contêiner (`cqw`, `cqh`), para a folha ficar igual na prévia e no papel. (D-0002)

### Kit do aplicativo e CSP

- Mantenha no `<head>` o kit do aplicativo da família. São o favicon SVG que segue o tema, o `apple-touch-icon` de 180 px e o manifest com os ícones de 192, 512 e 512 maskable. Entram também o `theme-color` `#000000` e a CSP em uma `<meta>`. (D-0001)
- O logo é o calendário de contorno com argolas e o ponto no gradiente, na caixa `64 64 384 384`, igual na barra do topo, nos ícones e no `docs/images/logo.svg`. (D-0005)

### Catálogo do repositório de referência

A opção de cada conceito da pasta `padroes/` do repositório de referência, a mesma do capture-engine (D-0001):

- Foco: opção B (padroes/foco.md). Um contorno de 2 px, afastado 2 px, sem outra linha.
- Botões: opção A (padroes/botoes-parados.md). Ao passar o mouse ou ao focar, só a cor muda.
- Cor escolhida: opção A (padroes/cor-escolhida.md). As cores da paleta ficam paradas, e a escolhida ganha um anel.
- Cor de sucesso: opção B (padroes/cor-de-sucesso.md). O green 600 (`#16a34a`) com o texto branco, no "Exportar versão" do modo administrador.
- Ícones: opção A (padroes/icones.md). Os ícones vêm do Lucide, pelo `icones.md`; o de imprimir é a exceção aberta no F-0006.

### Idioma

- **Documentação** (README, `AGENTS.md`, `CHANGELOG.md`, `design-tokens.md`, commits): português neutro, com a tabela de palavras do repositório de referência.
- **Interface:** português neutro, com o texto curto como um rótulo.
- **Código:** inglês nos comentários novos. Os comentários antigos em português ficam como estão.

### Versões e changelog

- Escreva o `CHANGELOG.md` no [Keep a Changelog 1.1.0](https://keepachangelog.com/pt-BR/1.1.0/), com as categorias em português. (D-0006)
- Numere as versões em SemVer. Major é quando uma cópia exportada deixa de abrir no formato novo: o `TOKEN_CONFIG`, as chaves do `DEFAULTS` ou o prefixo do armazenamento. Minor é uma funcionalidade nova, e patch, uma correção. (D-0006)

### Validação

- Execute `bash ../referencia/projetos/calendar-engine/validate.sh .` na pasta do projeto antes de cada commit; precisa dar 0 FAIL. Hoje ele confere o `.gitattributes` e a moldura dos Engines.
- Teste no navegador o que a mudança toca, com o Playwright ou à mão, nas telas de notebook da referência (1536 × 777 e 1280 × 633).
- Chame o repositório que guarda os modelos e os geradores de "repositório de referência", nos arquivos e nos commits.

## 4. Armazenamento do navegador

Tudo fica no `localStorage` do navegador. Em uma cópia exportada, as chaves levam o prefixo do `TOKEN_STORE` (`cal-<código>:`), menos o tema.

| Chave | Valor | Quem grava |
|---|---|---|
| `cal_state_v14` | as opções do painel, os meses (`AAAA-MM`), os feriados personalizados e as anotações dos dias, em JSON | cada mudança no painel ou em um dia |
| `cal_images_v4` | a bandeja de imagens e os blocos de cada mês, em JSON; uma imagem da bandeja fica como `{ t: id }`, e a imagem de exemplo como `{ g: 1 }` | cada mudança em uma imagem |
| `cal_start_v15`, `cal_cut_v14`, `cal_layout_v17` | `1`, quando a migração dessa versão já correu | a primeira abertura |
| `cal_ui_theme` | `dark` ou `light`, sem prefixo | o botão do tema. Sem a chave, vale o tema do sistema |

As chaves `cal_state_v13` e `cal_images_v3` são convertidas uma vez (mês, ano e quantidade viram a lista de meses). As chaves `cal_state_v4` a `cal_state_v12` são lidas uma vez, para trazer as anotações de versões antigas, e o "Restaurar padrão" as apaga.

## 5. Fechar uma versão

1. Troque `## [Unreleased]` por `## [X.Y.Z] - AAAA-MM-DD`.
2. Atualize a linha "Versão" do README.
3. Execute o `bash ../referencia/projetos/calendar-engine/validate.sh .`, que deve dar 0 FAIL.
4. Faça o teste no navegador da lista abaixo e escreva o resultado na entrada do changelog.
5. Faça o commit `docs(changelog): versão X.Y.Z`.
6. Crie a tag leve `vX.Y.Z` nesse commit, com CONFIRMO.
7. Faça o push e a release `vX.Y.Z` com o `calendar-engine.html` anexado, com CONFIRMO. Confira que o arquivo da release é igual ao da tag.

### Teste no navegador

- A folha impressa em PDF tem o tamanho do A4 e as cores, em retrato, em paisagem e com 2 por folha.
- Os 6 cliques no logo mostram o "Exportar versão", e os 3 cliques o escondem.
- O "Exportar versão" grava uma cópia que abre com as opções, as anotações e as imagens, por `file://` e por `http`, e uma cópia da cópia mantém a configuração.
- Duas cópias abertas no mesmo navegador não mudam uma a outra.
- O "Restaurar padrão" de uma cópia volta à configuração dela.
- Uma imagem da bandeja vai para um mês pelo arrasto e por dois cliques, e meses de anos diferentes entram no mesmo calendário.
- Mudar uma opção não muda a rolagem da prévia, e nenhuma opção some do painel.
- Uma configuração e uma cópia anteriores à D-0009 abrem convertidas.
- Com mais de 4 imagens, a bandeja vira carrossel, e o painel abaixo dela não desce.
- Na folha, um arrasto curto enquadra a imagem, e um arrasto além da borda a leva a outro bloco do mês.
- As miniaturas mudam de ordem pelo arrasto e pelo Alt + setas, e a ordem fica ao recarregar. No arrasto, a miniatura segue o ponteiro e as outras deslizam, como no capture-engine. Pelo dedo, ela sobe depois de um toque longo.

## 6. Decisões

Estas decisões foram confirmadas pelo dono do projeto e não se revertem sem a aprovação dele.

- **D-0001:** o Calendar Engine segue o padrão dos Engines, com o capture-engine como referência de acabamento. A moldura, o kit do aplicativo, a estrutura do repositório e as opções do catálogo são as do capture-engine e do Workpad Engine. Ao mudar de um Engine para outro, só o conteúdo do meio muda. Origem: o dono, em 12 de dezembro de 2026.
- **D-0002:** os tokens visuais seguem o `regras/visual.md` do repositório de referência, e a folha do calendário é medida em `mm`, com as letras em unidades do contêiner. A folha fica branca nos dois temas. Origem: a reconstrução do projeto, em 6 de dezembro de 2026, e o dono, em 12 de dezembro de 2026.
- **D-0003:** o arquivo é a aplicação inteira, abre no navegador sem instalação, e um dado do usuário só chega ao DOM pelo `textContent`. As letras do calendário vêm do Google Fonts por escolha do dono, que quis o visual floral do primeiro gerador (P-0001). Custo: sem internet, a folha usa as letras do sistema. Origem: o dono, em 6 de dezembro de 2026.
- **D-0004:** o "Exportar versão" grava o Quine: uma cópia com as escolhas no `TOKEN_CONFIG` e um `TOKEN_STORE` próprio, que separa o armazenamento de cada cópia. O arquivo fica na forma em que o navegador o serializa, e a cópia sai igual ao Motor também por `file://`. Medido no Chromium, no Firefox e no WebKit, também em uma cópia da cópia. Custo: as tags do SVG ficam fechadas por extenso. Origem: o dono, em 12 de dezembro de 2026.
- **D-0005:** o logo é o primeiro do projeto, de 6 de dezembro de 2026: um calendário de contorno, com duas argolas e o cabeçalho. O ponto laranja passa ao gradiente verde e amarelo dos Engines. Ele substitui o V3c, escolhido antes entre 18 propostas. Origem: o dono, em 12 de dezembro de 2026 ("Deixe o 1º 6/12 mas com o ponto verde e amarelo").
- **D-0006:** as versões seguem o SemVer, e o changelog, o Keep a Changelog 1.1.0, como nos outros Engines. A primeira versão ainda não foi fechada. Origem: o dono, em 12 de dezembro de 2026.
- **D-0007:** a licença é a MIT, como nos outros Engines. O repositório fica local até o dono decidir publicar. Origem: o dono, em 12 de dezembro de 2026 ("Tudo local por enquanto").
- **D-0008:** o "Exportar versão" fica no modo administrador, como no Workpad Engine. São 6 cliques no logo em até 3 segundos para mostrar o botão verde no alto, e 3 cliques em 1 segundo para escondê-lo. A cópia exportada abre com o botão escondido. Origem: o dono, em 12 de dezembro de 2026 ("Fica ao clicar 6x no logo").
- **D-0009:** o painel é uma coluna única, na ordem da tarefa, como no capture-engine: Imagens, Meses, Ajustes (Imagem, Folha e Estilo) e Imprimir. O Imprimir e o status só aparecem no painel inicial. Os espaços seguem uma escala: 24 entre seções e 20 entre grupos. Há 12 de um título ao conteúdo e entre fileiras, e 8 entre peças. A escala vale só para o Calendar, porque o dono a recusou no Workpad Engine. Origem: o dono, em 12 de dezembro de 2026.
- **D-0010:** as cores do título e do fundo dos feriados são as dos Engines, em uma grade de 9 colunas, com "Outra cor" no fim. As letras são três: Manuscrito, Clássico e Simples. Origem: o dono, em 12 de dezembro de 2026.
- **D-0011:** os feriados regionais entram por uma lista personalizada, um por linha (`dia/mês/ano - nome`, ou sem o ano para repetir todo ano), e não por uma lista de municípios. Origem: o dono, em 12 de dezembro de 2026.
- **D-0012:** os meses do calendário se escolhem livremente, em qualquer ano, e as imagens ficam soltas em uma bandeja, de onde vão para um mês. Origem: o dono, em 12 de dezembro de 2026.
- **D-0013:** nenhuma opção some do painel (a que não se aplica fica apagada), e a prévia não muda de rolagem ao mudar uma opção. O botão diz "Imprimir". Origem: o dono, em 12 de dezembro de 2026.
- **D-0014:** os textos do app seguem o capture-engine: "imagem" (e não "foto", porque a pessoa também usa desenhos), "Aplicar", "Restaurar" e "Remover". Nos termos que mudam entre Portugal e Brasil, vale o neutro, como "Números ao centro" e "Ajustar à janela". Origem: o dono, em 13 de dezembro de 2026.
- **D-0015:** com mais de 4 imagens, a bandeja vira um carrossel de uma fileira, com a metade da quinta imagem à vista e setas sobre um degradê. As imagens da bandeja e os blocos do mês usam a mesma medida (`--thumb-h`). A opção escolhida tem o fundo dos botões Folha e Estilo, e não a cor principal. Origem: o dono, em 13 de dezembro de 2026.
- **D-0016:** as dicas seguem o capture-engine: curtas, no infinitivo, sem ponto final, com o detalhe entre parênteses ("Aumentar zoom", "Próximo mês"). Uma opção que não se aplica mantém o rótulo no padrão e só apaga os controles, e o rótulo já diz quando ela vale ("Clarear sob o título", "Com 2 por folha"). Origem: o dono, em 13 de dezembro de 2026.
- **D-0017:** a cor principal do Calendar é o teal `#0f766e`, que o distingue do capture-engine e passa no contraste com o texto branco (5,5). No tema escuro, os textos pequenos usam `#2dd4bf`. Na folha, um arrasto curto enquadra a imagem, e um arrasto além da borda leva a imagem a outro bloco do mesmo mês. Origem: o dono, em 13 de dezembro de 2026.
- **D-0018** (trocada pela D-0021): a prévia era um bloco só, com a barra de cima e as folhas na cor do painel. Origem: o dono, em 14 de dezembro de 2026.
- **D-0019:** o painel não encolhe e rola quando não cabe. Ele tem os tamanhos do capture-engine: 12 px nos títulos e nas opções, ícones de 14 px e 16 px no Imprimir. Para caber em um notebook (1536 × 777), as opções das imagens ficam na vista Imagem, aberta pelo Ajustes, ao lado de Folha e Estilo. Origem: o dono, em 14 de dezembro de 2026.
- **D-0020:** o painel segue regras fixas, como nos sistemas da Apple e do Google. Os espaços seguem a grade de 8: 24 entre seções, sem linhas divisórias, como no capture-engine, 16 entre campos e 8 do rótulo ao controle. Os controles têm 30 px (meses e botões de opção) ou 40 px (Imagem, Folha, Estilo e Imprimir). Os botões de opção ficam em um trilho, com a escolhida em destaque. O status fica 24 px abaixo do Imprimir, como no capture-engine. Origem: o dono, em 14 de dezembro de 2026.
- **D-0021:** a barra da prévia fica em uma caixa como o painel, e as folhas ficam soltas sobre o fundo do app. No ajuste à janela, a folha vai até a base do painel, a seguinte fica fora da vista, e a rolagem segue a D-0031. Origem: o dono, em 14 de dezembro de 2026.
- **D-0022:** as vistas Imagem, Folha e Estilo são mais densas que o painel inicial. Assim cabem sem barra de rolagem em um notebook (1536 × 777): botões de opção de 32 px, 12 entre campos e 6 do rótulo ao controle. No Estilo, Tamanho e Posição dividem a linha, e "Clarear sob o título" vem logo depois da Posição, porque depende dela. Os feriados personalizados abrem por uma linha própria, com a contagem, e não por um link verde. Origem: o dono, em 15 de dezembro de 2026.
- **D-0023:** no telefone, o Imprimir fica no painel, logo acima das folhas. Uma barra fixa no pé da tela, com o Imprimir sempre à vista, foi proposta e recusada. Origem: o dono, em 15 de dezembro de 2026.
- **D-0024:** o texto da interface não se seleciona, e os campos (`input`, `textarea`, `[contenteditable]`) continuam selecionáveis, como na D-0166 do capture-engine. No iPhone, o toque longo para arrastar uma imagem selecionava a tela. O Safari do iPhone lê só o `-webkit-user-select`, por isso o prefixo fica. Origem: o dono, em 15 de dezembro de 2026.
- **D-0025:** embaixo do Imprimir fica "Pronto", em verde, como no capture-engine. A contagem de meses sem imagem foi tirada, porque o calendário pode ser impresso a qualquer momento. Quando houver um histórico de sessões, essa linha segue o capture-engine. Origem: o dono, em 15 de dezembro de 2026.
- **D-0026:** a imagem de exemplo é um desenho em linhas finas cinza, inspirado em "A ponte de Six", de Rembrandt (1645), e gerado com o Gemini. Ela troca as flores coloridas. A imagem tem céu a mais em cima e começa presa pela base (`y: 100`). Assim a cena aparece inteira nos blocos largos e quase inteira nos estreitos. Gravuras antigas foram testadas e recusadas, porque eram pesadas demais. Origem: o dono, em 15 de dezembro de 2026.
- **D-0027:** cada imagem da folha tem o zoom do capture-engine: lupa −, a porcentagem (um clique volta a 100%) e lupa +, embaixo, no meio. Ele aparece junto com o "×": com o mouse sobre a imagem e, no telefone, na imagem tocada. O clique direito abre um menu com zoom, imagem inteira ou preencher, trocar e remover; no telefone não há menu, porque segurar o dedo arrasta a imagem. Uma pílula clara, botões no meio e uma lupa com barra foram recusados. Origem: o dono, em 15 de dezembro de 2026.
- **D-0028:** o clique direito segue o capture-engine. Com Shift, abre o menu do navegador em qualquer lugar. Em um campo de digitar, abre o menu do navegador, para colar. Sobre uma imagem da folha, abre o menu da imagem. No resto do app, não abre nada, porque o Recarregar e o Voltar do navegador fechavam o trabalho sem aviso. Origem: o dono, em 15 de dezembro de 2026.
- **D-0029:** no telefone, a página não amplia, como no capture-engine (D-0116 de lá). O toque duplo não faz zoom (`touch-action: manipulation`), e o viewport tem `maximum-scale=1, user-scalable=no`, contra a pinça e o zoom ao tocar em um campo. A rolagem continua, e as áreas de arrastar mantêm o `touch-action` delas. Origem: o dono, em 15 de dezembro de 2026.
- **D-0030:** uma imagem arrastada da bandeja ou de outro mês, sobre uma imagem, a substitui, com contorno, imagem nova e véu verde. Parada meio segundo na borda de uma imagem ou fora delas, abre um bloco vazio. As imagens deslizam para os novos lugares sem esticar. Um mês com 4 imagens só aceita a troca. A imagem de exemplo sempre dá lugar à nova. Origem: o dono, em 19 de dezembro de 2026.
- **D-0031** (troca a rolagem da D-0021): no ajuste à janela, a rolagem é livre, e quando ela para a folha se encaixa na vista. Um giro curto (10% de uma folha) já passa para a seguinte naquela direção, e a barra segurada espera soltar. Uma folha por giro travava enquanto o mouse girava, e o `scroll-snap` do CSS voltava à mesma folha no Chrome e no Edge. Origem: o dono, em 19 de dezembro de 2026.
- **D-0032:** o logo é o calendário quadrado com as argolas por dentro, traço 2,4 e o bloco colorido maior. Ele ocupa o mesmo quadrado do logo do capture-engine e do Workpad Engine. O desenho antigo tinha a mesma caixa, mas o corpo começava abaixo das argolas finas e parecia mais baixo. Origem: o dono, em 19 de dezembro de 2026.
- **D-0033:** o arrastar de uma miniatura tem um padrão só, na bandeja e nas miniaturas do mês. O lugar de onde a imagem saiu usa `.drag-source`, clareado e com contorno verde. A cópia sob o mouse usa `.drag-floating`, com o mesmo contorno. As cores vêm de `--color-drag-mark` e `--color-drag-veil`. Mude o padrão nessas classes, e não em cada lugar. Origem: o dono, em 19 de dezembro de 2026.

## 7. Pendentes

- **P-0001:** as letras do calendário vêm do Google Fonts, e os outros Engines funcionam sem internet. Embutir as fontes no arquivo segue o padrão, e deixa o arquivo maior. Origem: o dono, em 12 de dezembro de 2026.

Os achados da auditoria de 12 de dezembro de 2026, que comparou o projeto com o capture-engine e o Workpad Engine:

- **F-0001** (`Médio`): o CSS tem 229 problemas no stylelint do modelo da referência, e os outros Engines têm 0. Eram 323 antes da D-0009 e 269 antes da auditoria de 14 de dezembro de 2026. São 104 regras com várias declarações em uma linha, 85 valores escritos sem token, como os pesos `500` e `600`, e 37 seletores fora da ordem de especificidade.
- **F-0002** (`Médio`): o `validate.sh` confere 2 coisas, e os dos outros conferem 21 e 31. Faltam a sintaxe do JavaScript, o stylelint, a escrita, a cópia do `design-tokens.md`, o fecho do README e as imagens do README.
- **F-0003** (`Médio`): os fluxos críticos não têm testes no `fluxos.py` da referência, nos 4 navegadores. São o "Exportar versão", a impressão e a ordem dos blocos.
- **F-0004** (`Médio`): os tokens do papel (`--paper-*`) fogem dos nomes do `regras/visual.md`, que pede `--color-<componente>-<papel>`, como `--color-paper-ink`.
- **F-0005** (`Médio`): os botões só com ícone mostram o tooltip nativo do navegador, e os outros Engines mostram o tooltip do app (Workpad Engine D-0035).
- **F-0006** (`Médio`): o ícone de imprimir não está no `icones.md` da referência, que não tem o conceito "Imprimir".
- **F-0007** (`Médio`): o "Exportar versão" grava só as escolhas do calendário. Os outros Engines exportam as cópias "Administrador" e "Lite", e o título, a cor principal e o rodapé são `TOKEN_*` editáveis. O botão já fica no modo administrador (D-0008).
- **F-0009** (`Baixo`, corrigido): o arquivo exportado chama-se `calendar-engine-AAAA-MM-DD.html`, e o Workpad Engine usa o título em maiúsculas, a hora e a data (D-0043 de lá).
- **F-0010** (`Baixo`): parte dos comentários do código está em português, e a zona do código é em inglês.
- **F-0011** (`Baixo`): o console não usa o `SysLogger` dos outros Engines.
- **F-0012** (`Baixo`): não há limite de tamanho declarado para o arquivo, como os 200 000 a 600 000 bytes do Workpad Engine (D-0020 de lá).
- **F-0013** (`Baixo`): a imagem anotada do README mostra a imagem de exemplo, sem um preparo com dados de exemplo em `projetos/calendar-engine/preparos/`.

Os achados da auditoria de 14 de dezembro de 2026, feita com o prompt de auditoria do repositório de referência (os já corrigidos estão marcados):

- **F-0015** (`Baixo`, corrigido): o `AGENTS.md` não declarava as opções de `padroes/` no formato pedido, e não declarava a cor de sucesso. O `medir/auditar.py` apontava os 5 conceitos.
- **F-0016** (`Baixo`, corrigido): o ícone das setas do carrossel tinha um `drop-shadow`, um brilho que o `regras/visual.md` proíbe.
- **F-0017** (`Baixo`, corrigido): a imagem anotada do README estava desatualizada em 68 pixels depois das mudanças de cor e de letras.
- **F-0018** (`Médio`, corrigido pela D-0019): em uma tela de notebook a 150% (1280 × 633), o painel encolhe até 70% e ainda rola. Os rótulos de 12 px ficam com cerca de 8 px, e Folha e Estilo só aparecem rolando o painel. A 125% (1536 × 777), o painel fica a 75% e cabe. Reproduzido no Chromium, no Chrome, no Edge, no Firefox e no WebKit.
- **F-0019** (`Baixo`): o "Clarear sob o título" pinta um degradê sobre a imagem da folha. O `regras/visual.md` só aceita o degradê no logo ou onde ele informa, e nenhuma decisão `D-` registra essa exceção.

## 8. IDs

Os IDs seguem o formato `D-0001` (decisão), `P-0001` (pendente que não veio de uma auditoria) e `F-0001` (achado de auditoria). O ID vai no fim do título do commit, entre parênteses.

Os comentários antigos do código, do Antigravity e do OpenCode, citam versões como `v13` e `v17` nas chaves do armazenamento. Elas não são IDs e não mudam a numeração.
