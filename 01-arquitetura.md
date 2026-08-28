# 1. Arquitetura

## 1.1 Visão geral

O Colab Notebook Arena é uma aplicação **full-stack TypeScript** organizada como um
**monorepo** com três pacotes lógicos que compartilham o mesmo `package.json`:

- **`client/`**: SPA React servida pelo Vite (dev) ou como estáticos (produção).
- **`server/`**: API HTTP Express + servidor WebSocket, ambos no mesmo processo Node.
- **`shared/`**: contratos de tipos e schemas Zod usados pelos dois lados, garantindo
  que cliente e servidor falem exatamente o mesmo "idioma" de dados.

Um único processo Node escuta na **porta 5000** e serve simultaneamente: a API REST,
o WebSocket do kernel C++ e o frontend.

```mermaid
graph TB
    subgraph Browser["🌐 Navegador (Cliente)"]
        UI["React SPA<br/>(wouter + React Query)"]
        PY["Pyodide Web Worker<br/>(Python em WASM)"]
        UI -.executa Python.-> PY
    end

    subgraph Node["⚙️ Processo Node (porta 5000)"]
        EXP["Express<br/>API REST /api/*"]
        WS["WebSocket /kernel<br/>(kernel-ws.ts)"]
        SCHED["Room Scheduler<br/>(scheduler.ts)"]
        GPP["cpp-executor<br/>(g++ subprocess)"]
        VITE["Vite dev server /<br/>estáticos (produção)"]
    end

    subgraph Persist["💾 Persistência"]
        MONGO[("MongoDB<br/>via Mongoose")]
        LOWDB[("lowdb / JSON<br/>(fallback)")]
    end

    UI -- "HTTP JSON" --> EXP
    UI -- "WS (código C++)" --> WS
    UI -- "HTML/JS/CSS" --> VITE
    WS --> GPP
    EXP --> MONGO
    EXP -. "se Mongo indisponível" .-> LOWDB
    SCHED --> MONGO
```

## 1.2 Camadas

| Camada | Local | Responsabilidade |
|--------|-------|------------------|
| **Apresentação** | `client/src/pages`, `client/src/components` | UI, navegação, interação |
| **Estado de servidor** | `client/src/hooks` (React Query) | Cache, sincronização, mutações |
| **Contrato** | `shared/schema.ts`, `shared/routes.ts` | Tipos + validação Zod compartilhados |
| **API / HTTP** | `server/routes.ts`, `server/index.ts` | Endpoints REST, autenticação, middleware |
| **Domínio / Persistência** | `server/storage.ts`, `server/models` | CRUD, regras de acesso, abstração de BD |
| **Execução de código** | `cpp.worker.ts` + `client/vendor/wasm-clang/`, `pyodide.worker.ts`, `kernel-ws.ts`, `cpp-executor.ts`, `exec-queue.ts` | Rodar Python e C++ no NAVEGADOR, com o servidor como alternativa |
| **Entrega do cliente** | `server/static.ts`, `script/build.ts` | Estáticos pré-comprimidos no build e cache de longa duração dos arquivos com hash |
| **Tarefas em background** | `server/scheduler.ts` | Abrir/fechar salas conforme agendamento |
| **Notificações do aluno** | `server/notifications.ts`, `server/push.ts`, `client/sw.ts` | Avisos por evento e por prazo, painel do sino e notificação do navegador |

## 1.3 Entrypoints

- **Cliente:** [`client/src/main.tsx`](../client/src/main.tsx) monta
  [`App.tsx`](../client/src/App.tsx), que aninha os providers nesta ordem:
  `QueryClientProvider`, `LanguageProvider`, `ThemeProvider`, `TooltipProvider`,
  `BackgroundTasksProvider`, e dentro deles o `Toaster` e o `Router` (wouter).
  Ver [04-componentes.md](04-componentes.md).
- **Servidor:** [`server/index.ts`](../server/index.ts). Sequência de boot:
  1. Define cabeçalhos COOP/COEP (necessários ao `SharedArrayBuffer` do Pyodide)
     e liga o `compression()`, antes das rotas para alcançar também as respostas
     da API (os estáticos grandes já saem pré-comprimidos, ver `server/static.ts`).
  2. Configura `express.json` (com captura de `rawBody`) e `urlencoded`.
  3. `setupKernelWebSocket(httpServer)`: anexa o WS do kernel C++.
  4. `await initDb()`: conecta ao MongoDB (ou ativa o fallback lowdb).
  5. `await registerRoutes(...)`: registra auth + todas as rotas REST.
  6. Middleware central de erros.
  7. Em produção: `serveStatic`; em desenvolvimento: `setupVite` (catch-all por último).
  8. `startRoomScheduler()`: inicia o job de abertura/fechamento automático.
  9. `startExerciseGroupScheduler()`: aplica as ações agendadas dos grupos.
  10. `startNotificationScheduler()`: varredura das notificações de prazo (ver 1.9).
  11. `httpServer.listen(PORT)`, que registra no log o teto de heap adotado pelo
      Node e a configuração da fila de compilação (ver 1.7).
- **Build:** [`script/build.ts`](../script/build.ts) roda o Vite no cliente e o
  esbuild no servidor, gerando `dist/index.mjs`.

## 1.4 Roteamento do frontend (wouter)

Definido em [`client/src/App.tsx`](../client/src/App.tsx). As rotas são declaradas
**do mais específico para o mais genérico**, porque o `Switch` do wouter casa a
primeira: `/admin/room/:id/review` precisa vir antes de `/admin/room/:id`.

| Rota | Componente | Acesso |
|------|-----------|--------|
| `/` | `StudentJoin` | Público |
| `/playground/setup` | `PlaygroundSetup` (modo `anon`) | Público |
| `/playground/:language` | `StudentPlayground` (modo `anon`) | Público |
| `/student/room/:roomId/submission/:submissionId` | `StudentWorkspace` | Público (token de submissão) |
| `/student/auth` | `StudentAuthPage` | Público |
| `/student/portal` | `StudentPortal` | Conta de aluno |
| `/student/class/:id` | `StudentClassPage` | Conta de aluno |
| `/student/material/:id` | `StudentMaterialPage` | Conta de aluno |
| `/student/exercise/:exerciseId` | `StudentExercisePage` | Conta de aluno |
| `/student/discipline/:disciplineId/playground` | `StudentDisciplinePlayground` | Conta de aluno |
| `/student/playground/setup` | `PlaygroundSetup` (modo `student`) | Conta de aluno |
| `/student/playground/:language` | `StudentPlayground` | Conta de aluno |
| `/admin/login` | `AuthPage` | Público |
| `/admin/notebook-editor` | `AdminNotebookEditor` | Protegido |
| `/admin/students` | `AdminStudents` | Protegido (`admin`, `teacher`) |
| `/admin/users` | `AdminUsers` | Protegido (`admin`, `teacher`) |
| `/admin/question-bank` | `AdminQuestionBank` | Protegido (`admin`, `teacher`) |
| `/admin/question-test/bank/:id` | `AdminQuestionTest` (origem `bank`) | Protegido (`admin`, `teacher`) |
| `/admin/question-test/exercise/:id` | `AdminQuestionTest` (origem `exercise`) | Protegido |
| `/admin/playground/setup` | `PlaygroundSetup` (modo `admin`) | Protegido (`admin`, `teacher`) |
| `/admin/playground/:language` | `StudentPlayground` (modo `admin`) | Protegido (`admin`, `teacher`) |
| `/admin/classes` | `AdminClasses` | Protegido |
| `/admin/class/:id` | `AdminClassDetail` | Protegido |
| `/admin/disciplines` | `AdminDisciplines` | Protegido |
| `/admin/discipline/:id` | `AdminDisciplineDetail` | Protegido |
| `/admin/settings/ai` | `AdminAiSettings` | Protegido |
| `/admin/materials/:id` | `AdminMaterialEditor` | Protegido |
| `/admin/materials` | `AdminMaterials` | Protegido |
| `/admin/room/:id/review` | `ExamReview` | Protegido |
| `/admin/room/:id/submissions/:submissionId` | `SubmissionViewer` | Protegido |
| `/admin/room/:id` | `RoomMonitor` | Protegido |
| `/admin` | `AdminDashboard` | Protegido |
| `*` | `not-found` | Público |

O componente `ProtectedRoute` usa `useAuth()`: enquanto carrega exibe um spinner,
redireciona para `/admin/login` sem usuário, força `AdminChangePassword` no primeiro
acesso de gestores, e redireciona para `/admin` quando o papel não está autorizado.

Algumas telas guardam estado de navegação na **query**, e não em memória, para o
botão voltar acertar o destino mesmo depois de recarregar a página ou de trocar de
tela no meio do caminho:

| Rota | Parâmetro | Para que serve |
|------|-----------|----------------|
| `/admin/class/:id`, `/admin/discipline/:id` | `?tab=` | Aba ativa. Gravada com `history.replaceState` ao trocar de aba e restaurada ao voltar de uma tela aberta de dentro dela |
| `/admin/materials/:id`, `/student/material/:id` | `?from=` | Tela por onde o material foi aberto (biblioteca, disciplina, turma ou portal). O voltar de um material de topo leva de volta a ela; subpágina sobe para o pai levando o parâmetro adiante. Montado e lido só por [`lib/material-nav.ts`](../client/src/lib/material-nav.ts) |
| `/admin/question-test/...` | `?from=` | Tela por onde a questão foi aberta para teste (a lista do banco ou a da turma, com o filtro e a aba ativos). Só caminhos `/admin/` são aceitos: valor de URL não vira salto para fora do painel |
| `/admin/question-bank` | `?search=`, `?discipline=` | Busca e filtro de disciplina, gravados com `history.replaceState`. Existem porque testar uma questão SAI da tela: sem eles o voltar devolvia o banco sem filtro |

O papel de cada tela no produto está em
[09-contexto-do-produto.md](09-contexto-do-produto.md); os componentes usados em
cada uma, em [04-componentes.md](04-componentes.md).

## 1.5 Execução de código (dois kernels)

A plataforma suporta duas linguagens com estratégias de execução **fundamentalmente diferentes**:

### Python no cliente (Pyodide / WebAssembly)
- O código roda inteiramente no navegador, dentro de um **Web Worker** compilado por
  [`script/build-worker.ts`](../script/build-worker.ts).
- Pacotes (`numpy`, `pandas`, `matplotlib`, `seaborn`) são baixados por
  [`script/download-pyodide.ts`](../script/download-pyodide.ts) (`npm run setup:pyodide`)
  e servidos localmente (modo offline).
- Sem ida ao servidor, a latência é baixa e a escala é boa (a carga fica no cliente).
- Requer `SharedArrayBuffer`, daí os cabeçalhos COOP/COEP no Express.

### C++ no navegador (clang em WebAssembly)

**É o caminho padrão desde a implementação da compilação no cliente.** O clang e
o linkeditor `lld`, compilados para WebAssembly, rodam na máquina do aluno.

- Os binários ficam em `client/public/clang/` e são baixados por
  `npm run setup:clang` ([`script/download-clang.ts`](../script/download-clang.ts)),
  fixados num commit. São 57 MB em disco e cerca de 15 MB depois do brotli do
  build. A pasta está no `.gitignore`, como a do Pyodide.
- O runtime WASI vem de
  [`client/vendor/wasm-clang/runtime.js`](../client/vendor/wasm-clang/runtime.js),
  vendorizado do projeto binji/wasm-clang (Apache-2.0) com quatro alterações
  marcadas no cabeçalho do arquivo. A mais importante: `host_read` passou a
  BLOQUEAR esperando o aluno digitar.
- [`cpp.worker.ts`](../cpp.worker.ts) orquestra tudo dentro de um Web Worker, e
  [`client/src/lib/cpp-wasm.ts`](../client/src/lib/cpp-wasm.ts) é a ponte com a
  tela.

**Entrada ao vivo.** O `cin` é bloqueante por natureza: o programa para e espera.
O worker faz `Atomics.wait` sobre um `SharedArrayBuffer`, e a tela responde com
`Atomics.store` mais `Atomics.notify`. É EXATAMENTE o mecanismo que o
[`pyodide.worker.ts`](../pyodide.worker.ts) já usava para o `input()` do Python,
e reaproveitá-lo foi deliberado: um desenho só, já testado em aula, para as duas
linguagens. Ele exige `SharedArrayBuffer`, que por sua vez exige os cabeçalhos
COOP e COEP que a plataforma já definia por causa do Pyodide.

**Bateria de testes.** Compila UMA vez e executa N. No servidor, cada caso era
uma compilação inteira do g++, e a conta se multiplicava por caso e por aluno:
quatro casos numa turma de quarenta e cinco viravam cento e oitenta compilações
no mesmo minuto. Medido aqui: quatro casos em 1,8 s.

**Tetos.** Saída de 256 KB por execução (o mesmo valor do servidor) e trinta
segundos de tempo, contados só enquanto o programa roda: o relógio para enquanto
ele espera o aluno digitar. Estourado o tempo, o worker é encerrado e outro sobe,
porque um worker parado dentro do wasm não lê mensagem nenhuma.

**O que muda na prática.** Um laço infinito passa a travar a aba do próprio aluno
em vez da turma inteira, e o tempo de compilação (cerca de 3 s na primeira vez e
1,5 s nas seguintes, com o compilador já carregado) não piora com o tamanho da
turma, porque são quarenta e cinco computadores trabalhando e não um.

### C++ no servidor (g++ via WebSocket)

Continua existindo como ALTERNATIVA, e é para onde o aluno cai quando o aparelho
não dá conta do caminho do navegador (celular, computador antigo, contexto sem
isolamento de origem).

- O cliente abre uma conexão WebSocket em `/kernel` ([`kernel-ws.ts`](../server/kernel-ws.ts)).
- O servidor compila com `g++` ([`cpp-executor.ts`](../server/cpp-executor.ts)) e executa,
  transmitindo `stdout`/`stderr` de volta. Há suporte a `stdin` (input interativo).
- A rota `GET /api/cpp/info` informa o padrão C++ detectado; `POST /api/execute/cpp`
  oferece execução não-interativa síncrona.
- **Fila de admissão** ([`exec-queue.ts`](../server/exec-queue.ts)): a compilação
  passa por um semáforo global (`CPP_MAX_CONCURRENT`, padrão 2). É o custo de
  memória do `cc1plus` que dita o número, e sem a fila uma turma clicando
  "Rodar" junta derrubava o processo. A vaga cobre só o `g++`, não a execução do
  programa: segurá-la durante a execução travaria a turma atrás de um único
  programa parado no `cin`. Fila cheia devolve `ExecutionBusyError`, que a tela
  mostra como "servidor ocupado", e não como erro de compilação.
- **Teto de saída**: `MAX_OUTPUT_BYTES` (256 KB) vale para os dois caminhos. Na
  execução interativa o corte acontece durante o streaming
  ([`kernel-manager.ts`](../server/kernel-manager.ts)) e mata o processo: sem ele,
  um laço infinito com `cout` enchia a memória do servidor de mensagem pendente.

### Entrada de dados ao vivo

Existiu um interruptor de "entrada ao vivo" no card da execução manual da
questão, desligado por padrão. Ele **foi removido**.

Ele existia porque a execução manual saía pelo executor remoto, e a nuvem não
sabe parar no meio para alguém digitar. Com o C++ compilando no próprio
navegador, o caminho normal já sabe esperar, e pedir que o aluno ligue um
interruptor para o `cin` funcionar era transferir a ele uma decisão de
infraestrutura que ele não tem como tomar.

Hoje quem decide é ONDE a execução acontece:

| Caminho | Interativo | O que o aluno vê |
|---|---|---|
| Python (worker Pyodide) | sim | o programa para e espera |
| C++ no navegador | sim | o programa para e espera |
| C++ no kernel g++ do servidor | sim | o programa para e espera |
| Executor remoto (Judge0) | não | o `BatchInputCard`, pedindo todas as entradas de uma vez |
| Demais linguagens | não | idem |

Ou seja: a caixa de entrada antecipada aparece sozinha, e só quando a execução
de fato não puder ser interativa. Questão com anexos de dados continua não
tentando o remoto: o provider não tem os arquivos.

### Parar a execução

Enquanto o código roda, o botão de executar vira **Interromper**, e o terminal
aceita **Ctrl+C**. O atalho só interrompe quando NÃO há texto selecionado: com
seleção ele continua copiando, que é o que Ctrl+C significa dentro de uma
página. É a convenção dos terminais web.

Cada caminho para de um jeito, e a diferença importa:

| Caminho | Como para | Custo |
|---|---|---|
| Python (Pyodide) | `setInterruptBuffer`: grava 2 (SIGINT) e o interpretador levanta `KeyboardInterrupt` entre bytecodes | nenhum, o worker sobrevive |
| C++ no navegador | o worker é encerrado | a próxima execução recarrega o compilador (3 s em vez de 1,5 s) |
| C++ no servidor | ação `kill_legacy` no WebSocket, que manda o sinal de morte ao processo do g++ | nenhum |
| Executor remoto | não dá para parar: o código já saiu daqui, e a tela não oferece o botão | |

O C++ do navegador precisa mesmo do encerramento: enquanto o programa roda, o
worker está dentro de uma chamada do WebAssembly e não lê mensagem nenhuma.
Mandar um pedido de parada seria falar com quem não escuta. O Python escapa
disso porque quem executa é um interpretador, que checa sinais.

Parar o processo no servidor também libera CPU na hora, em vez de esperar o
teto de trinta segundos. Numa turma inteira, é a diferença entre um laço
infinito atrapalhar uma pessoa ou todas.

### Execução dentro do Safe Exam Browser

O SEB liga um filtro de URL com `URLFilterEnableContentFilter`, que barra
também requisição EMBUTIDA, não só navegação. Na prática isso significa que
todo runtime que roda no navegador precisa estar liberado por regra explícita
em `allowedUrlRules()` ([`seb-config.ts`](../server/services/seb-config.ts)),
senão a execução falha no meio da prova sem explicação nenhuma para o aluno:

- `/{pyodide/*, pyodide.worker.js}` para o Python;
- `/{clang/*, cpp.worker.js}` para o C++ no navegador;
- `/ws/kernel` para a queda no g++ do servidor.

Alterar essas regras muda a Config Key, e os arquivos `.seb` já distribuídos
deixam de valer. Gere e entregue um novo.

### Testes automáticos de Python e C++ no Judge0 (com queda para o local)
A execução MANUAL das duas continua como acima. O que sai da máquina é a bateria de
TESTES, que é onde a carga se multiplica por caso de teste e por aluno:

- `runTests()` ([`test-runner.ts`](../client/src/lib/test-runner.ts)) chama primeiro
  `POST /api/execute/tests`, que roda todos os casos no provider
  ([`remote-executor.ts`](../server/remote-executor.ts), Judge0 por padrão) com
  paralelismo limitado e devolve um resultado por caso.
- O servidor responde `503 { unavailable: true, reason }` quando o caminho remoto não
  serve: provider fora do ar ou sem a linguagem (`provider`), sala com anexos de dados
  (`attachments`) ou código Python que importa pacote que só existe no Pyodide
  (`packages`, ex.: `numpy`, `pandas`, `matplotlib`).
- Nesse caso o cliente refaz a rodada INTEIRA no caminho local de sempre (worker Pyodide
  ou `POST /api/execute/cpp`), para os resultados nunca misturarem dois ambientes. Uma
  janela de espera de 60s dos dois lados evita pagar o timeout do provider a cada rodada
  enquanto ele estiver fora do ar.
- Erro de compilação, erro em tempo de execução e tempo excedido do código do ALUNO são
  resultado legítimo do teste, não indisponibilidade: chegam no resultado e não disparam
  a queda para o local.

```mermaid
flowchart LR
    A[Aluno clica Run] --> B{Linguagem da sala}
    B -- python --> C[Web Worker Pyodide<br/>executa em WASM]
    C --> D[stdout / figuras<br/>renderizados na célula]
    B -- cpp --> E[WebSocket /kernel]
    E --> F[g++ compila + executa]
    F --> G[stdout/stderr via WS<br/>renderizados na célula]
```

```mermaid
flowchart TD
    T[Aluno clica Rodar testes] --> U["POST /api/execute/tests"]
    U --> V{Judge0 atende?}
    V -- sim --> W[Um resultado por caso de teste]
    V -- "nao: indisponivel, anexos ou pacotes" --> X["503 unavailable"]
    X --> Y[Rodada refeita no ambiente local<br/>Pyodide ou g++]
```

## 1.6 Agendamento e estado das salas

- Toda sala tem `status` (`open` | `closed`) e campos opcionais `scheduledOpenAt` /
  `scheduledCloseAt`.
- [`server/scheduler.ts`](../server/scheduler.ts) roda em background e atualiza `status`
  conforme o relógio. [`schedule-utils.ts`](../server/schedule-utils.ts) (`computeScheduledStatus`)
  calcula o estado correto a partir das datas.
- **Exceções por aluno** (`scheduleExceptions[]`) permitem janelas individuais que
  sobrepõem o status global da sala, aplicadas tanto no `join` quanto no `updateSubmission`.

## 1.7 Autenticação

- **Professores/admin:** Passport.js com `LocalStrategy`, sessão via `express-session`
  persistida no MongoDB (`connect-mongo`), configurada em
  [`server/replit_integrations/auth`](../server/replit_integrations/auth).
- **Alunos:** sem conta. Recebem um "token" simples de submissão (`sub_<id>`) ao entrar;
  o controle de acesso real é por regras de sala (status, reentrada, agendamento).
- **Conta de aluno (portal):** sessão própria (`req.session.studentAccountId`), sem
  Passport, em [`server/student-auth.ts`](../server/student-auth.ts).

Cada usuário mantém os próprios dados de acesso: o gestor pelo `PATCH /api/me/profile`
(nome, email, login e senha) e o aluno pelo `POST /api/student-auth/change-password`.
Ver [07-fluxos-aplicacao.md](07-fluxos-aplicacao.md).

### Limite de tentativas de login do gestor

[`server/login-attempts.ts`](../server/login-attempts.ts) conta as tentativas
malsucedidas **por nome de usuário** (não por IP: o alvo do bloqueio é a conta, e
trocar de rede não pode zerar o esforço de quem adivinha senha). São
`MAX_LOGIN_ATTEMPTS = 6`; a tela mostra o contador a partir da terceira
(`LOGIN_ATTEMPTS_WARN_FROM`), e na sexta a conta é bloqueada com a orientação de
procurar o administrador. As duas constantes vivem em
[`shared/models/auth.ts`](../shared/models/auth.ts), porque cliente e servidor
precisam do mesmo número.

Contas existentes contam no próprio registro (`failedLoginAttempts` e
`lockedOutAt`), para o bloqueio sobreviver a um restart. Nomes de usuário
inexistentes contam num mapa em memória, só para a resposta ter a mesma forma nos
dois casos: sem isso o contador apareceria apenas para logins reais e viraria um
oráculo de "esta conta existe".

Zeram a contagem: um login bem sucedido, a troca de senha do próprio gestor
(`/api/me/profile` e `/api/me/change-password`), a redefinição feita por quem
gerencia a conta (`/api/admin/users/:id/reset-password`, que é a recuperação
anunciada ao usuário bloqueado) e, para o ADMIN raiz, mudar `ADMIN_PASSWORD`.

### Senhas padrão

[`server/password.ts`](../server/password.ts) tem **duas**, e a separação é
proposital: `DEFAULT_PASSWORD` é a das contas de ALUNO (circula em sala e em
planilha de importação) e `DEFAULT_STAFF_PASSWORD` é a das contas de GESTOR. Uma
senha que passa pela turma inteira não pode abrir uma conta que gerencia turmas,
provas e outras contas. As duas exigem troca no primeiro acesso.

### O ADMIN raiz e o `ADMIN_PASSWORD`

`bootstrapAdmin()` roda a cada boot e garante o ADMIN raiz (id fixo
`000000000000000000000001`). Papel e estado ativo são sempre re-sincronizados; a
**senha, não**: ela só volta a vir do `.env` quando o valor de `ADMIN_PASSWORD`
muda. A comparação usa `adminEnvPasswordHash`, o hash do valor da última
sincronização. Sem isso, a troca de senha feita pelo raiz na própria interface
era desfeita no primeiro restart. O efeito colateral é útil: mudar
`ADMIN_PASSWORD` e reiniciar continua sendo a via de recuperação de acesso.

## 1.8 Segurança de prova: Safe Exam Browser por sala

O arquivo `.seb` é de **uma sala de prova**, não do professor nem da turma. Ele é
gerado na hora do download por
[`server/services/seb-config.ts`](../server/services/seb-config.ts) e nada dele é
persistido: a configuração é uma função determinística de (origem pública, senha
de saída, id da sala, exigência de login), então a Config Key é recalculada na
validação de cada requisição.

De onde sai a senha de saída de uma sala:

| `sebCustomConfig` da sala | Senha usada |
|---|---|
| falso (padrão) | a pré-configuração do gestor dono (`SebSettings`), lida na hora |
| verdadeiro | a `sebConfig` da própria sala |

Ler a pré-configuração na hora, em vez de copiá-la para a sala na criação, é o
que faz o gestor ajustá-la uma vez e valer para todas as salas que a herdam.

O filtro de URL é uma **lista de permissão**, e libera só:

- `/` (entrada por código) e `/student/room/<id da sala>/*`;
- `/student/auth`, apenas quando a sala tem `requireStudentLogin`;
- os recursos da mesma origem sem os quais a SPA não carrega (`/assets/*`,
  `/api/*`, `/kernel`, `/pyodide/*`, o worker, o favicon e o `quitURL`).

Lista de BLOQUEIO não serviria: no SEB as regras de bloqueio têm precedência
sobre as de liberação, e não daria para barrar as outras salas sem barrar
também a sala desta prova.

A `startURL` do arquivo é `/?sala=<código>`: o código da prova viaja com a
configuração. Na tela de entrada isso vira o campo já preenchido e, dentro do
SEB, travado (o arquivo vale para uma prova só, então pedir o código seria uma
pergunta de resposta única). O histórico de salas recentes some junto, pelo mesmo
motivo. Quando a sala exige conta, a tela pede matrícula e SENHA e faz o login
ali mesmo, sem o campo de nome: o nome vem da conta, que é a identidade que a
sala usa de qualquer forma. Sem exigência de login, a tela segue pedindo nome e
matrícula, e a matrícula continua sendo o que liga a entrada anônima a uma conta
existente (créditos de IA, restrição por turma).

Do lado do cliente, [`lib/safe-exam-browser.ts`](../client/src/lib/safe-exam-browser.ts)
detecta o navegador seguro apenas para ADAPTAR A TELA:

- a página inicial esconde os atalhos para a área do aluno, o playground e o
  painel do professor, que a configuração bloquearia;
- a sala ([`StudentWorkspace`](../client/src/pages/StudentWorkspace.tsx)) esconde
  as saídas pela interface: o logo vira imagem, e o "Voltar" e o "Sair" somem,
  junto com o "Voltar ao Início" das telas de reentrada bloqueada, de envio
  concluído e do modal de já enviado. A página de entrada está liberada no
  filtro de URL, então esses botões devolveriam o aluno a ela com a prova ainda
  aberta. Sem eles, sair da prova é fechar o SEB, que pede a senha do professor.

O controle de acesso real continua sendo o filtro do SEB mais a validação do
header `X-SafeExamBrowser-ConfigKeyHash` em
[`server/exam-security.ts`](../server/exam-security.ts).

Na área do aluno, a sala que exige SEB troca o botão de entrar pelo download da
configuração dela: entrar por ali abriria o navegador comum, que o servidor
recusa.

### Exceção do gestor (teste da sala)

`checkExamAccess` (SEB e rede) e `checkClassAccess` (turma e login) liberam quem
tem sessão de gestor com direito sobre a sala, testado por `isRoomStaff` em
[`server/authz.ts`](../server/authz.ts): ADMIN em qualquer sala, os demais na
própria. É o que faz o "Testar sala" do Monitor funcionar em navegador comum.
Só a rota `POST /api/rooms/:id/test-join` ignorava a segurança, mas a tela do
aluno lê a sala e a submissão pelas rotas públicas, e elas devolviam 403
`SEB_REQUIRED` logo depois, o que jogava o gestor de volta na tela inicial.

A exceção não é caminho para o aluno: ela exige sessão autenticada de gestor, e o
aluno nunca tem uma. Vale registrar o outro lado: numa máquina onde um professor
deixou a própria sessão do painel aberta, a prova abre fora do SEB. Quem empresta
a sessão do painel já empresta o painel inteiro, então a fronteira de confiança é
a mesma de sempre.

## 1.9 Notificações do aluno num servidor que dorme

O servidor de produção roda no Render e **dorme por inatividade**, então não
existe tarefa agendada acordando a máquina para avisar o aluno de que a entrega
fecha em três horas. O desenho parte daí e separa as notificações em duas
origens, implementadas em
[`server/notifications.ts`](../server/notifications.ts):

| Origem | Quando nasce | Exemplos |
|---|---|---|
| **Evento** | Numa requisição do gestor, com o servidor de pé por definição | senha redefinida, questões publicadas, sala aberta, matrícula, créditos de IA, material publicado, nota lançada |
| **Tempo** | Calculada por DEMANDA, quando alguém acorda o servidor | prazo de entrega (3 dias, 2 dias, 1 dia e 3 horas antes) e os lembretes de "que tal entregar alguns exercícios?" |

O que faz as duas conviverem é o `dedupeKey`: a notificação é identificada pelo
FATO que anuncia, e não pelo instante em que foi criada. Recalcular o mesmo prazo
mil vezes produz uma linha só, garantido por índice único
`(studentAccountId, dedupeKey)`.

Três consequências que valem lembrar antes de mexer:

- `GET /api/my/notifications` **sincroniza antes de responder**. É o aluno
  abrindo a plataforma que dispara o cálculo dos prazos dele. Uma trava de dez
  minutos por aluno evita que a consulta de minuto em minuto do painel refaça a
  varredura toda vez.
- `startNotificationScheduler()` varre todos os alunos a cada 15 minutos. Ela só
  alcança quem não está com a plataforma aberta **enquanto o servidor estiver
  acordado**; a sincronização por demanda cobre o resto.
- Um prazo produz **um** marco por vez, o da janela atual. O aluno que aparece
  faltando um dia recebe o aviso de um dia, não a enfiada dos de três e de dois
  que ele nunca viu porque a máquina estava dormindo.

### Como o aviso chega ao navegador

São dois caminhos, e o aluno recebe pelo primeiro que funcionar:

1. **Web Push (VAPID)**, em [`server/push.ts`](../server/push.ts): chega ao
   sistema operacional com a plataforma FECHADA, que é o caso que importa no
   celular. **Opcional**: sem `VAPID_PUBLIC_KEY` e `VAPID_PRIVATE_KEY` no
   ambiente, nada é enviado e nada quebra.
2. **Aba aberta**: a página descobre o item novo ao consultar a lista e pede ao
   Service Worker que o exiba.

Os dois usam a mesma `tag` (o id da notificação), então o navegador SUBSTITUI em
vez de empilhar: o mesmo aviso nunca aparece duas vezes.

O caminho da aba aberta declara `refetchIntervalInBackground`. Sem ele o React
Query PARA o intervalo quando a aba perde o foco, e o aviso só apareceria com o
aluno olhando para a tela: exatamente o momento em que ele não serve para nada.

### iPhone e iPad: o aplicativo instalado

O Safari entrega Web Push apenas para site **adicionado à Tela de Início**, e a
instalação exige um manifest com `display: standalone`. Daí
[`client/public/manifest.webmanifest`](../client/public/manifest.webmanifest) e
as tags de `client/index.html`. No Android o push já funciona no navegador
comum; ali o manifest só melhora o atalho.

Fora do modo instalado, o iOS nem expõe o `window.Notification`, então a
verificação de suporte diria "este navegador não emite notificações", o que é
falso e não oferece saída. `needsIosInstall()`
([`lib/browser-notifications.ts`](../client/src/lib/browser-notifications.ts))
identifica o caso e o painel troca a mensagem pelo caminho que resolve.

O `start_url` é `/student/portal` porque o aplicativo instalado existe pelas
notificações, que são do aluno; quem não estiver autenticado cai na tela de
entrada dele, que é o destino certo de qualquer forma. O `scope` é `/`, então
todo o resto da plataforma continua abrindo dentro do aplicativo.

O texto **não** viaja no push. O que trafega é o fato (tipo, parâmetros, idioma
da inscrição) e a frase é montada por
[`lib/notification-text.ts`](../client/src/lib/notification-text.ts), o mesmo
módulo da interface. É por isso que [`client/sw.ts`](../client/sw.ts) é
compilado por um plugin do Vite (mesmo desenho do worker do Pyodide) em vez de
escrito à mão em JS: assim ele importa os dicionários de i18n e existe uma fonte
única de strings entre o painel e a notificação do sistema.

### Rotas

| Rota | Quem | Função |
|---|---|---|
| `GET /api/my/notifications` | aluno | Lista, contagem de não lidas e se o push está disponível. **Sincroniza os avisos de tempo antes de responder** |
| `POST /api/my/notifications/:id/read` | aluno | Marca uma como lida |
| `POST /api/my/notifications/read-all` | aluno | Marca todas como lidas |
| `DELETE /api/my/notifications/:id` | aluno | Descarta uma |
| `POST /api/my/notifications/clear-read` | aluno | Remove as já lidas |
| `GET /api/push/public-key` | público | Chave pública VAPID, ou `null` quando o push não está configurado |
| `POST /api/my/push-subscription` | aluno | Registra a inscrição de push deste navegador (com o idioma dele) |
| `DELETE /api/my/push-subscription` | aluno | Remove a inscrição |

## 1.10 Resiliência: fallback de banco

[`server/storage.ts`](../server/storage.ts) expõe uma interface única de persistência.
Se o MongoDB não estiver disponível na inicialização ([`db.ts`](../server/db.ts)),
o sistema cai para **lowdb** (arquivo JSON), permitindo rodar localmente sem infraestrutura.
Veja detalhes em [Banco de Dados](06-banco-de-dados.md).
