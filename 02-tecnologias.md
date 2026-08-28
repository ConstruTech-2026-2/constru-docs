# 2. Tecnologias e Bibliotecas

> Versões conforme o `package.json` do repositório. O projeto é **ESM** (`"type": "module"`)
> e escrito em **TypeScript 5.6.3**.

## 2.1 Resumo da stack

| Categoria | Tecnologia |
|-----------|------------|
| Linguagem | TypeScript 5.6.3 (ESM) |
| Framework frontend | React 18.3.1 |
| Roteamento | wouter 3.3.5 |
| Estado de servidor | TanStack React Query 5.60.5 |
| Biblioteca de UI | shadcn/ui (sobre Radix UI) |
| Estilização | Tailwind CSS 3.4.17 + CSS variables |
| Animação | Framer Motion 11.18.2 |
| Formulários | React Hook Form 7.55.0 + Zod 3.24.2 |
| Framework backend | Express 5.0.1 |
| Banco (primário) | MongoDB via Mongoose 9.6.2 |
| Banco (fallback) | SQLite/JSON via lowdb 7.0.1 |
| Autenticação | Passport.js 0.7.0 (`passport-local`) |
| Sessão | express-session 1.19.0 + connect-mongo 6.0.0 |
| WebSocket | ws 8.18.0 |
| Runtime Python | Pyodide (WebAssembly, no navegador) |
| Runtime C++ | g++ (subprocesso no servidor) |
| Editor de código | react-simple-code-editor 0.14.1 + PrismJS 1.30.0 |
| Build | Vite 7.3.0 + esbuild 0.25.0 + tsx 4.20.5 |

## 2.2 Frontend

### Núcleo
- **react** 18.3.1 / **react-dom** 18.3.1
- **wouter** 3.3.5: roteador minimalista (alternativa leve ao React Router)
- **@tanstack/react-query** 5.60.5: cache e sincronização de estado de servidor

### UI e estilização
- **shadcn/ui**: coleção de componentes sobre **Radix UI** (acessibilidade first).
  Primitivos usados: Accordion, Alert, Avatar, Badge, Button, Card, Carousel, Checkbox,
  Collapsible, Command, Context Menu, Dialog, Drawer, Dropdown Menu, Form, Hover Card,
  Input, Label, Menubar, Navigation Menu, Pagination, Popover, Progress, Radio Group,
  Scroll Area, Select, Separator, Sheet, Sidebar, Slider, Switch, Tabs, Textarea, Toast,
  Toggle, Tooltip.
- **tailwindcss** 3.4.17 + **@tailwindcss/typography** + **tailwindcss-animate**
- **next-themes** 0.4.6: alternância de tema claro/escuro
- **framer-motion** 11.18.2: animações e transições
- **lucide-react** 0.453.0 + **react-icons** 5.4.0: ícones
- **class-variance-authority** 0.7.1, **clsx** 2.1.1, **tailwind-merge** 2.6.1: composição de classes
- **cmdk** 1.1.1 (command palette), **vaul** 1.1.2 (drawer), **input-otp** 1.4.2,
  **embla-carousel-react** 8.6.0, **react-resizable-panels** 2.1.7

### Formulários e dados
- **react-hook-form** 7.55.0 + **@hookform/resolvers** 3.10.0 + **zod** 3.24.2
- **date-fns** 3.6.0 + **react-day-picker** 8.10.1: datas
- **recharts** 2.15.2: gráficos

### Notebook / código
- **react-markdown** 10.1.0 + **remark-gfm** 4.0.1: células de markdown
- **react-simple-code-editor** 0.14.1 + **prismjs** 1.30.0: edição/realce de código
- **jszip** 3.10.1: empacotar submissões em `.zip` / exportar `.ipynb`
- **nanoid** 5.1.5: geração de ids/códigos

## 2.3 Backend

- **express** 5.0.1: servidor HTTP
- **mongoose** 9.6.2: ODM do MongoDB
- **lowdb** 7.0.1: persistência em arquivo JSON (fallback sem MongoDB)
- **passport** 0.7.0 + **passport-local** 1.0.0: autenticação de admin
- **express-session** 1.19.0 + **connect-mongo** 6.0.0 + **memorystore** 1.6.7: sessões
- **ws** 8.18.0: WebSocket do kernel C++ (`bufferutil` 4.0.8 opcional p/ desempenho)
- **web-push** 3.6.7 (+ `@types/web-push` 3.6.4): entrega das notificações do aluno ao
  navegador com a plataforma fechada (Web Push com VAPID). **Opcional**: sem
  `VAPID_PUBLIC_KEY` e `VAPID_PRIVATE_KEY` no ambiente, o recurso se desliga
  sozinho e as notificações continuam no painel e na aba aberta
- **compression** 1.8.1 (+ `@types/compression` 1.8.1): compressão das respostas
  dinâmicas. Os estáticos grandes NÃO passam por aqui: eles são comprimidos no
  build (`script/build.ts` grava `.br` e `.gz`) e escolhidos em
  `server/static.ts`, porque comprimir o bundle a cada pedido custaria mais CPU
  do que a máquina de aula tem para gastar
- **zod** 3.24.2 + **zod-validation-error** 3.4.0: validação de entrada
- **nanoid** 5.1.5

## 2.4 Runtimes de execução de código

- **Pyodide**: distribuição CPython compilada para WebAssembly; roda Python no navegador.
  Bibliotecas científicas (`numpy`, `pandas`, `matplotlib`, `seaborn`) são pré-baixadas
  por `script/download-pyodide.ts` e servidas offline.
- **clang + lld em WebAssembly** (padrão): o toolchain de C++ roda no NAVEGADOR do
  aluno. Binários do projeto binji/wasm-clang (Apache-2.0, Clang 8.0.1, C++17),
  baixados por `script/download-clang.ts` para `client/public/clang/` e servidos
  offline. O runtime vive vendorizado em `client/vendor/wasm-clang/runtime.js`.
- **g++**: compilador C++ no servidor, orquestrado por `cpp-executor.ts` e exposto via
  WebSocket (`kernel-ws.ts`) e pela rota `POST /api/execute/cpp`. Deixou de ser o
  caminho padrão e virou a alternativa de quem não pode compilar no navegador.

## 2.5 Build e ferramentas

- **vite** 7.3.0: dev server e bundler do cliente
- **@tailwindcss/vite** 4.1.18: integração Tailwind/Vite
- **esbuild** 0.25.0: bundle do servidor para `dist/index.mjs`
- **tsx** 4.20.5: executa TypeScript direto (dev e scripts)
- **postcss** 8.4.47 + **autoprefixer** 10.4.20
- **cross-env** 7.0.3: variáveis de ambiente multiplataforma
- Tipos: `@types/node` 20.19.27, `@types/react` 18.3.11, `@types/express` 5.0.0,
  `@types/ws` 8.5.13, `@types/passport` 1.0.17

## 2.6 Scripts npm

| Script | Comando | Função |
|--------|---------|--------|
| `dev` | `tsx server/index.ts` (NODE_ENV=development) | Sobe servidor + Vite |
| `predev` | `setup:pyodide` + `build:worker` | Pré-requisitos do dev |
| `build` | `tsx script/build.ts` (NODE_ENV=production) | Build de produção |
| `prebuild` | `setup:pyodide` | Garante Pyodide antes do build |
| `start` | `node dist/index.mjs` | Roda produção |
| `check` | `tsc` | Checagem de tipos |
| `build:worker` | `tsx script/build-worker.ts` | Compila o worker Pyodide |
| `setup:pyodide` | `tsx script/download-pyodide.ts` | Baixa Pyodide + pacotes |
| `setup` | `setup:pyodide` + `build:worker` | Setup completo |
| `setup:xeus` | `bash script/setup-xeus.sh` | Setup opcional do kernel xeus |
