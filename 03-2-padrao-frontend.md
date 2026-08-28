# Padrão de Frontend: Organização de Pastas, Arquitetura e Identidade Visual

Documento de referência para iniciar um projeto novo com a mesma estratégia de
separação de arquivos e pastas, composição de componentes e sistema visual.
Nada aqui depende do domínio da aplicação de origem: o que se transporta é a
estrutura, as fronteiras entre camadas, o sistema de tokens de cor e os padrões
de layout responsivo.

Use este arquivo de duas formas: como guia de bootstrap (seção 13) e como
contrato permanente do projeto novo, copiado para dentro de `docs/`.

## Índice

1. [Stack de referência](#1-stack-de-referência)
2. [Estrutura de pastas](#2-estrutura-de-pastas)
3. [Camadas e fronteiras](#3-camadas-e-fronteiras)
4. [Convenções de nomes](#4-convenções-de-nomes)
5. [Imports e aliases](#5-imports-e-aliases)
6. [Composição da raiz](#6-composição-da-raiz)
7. [Identidade visual](#7-identidade-visual)
8. [Responsividade como requisito](#8-responsividade-como-requisito)
9. [Granularidade e antiduplicação](#9-granularidade-e-antiduplicação)
10. [Comentários](#10-comentários)
11. [Documentação do projeto](#11-documentação-do-projeto)
12. [Checklist de fim de tarefa](#12-checklist-de-fim-de-tarefa)
13. [Ordem de bootstrap de um projeto novo](#13-ordem-de-bootstrap-de-um-projeto-novo)

---

## 1. Stack de referência

| Categoria | Escolha | Papel no padrão |
|---|---|---|
| Linguagem | TypeScript (ESM), `strict` | Contrato de tipos entre cliente e servidor |
| Framework | React (função mais hooks) | Sem classes, sem HOC |
| Roteamento | Roteador minimalista de `Switch` ordenado (wouter) ou equivalente | Rotas declaradas num arquivo único |
| Estado de servidor | TanStack React Query | Todo dado remoto vive no cache dele |
| Estado local | `useState` e hooks próprios | Sem store global; se precisar de global, use Context estreito |
| UI | shadcn/ui sobre Radix | Primitivos copiados para o repo, não importados de pacote |
| Estilo | Tailwind CSS mais CSS variables | Token semântico, nunca cor literal |
| Tema | next-themes com classe `dark` no `<html>` | Claro e escuro obrigatórios |
| Formulários | React Hook Form mais Zod | Mesmo schema Zod valida no servidor |
| Ícones | lucide-react | Nunca emoji na interface |
| Composição de classes | `clsx` mais `tailwind-merge` via `cn()` | Desempate de classes conflitantes |
| Animação | Framer Motion, apenas quando necessário | Padrão é CSS e Tailwind |
| Build | Vite no cliente, esbuild no servidor | Um processo serve API e estáticos |
| Backend de referência | Express mais abstração de storage | API REST e estáticos no mesmo processo |
| Validação compartilhada | Zod | Fonte única de tipo e de validação |

Razão por trás da escolha do shadcn/ui: os primitivos ficam dentro do
repositório, então podem receber tokens próprios sem fork de biblioteca, e a
paleta é trocada num arquivo só.

Razão por trás de React Query em vez de store global: dado remoto tem cache,
invalidação, estado de carregamento e de erro. Reimplementar isso num store
manual é o caminho mais rápido para dois componentes mostrarem versões
diferentes do mesmo registro.

---

## 2. Estrutura de pastas

Monorepo de três pacotes lógicos com um único `package.json`.

```
projeto/
├── client/                   # SPA React (Vite)
│   ├── index.html
│   └── src/
│       ├── main.tsx          # Monta App
│       ├── App.tsx           # Providers mais rotas (unico lugar de rota)
│       ├── index.css         # Tokens de tema, base, utilitarios proprios
│       ├── pages/            # Telas com rota (PascalCase, export default)
│       ├── components/       # Componentes de dominio (PascalCase, export nomeado)
│       │   ├── ui/           # Primitivos shadcn (kebab-case)
│       │   └── <subdominio>/ # Agrupamento por area quando passa de 8 arquivos
│       ├── hooks/            # React Query e estado de ambiente (use-kebab-case)
│       ├── lib/              # Funcoes puras, sem React (kebab-case)
│       ├── types/            # Declaracoes auxiliares de tipo
│       └── assets/           # Logos e imagens do produto
├── server/                   # API HTTP (Express ou equivalente)
│   ├── index.ts              # Entrypoint e ordem de boot
│   ├── routes.ts             # Handlers HTTP
│   ├── storage.ts            # Abstracao unica de persistencia
│   ├── models/               # Schemas do banco (PascalCase)
│   └── services/             # Regra de negocio (kebab-case)
├── shared/                   # Codigo usado pelos dois lados
│   ├── schema.ts             # Schemas Zod e tipos de dominio
│   ├── routes.ts             # Contrato tipado das rotas da API
│   └── <registry>.ts         # Registries (enum mais rotulo mais config)
├── script/                   # Build e tarefas de setup
├── tailwind.config.ts
├── components.json           # Config do shadcn
├── vite.config.ts
├── tsconfig.json
└── docs/                     # Documentacao numerada (ver secao 11)
```

### Subpastas de `components/`

Crie subpasta quando um conjunto de componentes só faz sentido junto e passa de
cerca de oito arquivos. Nomeie pela área funcional, em kebab-case:
`components/relatorios/`, `components/faturamento/`. Uma subpasta pode ter um
nível a mais quando existe uma família dentro dela (por exemplo, os campos de um
tipo de entrada). Não passe de dois níveis: além disso o custo de achar o arquivo
supera o ganho de organização.

Quando duas peças lado a lado precisam da mesma medida (mesma altura de painel,
mesma largura de coluna), a constante vai num `layout.ts` dentro da própria
subpasta, não repetida nos dois arquivos. Valor repetido em dois lugares diverge
na primeira alteração.

### O que NÃO vai em `components/`

- Função sem JSX e sem hook: vai em `lib/`.
- Chamada de API: vai em `hooks/`.
- Tipo compartilhado com o servidor: vai em `shared/`.
- Tela com rota: vai em `pages/`, mesmo que pequena.

---

## 3. Camadas e fronteiras

| Camada | Local | Responsabilidade |
|---|---|---|
| Apresentação | `client/src/pages`, `client/src/components` | UI, navegação, interação |
| Estado de servidor | `client/src/hooks` | Cache, sincronização, mutações |
| Contrato | `shared/` | Tipos e validação Zod compartilhados |
| API | `server/routes.ts` | Endpoints, autenticação, middleware |
| Domínio e persistência | `server/storage.ts`, `server/models` | CRUD, regras de acesso, abstração de banco |
| Background | `server/scheduler.ts` ou similar | Tarefas por relógio |

### As cinco regras que sustentam a arquitetura

Não são preferências. Quebrá-las gera retrabalho em cascata.

1. **O contrato vive em `shared/`.** Tipo usado por cliente e servidor entra em
   `shared/schema.ts` (Zod) ou `shared/routes.ts`. Nunca redeclare no cliente um
   tipo que o servidor já define: duas declarações divergem na primeira mudança
   de campo, e o compilador não avisa.
2. **A tela não chama `fetch` direto.** Todo acesso a dados passa por um hook de
   `hooks/` sobre React Query, para cache e invalidação ficarem num lugar só. A
   exceção aceitável é o envio no `unmount`, que usa `keepalive` porque a
   navegação já começou, e ela vem comentada como exceção.
3. **A persistência passa pela abstração de storage.** Rota nunca chama o driver
   do banco direto. Isso é o que permite trocar o banco, ter um modo local sem
   infraestrutura e testar sem subir serviço.
4. **Toda string visível vai para o dicionário de i18n**, em todos os idiomas
   suportados. Sem texto solto no JSX, mesmo em projeto de um idioma só: o custo
   de adicionar idioma depois é alto, e o ganho imediato é ter todo o texto do
   produto num arquivo revisável.
5. **Rotas vão do mais específico para o mais genérico** no `Switch`, e só um
   arquivo declara rotas. `/item/:id/detalhe` precisa vir antes de `/item/:id`,
   senão o segundo casa primeiro e o primeiro nunca é alcançado.

### Contrato de rotas tipado

O contrato da API é centralizado num objeto em `shared/routes.ts`, agrupado por
recurso, cada entrada com `method`, `path`, `input` (schema Zod) e `responses`
por código de status:

```ts
export const api = {
  itens: {
    listar:    { method: "GET",   path: "/api/itens",     responses: { 200: itemListSchema } },
    criar:     { method: "POST",  path: "/api/itens",     input: insertItemSchema, responses: { 201: itemSchema } },
    atualizar: { method: "PATCH", path: "/api/itens/:id", input: updateItemSchema, responses: { 200: itemSchema } },
  },
};
```

O ganho: o hook do cliente e o handler do servidor leem a mesma entrada, então
mudar o corpo de uma requisição quebra a compilação dos dois lados de uma vez,
em vez de virar erro em produção.

---

## 4. Convenções de nomes

### Arquivos

| Tipo | Padrão | Exemplo |
|---|---|---|
| Página | `PascalCase.tsx`, export default | `PainelUsuarios.tsx` |
| Componente de domínio | `PascalCase.tsx`, export nomeado | `CriarItemDialog.tsx` |
| Primitivo de UI | `kebab-case.tsx` | `dropdown-menu.tsx` |
| Hook | `use-kebab-case.ts` | `use-itens.ts` |
| Utilitário | `kebab-case.ts` | `item-utils.ts` |
| Modelo de banco | `PascalCase.ts` | `Item.ts` |
| Módulo de servidor | `kebab-case.ts` | `mail-sender.ts` |

A convivência de dois estilos é intencional: PascalCase marca o que é "de
produto" (página, componente de domínio) e kebab-case marca infraestrutura
(primitivo importado, hook, função pura). Bate o olho no import e você já sabe de
que natureza é o arquivo.

### Rotas e banco

| Elemento | Padrão | Exemplo |
|---|---|---|
| Caminho de API | kebab-case sob `/api` | `/api/itens`, `/api/itens/:id/anexos` |
| Caminho de página | kebab-case | `/admin/banco-de-itens` |
| Parâmetro de rota | camelCase | `:itemId`, `:anexoId` |
| Coleção ou modelo | PascalCase | `Item`, `Anexo` |
| Campo do banco | camelCase | `criadoEm`, `donoId` |
| Valor de enum | lowercase | `"aberto"`, `"pendente"`, `"arquivado"` |

### Tipos

- Tipo de domínio derivado do Zod: `type Item = z.infer<typeof itemSchema>`.
- Schema de inserção com prefixo `insert`: `insertItemSchema` (omite campos
  gerados como `id` e `criadoEm`).
- Requisição e resposta com sufixo: `CriarItemRequest`, `ItemResponse`.
- Interface de documento do ODM com prefixo `I`: `IItem`.
- Schema Zod em camelCase terminando em `Schema`: `itemSchema`.

### Hooks

- Query: `use<Recurso>` no singular ou plural, conforme o que devolve:
  `useItem`, `useItens`, `useItemAnexos`.
- Mutação: verbo mais recurso: `useCriarItem`, `useAtualizarItem`,
  `useExcluirItem`.

O padrão de nome é o que permite achar por busca de texto sem abrir arquivo.

---

## 5. Imports e aliases

```ts
"@/..."        // client/src
"@shared/..."  // shared
"@assets/..."  // assets externos ao src, se houver
```

Configure nos três lugares, senão um deles quebra silenciosamente:

1. `resolve.alias` do `vite.config.ts`;
2. `compilerOptions.paths` do `tsconfig.json`;
3. `aliases` do `components.json`, senão cada componente adicionado pelo shadcn
   vem com caminho relativo.

```ts
// vite.config.ts
resolve: {
  alias: {
    "@": path.resolve(import.meta.dirname, "client", "src"),
    "@shared": path.resolve(import.meta.dirname, "shared"),
  },
},
root: path.resolve(import.meta.dirname, "client"),
build: { outDir: path.resolve(import.meta.dirname, "dist/public"), emptyOutDir: true },
```

```json
// components.json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.ts",
    "css": "client/src/index.css",
    "baseColor": "neutral",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  }
}
```

Import relativo só entre arquivos da mesma pasta. Subir de nível com `../../` é
sinal de que o arquivo está no lugar errado.

---

## 6. Composição da raiz

### Ordem dos providers

Aninhados em ordem fixa, do mais externo para o mais interno:

```
QueryClientProvider      (cache; precisa envolver tudo que busca dado)
  LanguageProvider       (t() usado por qualquer componente abaixo)
    ThemeProvider        (classe dark no html)
      TooltipProvider    (contexto dos primitivos)
        <ProvidersDeDominio>
          Toaster        (irmao do Router, para o toast sobreviver a troca de tela)
          Router
```

A ordem não é arbitrária: quem é consumido por mais gente fica mais fora. O
`Toaster` é irmão do `Router`, e não filho de uma tela, para a notificação
sobreviver à navegação.

| Provider | Fornece |
|---|---|
| `QueryClientProvider` | Cache e mutações do React Query |
| `LanguageProvider` | `useLanguage()` com `t`, `lang`, `setLang` e o alternador de idioma |
| `ThemeProvider` | Tema claro e escuro (next-themes) e o alternador de tema |
| `TooltipProvider` | Contexto dos tooltips dos primitivos |
| Providers de domínio | Estado transversal do produto (tarefas em segundo plano, carrinho, sessão de edição) |

### Rota protegida

`ProtectedRoute` é um componente do próprio arquivo de rotas e resolve três
coisas num lugar só: spinner enquanto a sessão carrega, redirecionamento sem
usuário e restrição por papel. **Nenhuma página checa autenticação por conta
própria**: se cada tela checar, uma delas vai esquecer.

```tsx
<Switch>
  {/* Do mais especifico para o mais generico: o Switch casa a primeira. */}
  <Route path="/admin/item/:id/detalhe" component={() => <ProtectedRoute><ItemDetalhe /></ProtectedRoute>} />
  <Route path="/admin/item/:id"         component={() => <ProtectedRoute><Item /></ProtectedRoute>} />
  <Route path="/admin"                  component={() => <ProtectedRoute><Painel /></ProtectedRoute>} />
  <Route path="/"                       component={Entrada} />
  <Route component={NaoEncontrado} />
</Switch>
```

### Estado de navegação na URL, não em memória

Aba ativa, filtro e tela de origem vão para a query string. Sem isso o botão
voltar erra o destino depois de um recarregamento ou de uma troca de tela no meio
do caminho.

| Parâmetro | Serve para |
|---|---|
| `?tab=` | Aba ativa, gravada com `history.replaceState` na troca e restaurada ao voltar de uma tela aberta de dentro dela |
| `?from=` | Tela por onde o item foi aberto, para o voltar acertar a origem |

Quando o parâmetro tem regra (subpágina sobe para o pai levando o parâmetro
adiante, página de topo volta para a origem, sem origem volta para o escopo),
essa regra vive num módulo único de `lib/`, montada e lida só ali. Espalhar a
montagem da URL pelas telas produz destinos divergentes para o mesmo botão.

---

## 7. Identidade visual

### 7.1 Princípio

O sistema é definido por **tokens semânticos**, não por cores literais. A tela
pede `bg-card`, não `bg-white`. Trocar a identidade do produto é trocar os
valores de um arquivo, sem tocar em componente nenhum.

O padrão de referência é monocromático (preto, branco e cinzas), com o destaque
vindo de tipografia, espaçamento e contraste, sem cor de marca colorida e sem
brilho azul no anel de foco. Num projeto de outra marca, troque os valores
mantendo **os nomes dos tokens e a estrutura de pares**. O que se transporta é o
sistema, não a cor.

### 7.2 Conjunto de tokens

Definidos em `client/src/index.css` como HSL sem a função `hsl()`, no formato
`H S% L%`, para o Tailwind poder aplicar opacidade (`bg-card/50`).

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

:root {
  --font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
               "Helvetica Neue", Arial, sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas,
               "Liberation Mono", "Courier New", monospace;

  /* Tema claro */
  --background: 0 0% 98%;          /* fundo da pagina */
  --foreground: 0 0% 7%;           /* texto */

  --card: 0 0% 100%;
  --card-foreground: 0 0% 7%;

  --popover: 0 0% 100%;
  --popover-foreground: 0 0% 7%;

  --primary: 0 0% 9%;              /* acao principal e estado ativo */
  --primary-foreground: 0 0% 98%;

  --secondary: 0 0% 94%;
  --secondary-foreground: 0 0% 15%;

  --muted: 0 0% 90%;
  --muted-foreground: 0 0% 45%;

  --accent: 0 0% 14%;
  --accent-foreground: 0 0% 98%;

  --destructive: 0 72% 51%;
  --destructive-foreground: 0 0% 98%;

  --border: 0 0% 88%;
  --input: 0 0% 88%;
  --ring: 0 0% 20%;                /* anel de foco, sem brilho azul */

  --radius: 0.75rem;
}

/* Tema escuro: inverte primario e fundo mantendo a mesma familia de matizes.
   Nao e uma segunda paleta, e a mesma invertida. */
.dark {
  --background: 0 0% 4%;
  --foreground: 0 0% 93%;

  --card: 0 0% 7%;
  --card-foreground: 0 0% 93%;

  --popover: 0 0% 9%;
  --popover-foreground: 0 0% 93%;

  --primary: 0 0% 93%;             /* claro sobre fundo escuro */
  --primary-foreground: 0 0% 4%;

  --secondary: 0 0% 11%;
  --secondary-foreground: 0 0% 80%;

  --muted: 0 0% 13%;
  --muted-foreground: 0 0% 50%;

  --accent: 0 0% 18%;
  --accent-foreground: 0 0% 93%;

  --destructive: 0 55% 40%;        /* mais sobrio no escuro */
  --destructive-foreground: 0 0% 93%;

  --border: 0 0% 14%;
  --input: 0 0% 14%;
  --ring: 0 0% 55%;
}

/* Espelho de :root como CLASSE, para uma subarvore forcar o claro mesmo com
   .dark num ancestral. Serve a modo apresentacao, impressao ou preview. */
.light {
  /* mesmos valores de :root */
}
```

Três decisões que valem carregar:

- **Todo token de fundo tem o par `-foreground`.** É isso que garante contraste
  sem ninguém escolher cor de texto na tela.
- **O tema escuro inverte primário e fundo** mantendo a mesma família de matizes.
- **`.light` existe como classe**, além de `:root`. Como a paleta inteira é
  redefinida por classe, um bloco que precisa ser escuro nos dois temas só
  carrega `dark` mais `style={{ colorScheme: "dark" }}` (o `colorScheme` acerta a
  barra de rolagem e o cursor dos campos internos). O conteúdo continua escrito em
  `bg-card` e `text-foreground`, sem cor fixa, e o que entrar por slot herda a
  mesma paleta. Reserve a tática para superfícies que imitam outra coisa, como um
  terminal ou um console; o resto da interface segue o tema do usuário.

Uma tela que precisa ignorar a preferência global (uma tela de entrada, um modo
apresentação) recebe uma classe própria com os mesmos valores do tema desejado,
mais `background-color` e `color` em `!important` e `color-scheme`.

### 7.3 Ponte com o Tailwind

```ts
// tailwind.config.ts
import type { Config } from "tailwindcss";

export default {
  darkMode: ["class"],
  content: ["./client/index.html", "./client/src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {
      screens: {
        // `sm` (640px) e largo demais para decidir o que cabe num celular: entre
        // 360px e 430px a diferenca ja e de um botao com rotulo a mais. `xs`
        // cobre esse degrau (celular estreito contra celular largo).
        xs: "420px",
      },
      borderRadius: {
        lg: ".5625rem", /* 9px */
        md: ".375rem",  /* 6px */
        sm: ".1875rem", /* 3px */
      },
      colors: {
        background: "hsl(var(--background) / <alpha-value>)",
        foreground: "hsl(var(--foreground) / <alpha-value>)",
        border: "hsl(var(--border) / <alpha-value>)",
        input: "hsl(var(--input) / <alpha-value>)",
        ring: "hsl(var(--ring) / <alpha-value>)",
        card: {
          DEFAULT: "hsl(var(--card) / <alpha-value>)",
          foreground: "hsl(var(--card-foreground) / <alpha-value>)",
        },
        popover: {
          DEFAULT: "hsl(var(--popover) / <alpha-value>)",
          foreground: "hsl(var(--popover-foreground) / <alpha-value>)",
        },
        primary: {
          DEFAULT: "hsl(var(--primary) / <alpha-value>)",
          foreground: "hsl(var(--primary-foreground) / <alpha-value>)",
        },
        secondary: {
          DEFAULT: "hsl(var(--secondary) / <alpha-value>)",
          foreground: "hsl(var(--secondary-foreground) / <alpha-value>)",
        },
        muted: {
          DEFAULT: "hsl(var(--muted) / <alpha-value>)",
          foreground: "hsl(var(--muted-foreground) / <alpha-value>)",
        },
        accent: {
          DEFAULT: "hsl(var(--accent) / <alpha-value>)",
          foreground: "hsl(var(--accent-foreground) / <alpha-value>)",
        },
        destructive: {
          DEFAULT: "hsl(var(--destructive) / <alpha-value>)",
          foreground: "hsl(var(--destructive-foreground) / <alpha-value>)",
        },
        // Estado discreto: significa a mesma coisa nos dois temas, entao fica
        // fora da paleta de tema, como cor fixa nomeada.
        status: {
          online: "rgb(34 197 94)",
          away: "rgb(245 158 11)",
          busy: "rgb(239 68 68)",
          offline: "rgb(156 163 175)",
        },
      },
      fontFamily: {
        sans: ["var(--font-sans)"],
        mono: ["var(--font-mono)"],
      },
      keyframes: {
        "accordion-down": { from: { height: "0" }, to: { height: "var(--radix-accordion-content-height)" } },
        "accordion-up": { from: { height: "var(--radix-accordion-content-height)" }, to: { height: "0" } },
      },
      animation: {
        "accordion-down": "accordion-down 0.2s ease-out",
        "accordion-up": "accordion-up 0.2s ease-out",
      },
    },
  },
  plugins: [require("tailwindcss-animate"), require("@tailwindcss/typography")],
} satisfies Config;
```

O `<alpha-value>` é o que permite `bg-primary/10`. Sem ele, toda transparência
precisaria de um token novo.

### 7.4 Tipografia

- Pilha de sistema no `--font-sans`, aplicada ao `body`. Sem webfont por padrão:
  economiza o carregamento e nunca há salto de layout.
- `--font-mono` aplicada a `code` e `pre`.
- Cabeçalhos `h1` a `h6` recebem `font-semibold tracking-tight` na camada base,
  então nenhuma tela repete isso.
- `font-feature-settings: "ss01","ss02","cv01","cv02"` no `body` liga as
  alternativas estilísticas das fontes de sistema que as têm.

```css
@layer base {
  body {
    @apply bg-background text-foreground antialiased font-sans;
    font-feature-settings: "ss01", "ss02", "cv01", "cv02";
  }
  code, pre { font-family: var(--font-mono); }
  h1, h2, h3, h4, h5, h6 { @apply font-semibold tracking-tight; }
}
```

### 7.5 Raio de borda

`--radius` base de `0.75rem`, e o Tailwind deriva `lg` 9px, `md` 6px, `sm` 3px.
Um valor só governa a forma de todos os primitivos.

### 7.6 Utilitários visuais próprios

Ficam em `index.css`, cada um com comentário explicando o defeito que evita.

```css
/* Vidro: superficie translucida sobre conteudo que rola por baixo. */
.glass      { @apply bg-background/80 backdrop-blur-md border border-border shadow-sm; }
.glass-card { @apply bg-card/50 backdrop-blur-sm border border-border shadow-lg rounded-2xl; }

/* Altura da janela realmente VISIVEL. No celular 100vh (o h-screen do Tailwind)
   inclui a area atras das barras dinamicas do navegador: uma tela de altura fixa
   montada com h-screen fica mais alta que o visivel e a PAGINA INTEIRA passa a
   rolar por baixo dessas barras, o header sai de cena e sobram dois scrolls.
   100dvh acompanha a barra em tempo real; o 100vh acima fica como reserva para
   navegador sem suporte a unidade dinamica. */
.h-viewport { height: 100vh; height: 100dvh; }

/* Barra de rolagem discreta. */
::-webkit-scrollbar { width: 8px; height: 8px; }
::-webkit-scrollbar-track { @apply bg-transparent; }
::-webkit-scrollbar-thumb {
  @apply bg-muted-foreground/20 rounded-full hover:bg-muted-foreground/40 transition-colors;
}
```

Dois utilitários de pista de clique valem o transporte, porque resolvem um
problema real de botão `ghost` em barra de navegação, que sem borda não parece
clicável:

```css
@property --nav-outline-angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}

.nav-hover-border, .nav-anim-outline { position: relative; }

/* Borda simples: a pista universal. Sem @property e sem conic-gradient, entao
   nunca pode virar um gradiente pela metade parado na tela. currentColor mantem
   a borda legivel em qualquer tema e qualquer variante de botao. */
.nav-hover-border::before,
.nav-anim-outline::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  border: 1px solid currentColor;
  opacity: 0;
  transition: opacity 0.15s ease;
  pointer-events: none;
}
.nav-hover-border:hover::before,
.nav-hover-border:focus-visible::before,
.nav-anim-outline:hover::before,
.nav-anim-outline:focus-visible::before { opacity: 0.5; }

/* Luz que percorre o contorno: SO no nav-anim-outline, so onde o navegador anima
   o angulo e so se o usuario nao pediu menos movimento. Em qualquer outro caso
   este bloco e ignorado e sobra a borda simples acima. */
@supports at-rule(@property) {
  @media (prefers-reduced-motion: no-preference) {
    .nav-anim-outline::after {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: inherit;
      padding: 1.5px;
      background: conic-gradient(from var(--nav-outline-angle),
        transparent 0deg, currentColor 60deg, transparent 130deg, transparent 360deg);
      -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
      -webkit-mask-composite: xor;
              mask-composite: exclude;
      opacity: 0;
      transition: opacity 0.2s ease;
      pointer-events: none;
    }
    .nav-anim-outline:hover::after,
    .nav-anim-outline:focus-visible::after {
      opacity: 0.85;
      animation: nav-outline-spin 1.6s linear infinite;
    }
  }
}
@keyframes nav-outline-spin { to { --nav-outline-angle: 360deg; } }
```

Uso: `.nav-hover-border` nos botões de destino da barra; `.nav-anim-outline` nos
botões de preferência e de conta (idioma, tema, perfil, sair). A divisão de papéis
é o que evita a barra inteira piscando.

Também moram em `index.css`: escopo de conteúdo renderizado a partir de markdown
ou de editor rico (`.markdown-content`, `.rich-text-field`) e os ajustes de
biblioteca de terceiro que insistem em cor própria. Todos escritos com
`hsl(var(--token))`, nunca com hex.

### 7.7 Onde reaproveitar e o que nunca escrever à mão

| Preciso de | Use | Nunca use |
|---|---|---|
| Fundo de página | `bg-background` | `bg-white`, `bg-zinc-950`, hex |
| Texto principal | `text-foreground` | `text-black`, `text-white` |
| Texto secundário | `text-muted-foreground` | `text-gray-500` |
| Cartão ou painel | `bg-card` mais `border-border` | `bg-white shadow` |
| Faixa ou cabeçalho de grupo | `bg-secondary` ou `bg-muted/30` | cinza fixo |
| Ação principal | `bg-primary text-primary-foreground` | cor de marca solta |
| Ação destrutiva | `variant="destructive"` ou `text-destructive` | `text-red-600` |
| Anel de foco | `focus-visible:ring-ring` | `ring-blue-500` |

Cores semânticas fora da paleta são a **única** exceção ao monocromático, e
sempre em par claro e escuro:

| Sentido | Classe |
|---|---|
| Sucesso, concluído | `text-emerald-600 dark:text-emerald-400` |
| Atenção, em andamento | `text-amber-600 dark:text-amber-500` |
| Erro | `text-red-500` |
| Categoria de item (selo) | `bg-<cor>-500/10 text-<cor>-600` |

Fundo translúcido de destaque segue `bg-<cor>-50/50 dark:bg-<cor>-950/20` com
borda `border-<cor>-300/40 dark:border-<cor>-800/40`.

### 7.8 Escala de espaçamento e forma

Valores de referência, para as telas não divergirem entre si:

| Elemento | Padrão |
|---|---|
| Container de página | `container max-w-7xl mx-auto px-4 sm:px-6` |
| Padding vertical do conteúdo | `py-8 sm:py-12` |
| Altura da barra de navegação | `h-16`, ou `min-h-16` quando pode quebrar linha |
| Padding de cartão | `p-3.5 sm:p-5` em item de lista, `p-4` em painel |
| Espaço entre itens de lista | `space-y-3` |
| Espaço entre selos | `gap-1.5 sm:gap-2` |
| Raio de cartão | `rounded-xl`, ou `rounded-2xl` em bloco grande |
| Borda de cartão | `border-border/60` |
| Título de página | `text-2xl sm:text-3xl font-bold tracking-tight` |
| Título de seção | `text-lg font-semibold` |
| Texto de apoio | `text-sm text-muted-foreground` |
| Texto de selo | `text-[11px] sm:text-xs` |

### 7.9 Escolha de componente visual

| Preciso de | Use |
|---|---|
| Botão, entrada, seleção, diálogo, aba, tabela, menu | `@/components/ui/*` |
| Selo de estado | `<Badge variant="outline" \| "secondary" \| "default" \| "destructive">` |
| Carregando conteúdo | `<Skeleton />` |
| Carregando ação | ícone de spinner com `animate-spin` |
| Formulário em sobreposição | `Dialog` |
| Confirmar ação destrutiva | `AlertDialog` |
| Menu de ações | `DropdownMenu` |
| Painéis lado a lado ajustáveis | primitivo de painéis redimensionáveis |
| Ícone | biblioteca de ícones, nunca emoji |

**Não edite um primitivo de `ui/` para atender uma tela.** Passe `className`:
eles usam `cn()`, que é `twMerge` e desempata classes conflitantes. Editar o
primitivo muda todas as telas de uma vez, e quem fez a mudança não vê o efeito
nas outras.

```ts
// lib/utils.ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

---

## 8. Responsividade como requisito

Mobile é critério de aceitação, não polimento. Uma tela que só funciona no
desktop está incompleta, não "pendente de ajuste".

### 8.1 O contrato de 360px

Toda tela cumpre isto em 360px de largura:

1. **A página nunca rola na horizontal.**
   `document.documentElement.scrollWidth` igual a `window.innerWidth`. Scroll
   horizontal só dentro de um container que o justifique (matriz, bloco de
   código, tabela larga por natureza), nunca no `body`.
2. **Nada cortado nem sobreposto.** Título, ações e status coexistem: se não
   cabem numa linha, empilham ou vão para um menu.
3. **Alvo de toque de 36px ou mais.** Botões `size="icon"` já entregam isso; não
   reduza abaixo disso no celular.
4. **O header da página é prioritário.** Nenhum cabeçalho preso interno passa por
   cima dele.
5. **Sem texto essencial abaixo de 11px.** Encurte o texto em vez de diminuir a
   fonte.

### 8.2 Breakpoints e regra de decisão

| Nome | Mínimo | Quando usar |
|---|---|---|
| (base) | 0 | Celular em pé. **É o padrão: escreva o mobile primeiro** |
| `xs` | 420px | Celular largo. Um rótulo a mais que não cabe em 360px |
| `sm` | 640px | Celular em paisagem, tablet pequeno |
| `md` | 768px | Fronteira entre compacto e completo |
| `lg` | 1024px | Desktop. Rótulo ao lado do ícone |
| `xl` | 1280px | Desktop largo. Informação opcional |

- `md` separa header compacto (com menu de mais ações) de header completo.
- `sm` separa cartão empilhado de linha de tabela.
- `lg` separa ícone sozinho de ícone com rótulo.

### 8.3 Orientação da janela não é preferência do usuário

Um hook `use-viewport` expõe o viewport de forma reativa, acompanhando
redimensionamento e rotação do aparelho, sem recarregar:

```ts
const { width, height, isMobile, isPortrait, splitDirection } = useViewport();
```

`splitDirection` vale `"vertical"` em retrato e `"horizontal"` em paisagem. Ele
existe porque dividir um celular em pé em duas colunas deixa cada painel com
menos de 200px, o que é inutilizável. Quem decide a direção é o formato da
janela, não um seletor na interface.

Três detalhes de implementação que importam:

- a leitura é **síncrona** no evento, sem `requestAnimationFrame`: com rAF a
  atualização fica presa enquanto a aba não compõe quadros, e a tela aparece com
  a divisão errada ao voltar para o primeiro plano;
- há uma **segunda leitura 150ms após `orientationchange`**, porque parte dos
  navegadores móveis ainda reporta as dimensões antigas durante o evento;
- o estado **mantém a mesma referência** quando nada mudou, para o teclado
  virtual não remontar os painéis a cada abertura.

### 8.4 Tela de altura fixa: nunca `h-screen`

```tsx
<div className="h-viewport overflow-hidden flex flex-col bg-background">
  <header data-page-header className="shrink-0 ...">...</header>
  {/* min-h-0 e obrigatorio: sem ele o flex-1 se recusa a encolher abaixo do
      conteudo e empurra a altura da raiz, recriando o scroll externo. */}
  <main className="flex-1 min-h-0 overflow-hidden">...</main>
</div>
```

| Classe | Papel |
|---|---|
| `h-viewport` na raiz | A tela tem exatamente a altura visível |
| `overflow-hidden` na raiz | A página não rola; só os painéis internos |
| `min-h-0` no `main` | O `main` encolhe, em vez de esticar a raiz |

Os três trabalham juntos e nenhum é dispensável.

### 8.5 Padrões prontos

#### Header compacto com menu de mais ações

```tsx
<header data-page-header className="px-2 sm:px-4 py-2 sm:py-3 flex items-center gap-2">
  {/* min-w-0 mais flex-1: sem eles o titulo com truncate nao encolhe e
      empurra as acoes para fora da tela. */}
  <div className="flex items-center gap-2 min-w-0 flex-1">
    <BotaoVoltar />
    <div className="min-w-0">
      <h1 className="text-sm sm:text-base truncate">{titulo}</h1>
      <Badge className="shrink-0 max-w-[45vw] truncate">{subtitulo}</Badge>
    </div>
  </div>

  <div className="flex items-center gap-1.5 sm:gap-2 shrink-0">
    {/* Acoes completas a partir de md */}
    <div className="hidden md:flex items-center gap-2">{acoesCompletas}</div>

    {/* A acao principal fica visivel em qualquer largura */}
    <AcaoPrincipal />

    {/* O resto vai para o menu compacto abaixo de md */}
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline" size="icon" className="h-9 w-9 md:hidden">
          <MoreVertical className="w-4 h-4" />
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end" className="w-56">
        {resto}
        <PreferencesMenuItems />
      </DropdownMenuContent>
    </DropdownMenu>
  </div>
</header>
```

O `data-page-header` é um gancho de medição para quem precisa calcular altura
útil. Mantenha-o mesmo que a tela atual não use.

#### Preferências como itens de menu

Alternadores de idioma e tema são dropdowns completos e não podem virar item de
outro dropdown. Tenha um componente que os renderize como **itens** de um menu já
aberto, para usar onde não cabem dois botões só de preferência.

#### Layout compartilhado de duas áreas

Quando duas telas mostram o mesmo par de áreas (enunciado e resposta, formulário
e preview, lista e detalhe), o layout vive num componente único que concentra a
divisão por orientação, o recolher de uma das áreas e o modo de página única:

```tsx
const { viewMode, toggleViewMode } = useViewMode("chave_no_localStorage");

<LayoutDuasAreas
  viewMode={viewMode}
  primariaAberta={aberta}
  onPrimariaOpenChange={setAberta}
  labels={{ titulo, recolher, mostrar }}
  toolbar={<FaixaOpcional />}
  primaria={<ConteudoRolavel />}
  secundaria={<ConteudoPrincipal />}
/>
```

Dois modos, escolhidos pelo usuário e guardados por navegador:

| Modo | Comportamento |
|---|---|
| `split` | Painéis redimensionáveis. A direção vem de `splitDirection` |
| `page` | Scroll único, uma área acima da outra |

No conteúdo passado por slot, **não** use `h-full` para centralizar: no modo
`page` a altura do container é o conteúdo e `h-full` resolve para zero. Use
`min-h-[40vh]`.

Faixa de ações dentro de um painel recebe `sticky` **da tela**, não decide
sozinha:

| Situação | Faixa |
|---|---|
| Colunas (paisagem, janela larga) | Fixa no topo da rolagem do painel |
| Empilhado (retrato), página única | Rola junto com o conteúdo |

No empilhado a faixa fixa roubaria altura de um painel curto; na corrida, a faixa
de um item passaria por cima do seguinte. Margens negativas de uma faixa fixa
(`-mx-4 -mt-4` mais `-top-4`) casam com o padding de 16px do painel: ao mudar o
padding, mude as duas coisas juntas.

#### Tabela que vira cartão

```css
/* Tabela com muitas colunas (nome mais dados mais varios botoes) nao cabe numa
   tela de 375px: o wrapper do <Table> ganha scroll horizontal e o conteudo
   prioritario sai da tela. Com .table-stacked cada linha vira um cartao
   empilhado abaixo de md e volta a ser <tr> a partir dele. */
@media (max-width: 767px) {
  .table-stacked thead { display: none; }
  .table-stacked tr {
    display: flex; flex-wrap: wrap; align-items: center;
    gap: 0.375rem 0.5rem; padding: 0.875rem;
  }
  .table-stacked td { display: block; padding: 0; width: auto; }
  /* O titulo usa o que sobra da linha do checkbox e pode quebrar em 2 linhas. */
  .table-stacked td.cell-title { flex: 1 1 60%; min-width: 0; overflow-wrap: anywhere; }
  /* Acoes numa faixa propria, a esquerda para o polegar alcancar. */
  .table-stacked td.cell-actions { flex: 1 1 100%; margin-top: 0.25rem; }
  .table-stacked td.cell-actions > * { justify-content: flex-start; flex-wrap: wrap; }
}
```

```tsx
<Table className="table-stacked">
  <TableHeader>...</TableHeader>   {/* escondido no celular */}
  <TableBody>
    <TableRow>
      <TableCell><Checkbox /></TableCell>
      <TableCell className="cell-title">{nome}</TableCell>
      <TableCell>{dadoCurto}</TableCell>
      <TableCell className="hidden md:table-cell">{dadoSecundario}</TableCell>
      <TableCell className="cell-actions">{botoes}</TableCell>
    </TableRow>
  </TableBody>
</Table>
```

| Marcador | Efeito no celular |
|---|---|
| `cell-title` | Ocupa o resto da linha, quebra em mais de uma linha |
| `cell-actions` | Desce para uma faixa própria, botões à esquerda |
| `hidden md:table-cell` | Coluna secundária sai de cena |

#### Item de lista: empilhar em vez de dividir ao meio

Título à esquerda e status à direita deixa o título com menos de 150px em 375px.

```tsx
<div className="flex-1 min-w-0 flex flex-col gap-2 sm:flex-row sm:items-center sm:gap-4">
  <div className="min-w-0 sm:flex-1">
    <h3 className="break-words line-clamp-2 sm:line-clamp-none sm:truncate">{titulo}</h3>
    <div className="flex items-center gap-1.5 flex-wrap mt-1.5">{selos}</div>
  </div>
  <div className="flex items-center gap-2 shrink-0">{status}</div>
</div>
```

#### Cabeçalho de grupo com controles

```tsx
<div className="flex flex-wrap items-center gap-2 p-3">
  <div className="flex flex-wrap items-center gap-2 min-w-0 basis-full sm:basis-auto sm:flex-1">
    <span className="truncate min-w-[6rem]">{nome}</span>
    {distintivos}
  </div>
  <div className="w-full sm:w-auto sm:ml-auto flex items-center gap-x-3 gap-y-2 flex-wrap justify-end">
    {controles}
  </div>
</div>
```

O piso `min-w-[6rem]` no nome é o que faz o `flex-wrap` interno valer: sem ele o
nome encolhe até uma letra e os distintivos nunca descem de linha, porque quem
cede espaço é sempre o item flexível.

#### Abas que não caibam numa linha

```tsx
{/* Grid de 3 colunas em duas linhas */}
<TabsList className="grid w-full h-auto grid-cols-3 gap-1 md:h-10 md:grid-cols-5 md:gap-0">

{/* Ou quebra livre */}
<TabsList className="flex-wrap h-auto">
```

Nas duas, o gatilho recebe `min-w-0`, o ícone `shrink-0` e o rótulo vai dentro de
`<span className="truncate">`.

#### Barra de ferramentas densa

```tsx
<div className="py-2 min-h-16 flex flex-wrap items-center justify-between gap-x-2 gap-y-1.5">
  <div className="flex items-center gap-2 sm:gap-3 flex-wrap min-w-0">{grupoEsquerdo}</div>
  <div className="flex items-center gap-1.5 sm:gap-2 flex-wrap ml-auto">{grupoDireito}</div>
</div>
```

**Nunca combine altura fixa com `flex-wrap`.** Uma versão com
`lg:h-16 lg:flex-nowrap` proíbe os dois grupos de quebrar entre si acima de
1024px, mas cada grupo mantém o `flex-wrap` próprio: em largura intermediária um
grupo quebra em duas linhas dentro de uma caixa de 64px e transborda por cima do
conteúdo da página. O defeito aparece em toda a faixa de largura, não num ponto
isolado. `min-h-16` dá o piso de 64px quando tudo cabe numa linha e deixa a barra
crescer quando não cabe.

Barra assim precisa de rótulos que saiam de cena antes de forçar a quebra. Regra
prática: ação principal com rótulo desde `sm`, ações de apoio a partir de `lg`,
as menos usadas só em `xl`. Todas com `title`, que é o que sustenta o modo
só-ícone. Quando nem isso basta, o caminho é o menu de mais ações, não empurrar
rótulos para `2xl`.

#### Cabeçalho preso dentro de container rolável

Um `sticky` com `z-30` dentro de uma tabela compete com o `z-10` do header da
página e passa por cima dele. A correção é local:

```tsx
<div className="isolate rounded-xl border overflow-auto max-h-[70vh]">
```

`isolate` cria contexto de empilhamento próprio, e os z-index internos passam a
valer só ali dentro. **Nunca** resolva isso subindo o z-index do header da
página.

#### Coluna fixa de nomes em matriz

Coluna de nomes com `min-w-[180px]` e `whitespace-nowrap` toma quase a tela toda
e não sobra espaço para os dados. Limite e trunque no celular, jogando o nome
completo no `title`:

```tsx
className="w-[108px] min-w-[108px] max-w-[108px] px-2 sm:w-auto sm:min-w-[180px] sm:max-w-none sm:px-4"
```

E o padding das células de dados cai para `px-2 py-2` no celular
(`sm:px-4 sm:py-3`), para caberem mais colunas.

### 8.6 Antipadrões

| Não faça | Faça |
|---|---|
| `flex items-center justify-between` sem `min-w-0` no bloco de texto | `min-w-0 flex-1` no texto, `shrink-0` nas ações |
| Largura fixa acima de 320px sem prefixo | `w-full sm:w-[220px]` |
| `px-6` fixo no container | `px-4 sm:px-6` |
| `text-3xl` fixo em título de página | `text-2xl sm:text-3xl` |
| Fila de botões `size="lg"` sem quebra | `flex-wrap` e `w-full sm:w-auto` |
| Subir o z-index do header para vencer uma tabela | `isolate` no container da tabela |
| `h-full` para centralizar em container de altura automática | `min-h-[40vh]` |
| Esconder a ação principal num menu | Principal sempre visível, o resto no menu |
| Deixar o usuário escolher a direção da divisão | `splitDirection` decide |
| `h-screen` em tela de altura fixa | `h-viewport` mais `overflow-hidden` na raiz |
| `flex-1` sem `min-h-0` em container de altura fixa | `flex-1 min-h-0` |
| Altura fixa (`h-16`) em container `flex-wrap` | `min-h-16`: quem quebra precisa poder crescer |
| Faixa de ações fixa dentro de painel empilhado | Rolar junto com o conteúdo em retrato |
| `ml-auto` em título de `Sheet` ou `Dialog` sem reservar a faixa do botão fechar | `pr-8` na linha do título: o `X` é absoluto e fica por cima do que encostar na borda |

### 8.7 Como verificar

Manual, no navegador:

1. ferramentas de desenvolvedor em modo dispositivo, 360x800;
2. confirme que a página não rola na horizontal;
3. nas telas de altura fixa, confirme que a página não rola na vertical e que o
   header não sai de cena ao rolar um painel interno;
4. gire para 800x360 e confirme que a divisão virou colunas **sem recarregar**;
5. repita nos dois temas.

O passo 3 precisa de aparelho ou emulação com barra dinâmica para valer: no
desktop `100vh` e a altura visível coincidem, e o defeito de `h-screen` não
aparece.

Automático, no console, para achar o culpado de um scroll horizontal:

```js
document.querySelectorAll('body *').forEach(el => {
  const r = el.getBoundingClientRect();
  if (r.width > 0 && r.right > innerWidth + 1) console.log(el, Math.round(r.right));
});
```

Verificação de que a página está limpa nos dois eixos (a segunda condição vale só
para tela de altura fixa):

```js
document.documentElement.scrollWidth === window.innerWidth &&
  document.documentElement.scrollHeight <= window.innerHeight
```

---

## 9. Granularidade e antiduplicação

Este é o capítulo que evita o modo mais comum de degradação: cada alteração
acrescenta um componente parecido com um que já existia, e a base cresce sem
ficar mais capaz.

### 9.1 Decida o lugar antes de escrever

| O que estou criando | Vai em | Nome |
|---|---|---|
| Tela com rota | `pages/` | `PascalCase.tsx`, export default |
| Componente de domínio reutilizável | `components/` | `PascalCase.tsx`, export nomeado |
| Peça de uma área específica | `components/<area>/` | `PascalCase.tsx` |
| Primitivo de UI | `components/ui/` | `kebab-case.tsx` |
| Acesso a dados | `hooks/` | `use-kebab-case.ts` |
| Estado de ambiente ou navegador | `hooks/` | `use-kebab-case.ts` |
| Função pura, sem React | `lib/` | `kebab-case.ts` |
| Tipo usado nos dois lados | `shared/` | `kebab-case.ts` |
| Modelo de banco | `server/models/` | `PascalCase.ts` |
| Regra de negócio do servidor | `server/services/` | `kebab-case.ts` |

### 9.2 Ordem obrigatória de busca antes de criar

1. `components/ui/` tem o primitivo?
2. `components/` tem o componente de domínio?
3. `hooks/` tem o acesso a dados? Quase todo recurso já tem família de hooks.
4. `lib/` tem a função pura?

Só depois de as quatro buscas falharem, crie. Se o que existe está a 80% do que
você precisa, **estenda com uma prop** em vez de duplicar.

Sinais de que você está duplicando:

- o arquivo novo teria mais de metade do corpo igual a um existente;
- você copiou um bloco de JSX de outra tela e trocou dois rótulos;
- o nome que você quer dar é o nome de um arquivo existente com um sufixo
  (`ItemCard2`, `HeaderMobile`, `NovaMatriz`).

### 9.3 Quando extrair um componente

Extraia quando **ao menos duas** destas forem verdade:

- o bloco aparece em duas ou mais telas;
- o bloco passa de 80 linhas de JSX;
- o bloco tem estado próprio que o resto da tela não usa;
- o bloco tem uma regra de layout que precisa ser igual em todo lugar.

**Não** extraia só porque o arquivo é grande. Uma página de 2000 linhas é
aceitável quando o conteúdo é uma sequência de diálogos e abas daquela tela
específica. Extração cega gera indireção sem reuso: o leitor passa a pular entre
cinco arquivos para entender uma tela.

Ao precisar reduzir uma página grande, extraia **os diálogos**, não fatie por
número de linhas.

### 9.4 Tamanhos de referência

| Unidade | Referência | Quando revisar |
|---|---|---|
| Componente reutilizável | até 300 linhas | acima de 400, procure duas responsabilidades |
| Página | até 1000 linhas | acima disso, extraia os diálogos |
| Hook | até 150 linhas | acima disso, separe query de mutação |
| Função | até 50 linhas | acima disso, nomeie os passos intermediários |
| Props de um componente | até 8 | acima disso, agrupe em objeto (`labels`, `config`) |

### 9.5 Padrões de composição

| Padrão | Para que |
|---|---|
| Objeto de rótulos (`labels`) | O componente não importa o i18n; a tela injeta os textos. Mantém o componente reusável entre contextos com vocabulário diferente |
| Slots como `ReactNode` | Layout compartilhado com conteúdo específico de cada tela |
| Constante de layout compartilhada | Duas peças lado a lado que precisam da mesma medida. Vive num `layout.ts` da subpasta |
| Hook de estado com persistência | Preferência guardada por navegador (modo de visualização, grupos recolhidos) |
| Registry central em `shared/` | Fonte única para enum, rótulo, config e comportamento de uma família |
| Renderer por tipo | Um `switch` por tipo, em vez de `if` espalhado pelas telas |

O par registry mais renderer é o que faz o sistema crescer sem custo crescente.

```ts
// shared/tipos-de-item.ts
export const TIPOS_DE_ITEM = ["simples", "composto", "externo"] as const;
export type TipoDeItem = (typeof TIPOS_DE_ITEM)[number];

export const REGISTRY: Record<TipoDeItem, {
  rotulo: string;
  temAnexo: boolean;
  configPadrao: unknown;
}> = { /* ... */ };

// Predicado do registry, em vez de comparar com valor literal na tela.
export const itemAceitaAnexo = (t: TipoDeItem) => REGISTRY[t].temAnexo;
```

Ao adicionar uma variante de uma família (um tipo, um idioma, uma categoria),
**mexa no registry**, nunca num `if` de tela. O registry entrega enum, rótulo e
configuração; o renderer tem um caso por tipo; os seletores leem a lista sozinhos.
O que não é automático são os `if` que perguntam "é desta natureza?": prefira um
predicado do registry a comparar com um valor literal.

Quando uma variante tem um dado que poderia morar em dois lugares (no item ou na
config do item), decida **um** e documente. Dois lugares para a mesma informação
viram dois valores divergentes na mesma tela.

### 9.6 Roteiros de alteração comuns

Ter o roteiro escrito é o que impede que a quinta alteração do mesmo tipo saia
diferente das quatro anteriores.

**Adicionar uma tela**

1. Página em `pages/`, export default.
2. Rota no arquivo de rotas, na posição correta de especificidade, dentro de
   `ProtectedRoute` se exigir sessão.
3. Header seguindo o padrão da seção 8.5, com `data-page-header`.
4. Textos em todos os dicionários de i18n.
5. Linhas novas no inventário de componentes e no mapa de telas da documentação.

**Adicionar uma variante de família (tipo, idioma, categoria)**

1. Entrada no registry de `shared/`, com rótulo e config.
2. Um caso em cada renderer que trata a família.
3. Rótulos nos dicionários.
4. Atualize a tabela da documentação.

**Adicionar um campo persistido**

1. Campo no schema Zod de `shared/`.
2. Campo no schema do banco em `server/models/`.
3. Propague na leitura e na escrita da abstração de storage, inclusive no caminho
   de fallback.
4. Rota e contrato em `shared/routes.ts`.
5. Atualize a documentação do banco.

---

## 10. Comentários

O padrão é comentar **a decisão e o defeito que ela evita**, não o que a linha
faz. Quem lê o código já vê o que ele faz; o que não se recupera é por que está
daquele jeito.

```tsx
// Ruim: narra o codigo.
// Define o padding para 2 no mobile e 4 no desktop.
className="p-2 sm:p-4"

// Bom: registra a decisao e o defeito evitado.
// Padding menor no celular: com px-4 cada coluna passava de 50px e caberiam
// so duas na tela.
className="px-2 sm:px-4"
```

Comente sempre que:

- o valor tem motivo não óbvio (`min-w-0`, `isolate`, `z-30`, `key` num
  componente);
- a alternativa natural foi tentada e não funcionou;
- existe ordem obrigatória (ordem das rotas, camadas de z-index, precedência de
  configuração);
- o código compensa comportamento de navegador (dimensões defasadas no
  `orientationchange`, rAF que não roda em aba em segundo plano).

---

## 11. Documentação do projeto

O padrão inclui uma pasta `docs/` numerada, tratada como parte do código e não
como anexo.

| # | Documento | Conteúdo |
|---|---|---|
| 00 | Regras para IA e para novos integrantes | O que consultar antes, o que atualizar depois, proibições, checklist |
| 01 | Arquitetura | Camadas, entrypoints, ordem de boot, rotas, autenticação |
| 02 | Tecnologias | Stack com versões, scripts de npm |
| 03 | Identidade visual | Tokens, tipografia, utilitários, onde reaproveitar |
| 04 | Componentes e telas | Inventário: página, componente, hook, utilitário |
| 05 | Padrões de nomes | Convenções de arquivo, tipo, rota, banco |
| 06 | Banco de dados | Modelos, diagrama, abstração de persistência |
| 07 | Fluxos | Diagramas de sequência dos caminhos principais |
| 08 | Responsividade | Contrato, breakpoints, padrões prontos, antipadrões |
| 09 | Contexto do produto | O que o sistema faz e para quem, mapa de telas |
| 10 | Manutenção e granularidade | Onde cada arquivo vive, quando extrair, dívidas conhecidas |

Duas regras fazem a pasta valer algo:

1. **Consultar antes de implementar.** Quase toda necessidade de "componente
   novo" já tem componente pronto documentado no inventário. Criar duplicata é o
   defeito mais comum.
2. **Atualizar no mesmo trabalho.** Documentação que descreve algo que não existe
   mais é pior que documentação ausente: faz o próximo implementar contra uma
   realidade falsa. Achou informação defasada durante outra tarefa, corrija na
   hora, mesmo que não seja o assunto da sua tarefa.

Uma tabela de **dívidas conhecidas** no documento 10 evita que alguém "descubra"
de novo um problema já mapeado ou tente consertar por acidente algo que está
assim de propósito. Registre a dívida e a situação (aceitável hoje, defasado, não
mexer).

Uma pasta `historico/` pode guardar registros de fases anteriores, marcados
explicitamente como **referência sem autoridade**: a verdade atual está nos
documentos numerados.

---

## 12. Checklist de fim de tarefa

- [ ] A checagem de tipos passa sem erro.
- [ ] Strings novas estão em todos os dicionários de i18n.
- [ ] Nenhuma cor literal; tema claro e escuro conferidos.
- [ ] Testado em 360px de largura, sem scroll horizontal da página.
- [ ] Nas telas de altura fixa, sem scroll vertical de página e header sempre visível.
- [ ] Documentos afetados de `docs/` atualizados.
- [ ] Não criei componente nem hook duplicado do que já existia.
- [ ] Sem travessão nem caractere de seta em nenhum texto gerado.
- [ ] Commit em branch própria, nunca na branch principal.

Sobre o penúltimo item: travessão (em dash), meia-risca (en dash) e setas de
texto são proibidos em enunciado, título, rótulo, descrição, placeholder, mensagem
de toast, comentário de código, mensagem de commit, documentação e string de
i18n. Use dois pontos, vírgula, parênteses ou ponto no lugar do travessão, e
palavras ("para", "vira", "vem de") no lugar das setas. Hífen simples é
permitido. Setas desenhadas por ícone e setas de sintaxe de diagrama são
permitidas: a regra é sobre caractere de texto.

Comando de verificação:

```bash
grep -rn "[—–→←]" <arquivos alterados>
```

---

## 13. Ordem de bootstrap de um projeto novo

1. Vite mais React mais TypeScript, `"type": "module"` no `package.json`.
2. Pastas `client/src/{pages,components/ui,hooks,lib,types,assets}`, `server/`,
   `shared/`, `script/`, `docs/`.
3. Aliases `@` e `@shared` no `vite.config.ts` e no `tsconfig.json`.
4. Tailwind mais `components.json` do shadcn apontando para
   `client/src/index.css` e para os aliases.
5. `index.css` com o bloco de tokens: `:root`, `.dark`, `.light`, camada base,
   barra de rolagem e utilitários próprios.
6. `tailwind.config.ts` com `darkMode: ["class"]`, o breakpoint `xs`, os tokens
   mapeados com `<alpha-value>` e o `borderRadius` derivado do `--radius`.
7. `lib/utils.ts` com `cn()`.
8. `lib/queryClient.ts` com o `QueryClient` e a função base de requisição.
9. `lib/i18n.ts` com os dicionários, o tipo `Dict` e o `format()`.
10. `components/theme-provider.tsx` e `components/language-provider.tsx`.
11. `App.tsx` com os providers na ordem da seção 6, o `Switch` de rotas e o
    `ProtectedRoute`.
12. `hooks/use-viewport.ts` (leitura síncrona, releitura pós-rotação, referência
    estável).
13. Primeiros primitivos de `ui/` conforme a necessidade real, nunca os 40 de uma
    vez.
14. `shared/schema.ts` e `shared/routes.ts` antes do primeiro endpoint.
15. `docs/00` a `docs/10`, ainda que curtos, antes da primeira tela.

Os passos 5 e 6 juntos são a identidade visual inteira. Trocar a marca do produto
é trocar os valores do passo 5.
