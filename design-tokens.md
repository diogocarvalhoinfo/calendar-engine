# Design tokens

Os valores visuais do projeto: o nome e o valor de cada token.

Nenhum componente usa uma cor, um espaço ou um tamanho literal: usa um token. As tabelas saem do `:root` e do `html.dark` do `calendar-engine.html`.

## 1. Cores

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--color-background` | `#f4f3f0` | `#121212` | O fundo da página |
| `--color-card` | `#fff` | `#1e1e1e` | O fundo dos painéis e dos modais |
| `--color-border` | `rgb(221 220 216 / 50.2%)` | `rgb(51 51 51 / 50.2%)` | A borda dos painéis e dos campos |
| `--color-border-strong` | `#b5b3ae` | `#555` | A borda ao passar o mouse e a dos controles ativos |
| `--color-foreground` | `#1a1917` | `#e4e4e4` | O texto principal |
| `--color-muted-foreground` | `#6b6a66` | `#9a9a9a` | O texto secundário, os rótulos e as dicas |
| `--color-primary` | `#0f766e` | — | A cor principal: o botão de imprimir, os interruptores e as escolhas |
| `--color-primary-foreground` | `#fff` | — | O texto sobre a cor principal |
| `--color-primary-hover` | `#115e59` | — | A cor principal ao passar o mouse |
| `--color-primary-text` | `var(--color-primary)` | `#2dd4bf` | Os textos pequenos na cor principal; no tema escuro, um teal mais claro |
| `--color-white` | `#fff` | — | O ícone do botão de exportar no modo administrador |
| `--color-green-500` | `#22c55e` | — | O fundo do botão de exportar no modo administrador |
| `--color-success` | `#16a34a` | — | O fundo desse botão ao passar o mouse |
| `--color-ring` | `color-mix(in srgb, var(--color-primary) 85%, var(--color-foreground))` | `var(--color-primary)` | O contorno do foco do teclado |
| `--color-chip` | `#f4f3f0` | `#2a2a2a` | O fundo dos campos e dos grupos de opções |
| `--color-hover-overlay` | `rgb(0 0 0 / 5%)` | `rgb(255 255 255 / 6%)` | O fundo de um botão ao passar o mouse |
| `--color-action-hover` | `var(--color-hover-overlay)` | `var(--color-hover-overlay)` | O fundo dos botões da barra do topo ao passar o mouse |
| `--color-stage` | `var(--color-card)` | `var(--color-card)` | O fundo da área da prévia |
| `--color-modal-backdrop` | `rgb(0 0 0 / 72%)` | — | O fundo escurecido atrás dos modais |
| `--color-drop-placeholder` | `color-mix(in srgb, var(--color-foreground) 5%, transparent)` | — | O lugar onde a miniatura arrastada vai cair |
| `--color-drop-placeholder-border` | `color-mix(in srgb, var(--color-foreground) 8%, transparent)` | — | A borda desse lugar |

## 2. Papel

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--paper` | `#fff` | — | O papel da folha, branco nos dois temas |
| `--paper-ink` | `#1e1e1e` | — | O texto impresso na folha |
| `--paper-line` | `#9a9893` | — | As linhas da grade da folha |
| `--paper-backdrop` | `#f8fafc` | — | O fundo de um bloco de imagem vazio |
| `--paper-hover` | `rgb(15 118 110 / 7%)` | — | O fundo de um dia ao passar o mouse |
| `--paper-red` | `#c62828` | — | Os domingos e os feriados, quando o vermelho está ligado |

## 3. Tipografia

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--font-sans` | `-apple-system, blinkmacsystemfont, 'Segoe UI', 'Noto Sans', helvetica, arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji'` | — | A fonte da interface: a do sistema |
| `--font-weight-normal` | `400` | — | O peso normal |
| `--font-weight-medium` | `500` | — | O peso dos rótulos fortes |
| `--font-weight-semibold` | `600` | — | O peso dos títulos |
| `--tracking-title` | `-0.2px` | — | O espaço entre letras do nome na barra do topo |
| `--tracking-footer` | `0.8px` | — | O espaço entre letras do rodapé |
| `--text-micro` | `0.625rem` | — | Os números das miniaturas (10 px) |
| `--text-caption` | `0.6875rem` | — | Os rótulos dos campos e as dicas (11 px) |
| `--text-xs` | `0.75rem` | — | Os títulos das seções e os botões pequenos (12 px) |
| `--text-control` | `0.8125rem` | — | Os campos e os botões (13 px) |
| `--text-sm` | `0.875rem` | — | O texto geral (14 px) |
| `--text-base` | `1rem` | — | O título dos modais (16 px) |
| `--text-lg` | `1.125rem` | — | O nome na barra do topo em telas com pouca altura (18 px) |
| `--text-xl` | `1.25rem` | — | O nome na barra do topo (20 px) |

## 4. Espaço, medidas, zoom e foco

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--spacing` | `0.25rem` | — | A base dos espaços: `calc(var(--spacing) * n)` |
| `--focus-width` | `2px` | — | A espessura do contorno do foco |
| `--focus-offset` | `2px` | — | O afastamento do contorno do foco |
| `--top-bar-h` | `64px` | — | A altura da barra do topo |
| `--thumb-h` | `36px` | — | A altura das miniaturas de imagem do painel: a bandeja e os blocos do mês |
| `--sidebar-w` | `19rem` | — | A largura do painel de opções |
| `--app-zoom` | `1` | — | O zoom da interface nas telas largas, em degraus de 2.5rem |

## 5. Raios

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--radius-sm` | `0.25rem` | — | Os campos e as miniaturas (4 px) |
| `--radius-md` | `0.375rem` | — | Os botões e os grupos de opções (6 px) |
| `--radius-lg` | `0.5rem` | — | Os painéis (8 px) |
| `--radius-xl` | `0.75rem` | — | Os modais (12 px) |
| `--radius-circle` | `50%` | — | Os botões redondos e as amostras de cor |
| `--radius-full` | `calc(infinity * 1px)` | — | As pílulas e os interruptores |

## 6. Sombras

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--shadow-card` | `0 2px 8px rgb(0 0 0 / 2%)` | — | Os painéis |
| `--shadow-button` | `0 1px 3px rgb(0 0 0 / 12%), 0 1px 2px rgb(0 0 0 / 6%)` | — | O botão escolhido de um grupo de opções |
| `--shadow-sheet` | `0 0 0 1px rgb(0 0 0 / 6%), 0 1px 2px rgb(0 0 0 / 8%), 0 8px 24px rgb(0 0 0 / 8%)` | `0 8px 24px rgb(0 0 0 / 40%)` | A folha na prévia |
| `--shadow-modal` | `0 24px 64px rgb(0 0 0 / 45%)` | — | Os modais |
| `--shadow-input-focus` | `0 0 0 1px var(--color-primary)` | — | Um campo ou uma opção escolhida |
| `--shadow-dragging` | `0 8px 20px rgb(0 0 0 / 35%)` | — | A miniatura arrastada |

## 7. Camadas

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--z-modal` | `1055` | — | Os modais (global) |
| `--z-dragging` | `2` | — | A miniatura arrastada, sobre as vizinhas (local) |

## 8. Durações e curvas

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--duration-fast-02` | `110ms` | — | Os hovers e os interruptores (110 ms) |
| `--duration-moderate-02` | `240ms` | — | A entrada dos modais (240 ms) |
| `--duration-pulse` | `1.2s` | — | O pulso do botão de exportar no modo administrador (1,2 s) |
| `--ease-out` | `cubic-bezier(0, 0, 0.2, 1)` | — | A curva das transições |
| `--ease-emphasized` | `cubic-bezier(0.2, 0, 0, 1)` | — | A curva das miniaturas que deslizam no arrasto |

O papel da folha fica branco nos dois temas: a folha é o que se imprime.

## 9. Tokens do Quine (`TOKEN_*`)

Os tokens que o "Exportar versão" grava na cópia. No Motor, os dois ficam vazios.

| Token | Padrão | Uso |
|---|---|---|
| `TOKEN_STORE` | `''` | O prefixo das chaves do armazenamento da cópia, como `cal-mxk8daqu:`. Vazio no Motor |
| `TOKEN_CONFIG` | `''` | As configurações, as anotações e as imagens da cópia, em JSON codificado em Base64. Vazio no Motor |
