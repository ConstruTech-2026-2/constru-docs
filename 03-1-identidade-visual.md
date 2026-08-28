# 3. Identidade Visual

A identidade do Colab Arena é **monocromática**: tons de preto, branco e cinza, sem
azul nem roxo. O foco visual é em tipografia, espaçamento e contraste, evocando papel
e tinta ("near-white paper" / "near-black ink", como anotado no próprio CSS).

Fonte da verdade: [`client/src/index.css`](../client/src/index.css) (CSS variables) e a
configuração do Tailwind.

## 3.1 Princípios

- **Monocromático**: nenhuma cor de marca colorida; o destaque vem do contraste preto/branco.
- **Sem "glow" azul**: o anel de foco (`--ring`) é cinza, não azul.
- **Inversão clara/escura**: o tema escuro inverte primário/fundo mantendo a mesma família de cinzas.
- **Glassmorphism sutil**: utilitários `.glass` / `.glass-card` com `backdrop-blur`.

## 3.2 Paleta do tema claro (`:root`)

Valores em HSL (formato Tailwind `H S% L%`). Aproximações hex entre parênteses.

| Token | HSL | Aprox. | Uso |
|-------|-----|--------|-----|
| `--background` | `0 0% 98%` | `#fafafa` | Fundo da página (papel) |
| `--foreground` | `0 0% 7%` | `#121212` | Texto (tinta) |
| `--card` | `0 0% 100%` | `#ffffff` | Cartões |
| `--card-foreground` | `0 0% 7%` | `#121212` | Texto em cartões |
| `--popover` | `0 0% 100%` | `#ffffff` | Popovers |
| `--primary` | `0 0% 9%` | `#171717` | Botões / estados ativos (preto) |
| `--primary-foreground` | `0 0% 98%` | `#fafafa` | Texto sobre primário |
| `--secondary` | `0 0% 94%` | `#f0f0f0` | Superfícies secundárias |
| `--secondary-foreground` | `0 0% 15%` | `#262626` | Texto secundário |
| `--muted` | `0 0% 90%` | `#e5e5e5` | Fundos atenuados |
| `--muted-foreground` | `0 0% 45%` | `#737373` | Texto atenuado |
| `--accent` | `0 0% 14%` | `#242424` | Acento (cinza escuro) |
| `--accent-foreground` | `0 0% 98%` | `#fafafa` | Texto sobre acento |
| `--destructive` | `0 72% 51%` | `#dc2626` | Ações destrutivas (vermelho) |
| `--destructive-foreground` | `0 0% 98%` | `#fafafa` | Texto sobre destrutivo |
| `--border` | `0 0% 88%` | `#e0e0e0` | Bordas |
| `--input` | `0 0% 88%` | `#e0e0e0` | Bordas de inputs |
| `--ring` | `0 0% 20%` | `#333333` | Anel de foco |

## 3.3 Paleta do tema escuro (`.dark`)

| Token | HSL | Aprox. | Uso |
|-------|-----|--------|-----|
| `--background` | `0 0% 4%` | `#0a0a0a` | Fundo (igual ao login) |
| `--foreground` | `0 0% 93%` | `#ededed` | Texto |
| `--card` | `0 0% 7%` | `#121212` | Cartões |
| `--popover` | `0 0% 9%` | `#171717` | Popovers |
| `--primary` | `0 0% 93%` | `#ededed` | Primário (invertido, claro) |
| `--primary-foreground` | `0 0% 4%` | `#0a0a0a` | Texto preto sobre botão claro |
| `--secondary` | `0 0% 11%` | `#1c1c1c` | Superfícies secundárias |
| `--secondary-foreground` | `0 0% 80%` | `#cccccc` | Texto secundário |
| `--muted` | `0 0% 13%` | `#212121` | Fundos atenuados |
| `--muted-foreground` | `0 0% 50%` | `#808080` | Texto atenuado |
| `--accent` | `0 0% 18%` | `#2e2e2e` | Painel de acento |
| `--accent-foreground` | `0 0% 93%` | `#ededed` | Texto sobre acento |
| `--destructive` | `0 55% 40%` | `#9e2f2f` | Destrutivo (mais sóbrio no escuro) |
| `--border` | `0 0% 14%` | `#242424` | Bordas |
| `--input` | `0 0% 14%` | `#242424` | Bordas de inputs |
| `--ring` | `0 0% 55%` | `#8c8c8c` | Anel de foco (cinza médio) |

### Superfície escura por dentro de uma tela clara (`dark` no elemento)

Como os tokens da paleta são redefinidos pela classe `.dark`, um bloco que
precisa ser escuro NOS DOIS temas só precisa carregar `dark` (mais
`style={{ colorScheme: "dark" }}`, para a rolagem e o cursor dos campos de
dentro): o conteúdo continua escrito em `bg-card`, `bg-background` e
`text-foreground`, sem nenhuma cor fixa, e o que vier de fora por slot herda a
mesma paleta. É o que o `CodeTerminal` usa para parecer um terminal de verdade
também no tema claro. Reserve a tática para superfícies que imitam outra coisa
(terminal, console); o resto da interface segue o tema escolhido pelo usuário.

### Tema da tela de login (`.admin-login`)
A página `/admin/login` força a paleta escura via a classe `.admin-login` (mesmos valores
do `.dark`, com `background-color`/`color` em `!important` e `color-scheme: dark`),
independentemente do tema global selecionado.

## 3.4 Visualização da paleta

![Paleta de cores do Colab Arena](assets/paleta.svg)

## 3.5 Tipografia

Definida via CSS variables em `index.css`:

- **Sans (`--font-sans`)**: pilha de sistema: `system-ui, -apple-system, BlinkMacSystemFont,
  "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`. Aplicada ao `body`.
- **Mono (`--font-mono`)**: `ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas,
  "Liberation Mono", "Courier New", monospace`. Aplicada a `code` e `pre` (células de código).
- Cabeçalhos (`h1` a `h6`): `font-semibold tracking-tight`.
- O `body` ativa `font-feature-settings: "ss01","ss02","cv01","cv02"` (alternativas estilísticas).

## 3.6 Raio de borda

`--radius` base é `0.75rem`. O Tailwind deriva:

| Token | Valor |
|-------|-------|
| `lg` | 9px |
| `md` | 6px |
| `sm` | 3px |

## 3.7 Indicadores de status (presença)

Cores fixas usadas para status de alunos no monitor:

| Status | Cor | RGB |
|--------|-----|-----|
| online | verde | `rgb(34 197 94)` |
| away | âmbar | `rgb(245 158 11)` |
| busy | vermelho | `rgb(239 68 68)` |
| offline | cinza | `rgb(156 163 175)` |

## 3.8 Utilitários visuais

- `.glass`: `bg-background/80 backdrop-blur-md border shadow-sm`
- `.glass-card`: `bg-card/50 backdrop-blur-sm border shadow-lg rounded-2xl`
- `.nav-hover-border`: borda simples em `currentColor` no hover e no foco, para
  botão `ghost` de barra de navegação, que sem ela não tem nenhuma pista de que é
  clicável. Usada nos links de destino (Turmas, Materiais, Alunos, Banco)
- `.nav-anim-outline`: a mesma borda MAIS uma luz que percorre o contorno. Reservada
  aos botões de preferência e de conta da barra (idioma, tema, IA, senha, perfil,
  sair). A luz só existe onde o navegador anima o ângulo (`@property`) e o usuário
  não pediu menos movimento; nos outros casos sobra a borda simples, nunca um
  gradiente pela metade
- `.notebook-cell`: célula com borda transparente que ganha `border-primary/20` + sombra ao focar
- `.h-viewport`: altura da janela realmente visível (`100vh` como reserva e `100dvh`
  em seguida). Substitui o `h-screen` em tela de altura fixa, porque no celular
  `100vh` inclui a área atrás das barras do navegador. Ver
  [08-responsividade-mobile.md](08-responsividade-mobile.md)
- `.table-stacked`: tabela que vira lista de cartões abaixo de `md`, com os
  marcadores de célula `.cell-title` e `.cell-actions`
- Scrollbar customizada (8px, thumb `muted-foreground/20`)
- Ajustes do `input[type=datetime-local]` (ícone de calendário) e do PrismJS (remove fundo de operadores)

## 3.9 Logos

Os logos ficam em [`client/src/assets/`](../client/src/assets/):

| Arquivo | Variante | Uso |
|---------|----------|-----|
| `logo-center.png` | Centralizado (empilhado) | Telas de entrada / destaque (ex.: `StudentJoin`) |
| `logo-horizontal.png` | Horizontal | Cabeçalhos / barras (ex.: `RoomMonitor`) |

> A integração dos logos e o refinamento do layout do `StudentJoin` foram introduzidos no
> commit `692ba3b`.

## 3.10 Onde reaproveitar (e o que nunca escrever à mão)

Antes de escolher uma cor, um espaçamento ou um tamanho de fonte, confira se já
existe a peça pronta. A lista abaixo é a resposta para as dúvidas mais comuns.

### Cor

| Preciso de | Use | Nunca use |
|---|---|---|
| Fundo de página | `bg-background` | `bg-white`, `bg-zinc-950`, hex |
| Texto principal | `text-foreground` | `text-black`, `text-white` |
| Texto secundário | `text-muted-foreground` | `text-gray-500` |
| Cartão ou painel | `bg-card` com `border-border` | `bg-white shadow` |
| Superfície secundária (faixa de tabela, cabeçalho de grupo) | `bg-secondary` ou `bg-muted/30` | cinza fixo |
| Botão de ação principal | `bg-primary text-primary-foreground` | cor de marca |
| Ação destrutiva | `variant="destructive"` ou `text-destructive` | `text-red-600` |
| Anel de foco | `focus-visible:ring-ring` | `ring-blue-500` |

Cores semânticas fora da paleta (sucesso, atenção, informação) são a **única**
exceção ao monocromático, e sempre em par claro e escuro:

| Sentido | Classe |
|---|---|
| Sucesso, entregue | `text-emerald-600 dark:text-emerald-400` |
| Atenção, em andamento | `text-amber-600 dark:text-amber-500` |
| IA, dica, assistente | `text-amber-600 dark:text-amber-400` |
| Erro de execução | `text-red-500` |
| Prova (tipo de sala) | `bg-rose-500/10 text-rose-600` |
| Questionário | `bg-violet-500/10 text-violet-600` |
| Notebook | `bg-sky-500/10 text-sky-600` |

Fundos translúcidos de destaque seguem o padrão `bg-<cor>-50/50
dark:bg-<cor>-950/20` com borda `border-<cor>-300/40 dark:border-<cor>-800/40`.

### Componente visual

| Preciso de | Use |
|---|---|
| Botão, entrada, seleção, diálogo, aba, tabela, menu | `@/components/ui/*` (mais de 40 primitivos) |
| Selo de estado | `<Badge variant="outline" \| "secondary" \| "default" \| "destructive">` |
| Carregando | `<Skeleton />` para conteúdo, `<Loader2 className="animate-spin" />` para ação |
| Aviso ou confirmação | `Dialog` para formulário, `AlertDialog` para confirmar ação destrutiva |
| Menu de ações | `DropdownMenu` |
| Idioma e tema em barra | `<LanguageToggle />` e `<ThemeToggle />` |
| Idioma e tema em menu compacto | `<PreferencesMenuItems />` |
| Botão de destino na barra de navegação | `variant="ghost"` mais `nav-hover-border` |
| Botão de preferência ou de conta na barra | `variant="ghost"` mais `nav-anim-outline` |
| Painéis redimensionáveis | `@/components/ui/resizable` |
| Enunciado com resposta | `<StatementAnswerLayout />` (não monte painéis à mão) |
| Ícone | `lucide-react` (nunca emoji na interface) |

### Espaçamento e forma

Valores de referência, para as telas não divergirem entre si:

| Elemento | Padrão |
|---|---|
| Container de página | `container max-w-7xl mx-auto px-4 sm:px-6` |
| Padding vertical do conteúdo | `py-8 sm:py-12` |
| Altura da barra de navegação | `h-16` (`min-h-16` quando pode quebrar linha) |
| Padding de cartão | `p-3.5 sm:p-5` em item de lista, `p-4` em painel |
| Espaço entre itens de lista | `space-y-3` |
| Espaço entre selos | `gap-1.5 sm:gap-2` |
| Raio de cartão | `rounded-xl`, ou `rounded-2xl` em bloco grande |
| Borda de cartão | `border-border/60` |
| Título de página | `text-2xl sm:text-3xl font-bold tracking-tight` |
| Título de seção | `text-lg font-semibold` |
| Texto de apoio | `text-sm text-muted-foreground` |
| Texto de selo | `text-[11px] sm:text-xs` |

Ver [08-responsividade-mobile.md](08-responsividade-mobile.md) para os padrões de
layout que dependem de largura.

## 3.11 Modo de tema

A alternância clara/escura usa **next-themes** via o `ThemeProvider`
([`client/src/components/theme-provider.tsx`](../client/src/components/theme-provider.tsx)),
aplicando a classe `dark` no `<html>`. O alternador costuma ficar no canto superior direito.
A tela de login ignora a preferência e força o escuro via `.admin-login`.
