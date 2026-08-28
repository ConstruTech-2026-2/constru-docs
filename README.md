# Documentação do Colab Notebook Arena

> Plataforma de exercícios de programação para sala de aula. O professor monta o
> conteúdo (notebook, lista de exercícios, prova ou banco de questões), o aluno
> resolve no navegador com execução real de código, e o professor acompanha,
> corrige e lança nota. Python roda no navegador (Pyodide/WebAssembly), C++ compila
> no servidor (`g++` por WebSocket) e as outras linguagens vão para um executor remoto.

- **Nome interno do pacote:** `rest-express` (v1.0.0)
- **Nome de produto / marca na UI:** **Colab Arena**
- **Idioma da interface:** Português (Brasil), com inglês disponível
- **Mobile:** requisito de aceitação, não polimento. Ver documento 8

## Agentes de IA: comece aqui

**[00. Regras para IA](00-regras-para-ia.md)** é obrigatório antes de qualquer
alteração. Em resumo: consulte estes documentos antes de implementar, atualize-os
depois, e nunca use travessão (`—`) nem caractere de seta (`→`) em texto gerado.

## Índice

| # | Documento | Conteúdo |
|---|-----------|----------|
| 0 | [Regras para IA](00-regras-para-ia.md) | O que consultar, o que atualizar, caracteres proibidos, checklist de entrega |
| 1 | [Arquitetura](01-arquitetura.md) | Monorepo, camadas, entrypoints, rotas, kernels de execução, agendamento, autenticação |
| 2 | [Tecnologias e Bibliotecas](02-tecnologias.md) | Stack completa (frontend, backend, build, runtimes) com versões |
| 3.1 | [Identidade Visual](03-1-identidade-visual.md) | Paleta monocromática, tokens, tipografia, logos, temas, onde reaproveitar |
| 3.2 | [Padrão de Frontend](03-2-padrao-frontend.md) | O padrão de pastas, camadas, nomes, tokens e responsividade em forma **portátil**, para semear um projeto novo. Descreve o padrão, não este produto |
| 4 | [Componentes e Telas](04-componentes.md) | Inventário de páginas, componentes, hooks e utilitários, e o que cada tela usa |
| 5 | [Padrões de Nomes](05-padroes-de-nomes.md) | Convenções de arquivos, componentes, rotas, banco, tipos |
| 6 | [Banco de Dados](06-banco-de-dados.md) | Modelos Mongoose, diagrama ER, abstração de storage, fallback |
| 7 | [Fluxos da Aplicação](07-fluxos-aplicacao.md) | Diagramas de sequência (entrada, submissão, reentrada, kernels) |
| 8 | [Responsividade Mobile](08-responsividade-mobile.md) | Contrato de 360px, breakpoints, orientação, padrões prontos, antipadrões |
| 9 | [Contexto do Produto](09-contexto-do-produto.md) | O que a plataforma faz, lados admin e aluno, tipos de atividade, IA, mapa de telas |
| 10 | [Manutenção e Granularidade](10-manutencao-e-granularidade.md) | Onde cada arquivo vive, quando extrair, comentários, roteiros de alteração, dívidas |

`historico/` guarda registros de design de fases anteriores. São **referência
histórica sem autoridade**: a verdade atual está nos documentos numerados.

## Mapa do repositório

```
colab-notebook-arena/
├── cpp.worker.ts             # Worker que compila e roda C++ no navegador
├── pyodide.worker.ts         # Worker que roda Python no navegador
├── client/                   # Frontend React + Vite
│   ├── index.html            # Shell da SPA, manifest e tags do aplicativo instalável
│   ├── sw.ts                 # Service Worker das notificações (compilado p/ public/sw.js)
│   ├── public/               # Estáticos servidos na raiz (manifest, ícones, favicon)
│   │   └── clang/            # Toolchain C++ em wasm (npm run setup:clang, gitignored)
│   ├── vendor/wasm-clang/    # Runtime WASI vendorizado (Apache-2.0), com alterações marcadas
│   └── src/
│       ├── pages/            # Telas com rota (AdminDashboard, StudentExercisePage, ...)
│       ├── components/       # Domínio + ui/ (shadcn) + answer-types/ + participation/ + playground/
│       ├── hooks/            # React Query (use-classes, use-rooms, ...) e ambiente (use-viewport)
│       ├── lib/              # i18n.ts, test-runner, py-worker, notebook-utils, utils
│       ├── index.css         # Tokens de tema e utilitários (inclui .table-stacked)
│       └── assets/           # logo-center.png, logo-horizontal.png
├── server/                   # Backend Express + TypeScript
│   ├── index.ts              # Entrypoint (porta 5000)
│   ├── routes.ts             # Handlers HTTP
│   ├── storage.ts            # Abstração de persistência (MongoDB ou lowdb)
│   ├── models/               # Schemas Mongoose (Room, Exercise, ClassGroup, QuestionBank, ...)
│   ├── ai/ e ai.ts           # Provedores e prompts de IA
│   ├── kernel-ws.ts          # WebSocket do kernel C++
│   ├── cpp-executor.ts       # Compilação e execução g++
│   ├── exec-queue.ts         # Fila de admissão da compilação (semáforo global)
│   ├── models/ExecutionSettings.ts  # Onde o C++ é compilado (navegador ou servidor)
│   ├── static.ts             # Estáticos: escolhe .br/.gz e define o cache
│   ├── remote-executor.ts    # Executor remoto (Judge0 ou Piston)
│   ├── exam-security.ts      # Safe Exam Browser e restrição de rede
│   ├── notifications.ts      # Notificações do aluno (por evento e por prazo)
│   ├── push.ts               # Web Push (VAPID), opcional
│   └── scheduler.ts          # Abre e fecha salas por agendamento
├── shared/                   # Código compartilhado cliente e servidor
│   ├── schema.ts             # Schemas Zod e tipos
│   ├── routes.ts             # Contrato tipado das rotas da API
│   ├── answer-types.ts       # Registry de tipos de resposta
│   └── languages.ts          # Registry de linguagens de código
├── script/                   # build.ts, build-worker.ts, download-pyodide.ts
├── tailwind.config.ts        # Tokens do Tailwind e o breakpoint xs
└── docs/                     # Esta documentação
```

## Como executar

```bash
npm install
npm run setup       # baixa Pyodide e o toolchain de C++, e compila os workers
npm run dev         # desenvolvimento (tsx + Vite), porta 5000
npm run build       # build de produção (esbuild + Vite)
npm start           # produção (dist/index.mjs)
npm run check       # checagem de tipos (tsc)
```

> A porta padrão é **5000** (configurável via `PORT`). O mesmo processo serve a API e
> o cliente. Cabeçalhos COOP/COEP são definidos para habilitar `SharedArrayBuffer`
> (necessário ao Pyodide). Sem `MONGO_URL` nem `DATABASE_URL`, o servidor cai para o
> armazenamento local em `db.json` (lowdb) e roda sem infraestrutura.
