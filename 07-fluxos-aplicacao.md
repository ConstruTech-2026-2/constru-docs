# 7. Fluxos da Aplicação

Diagramas dos principais fluxos de frontend e backend. As rotas referenciadas estão em
[`shared/routes.ts`](../shared/routes.ts) (contrato) e implementadas em
[`server/routes.ts`](../server/routes.ts).

## 7.1 Mapa de endpoints

### Rotas de admin (protegidas por `isAuthenticated`)
| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/api/rooms` | Lista salas do professor logado |
| POST | `/api/rooms` | Cria sala (valida código único) |
| GET | `/api/rooms/:id` | Detalhes da sala (pública na prática) |
| GET | `/api/rooms/get-by-code/:code` | Busca sala por código |
| PATCH | `/api/rooms/:id` | Atualiza sala (recalcula status no agendamento) |
| DELETE | `/api/rooms/:id` | Exclui sala |
| GET | `/api/rooms/:id/submissions` | Submissões da sala |
| POST | `/api/rooms/:id/test-join` | "Testar sala" do Monitor: abre a tela do aluno numa submissão `isTest` do gestor, ignorando status fechado, SEB, rede, turma/login e reentrada. Por ser `isTest`, ela não aparece no monitor nem conta como aluno. Retoma o teste anterior (sempre limpando o envio); com `{ "reset": true }` recomeça do estado inicial da prova |
| GET | `/api/rooms/:id/reentry-requests` | Pedidos de reentrada **pendentes** |
| PATCH | `/api/reentry-requests/:id` | Aprova/nega um pedido |
| PATCH | `/api/rooms/:id/reentry-requests/all` | Aprova/nega todos da sala |
| GET | `/api/submissions/:id/versions` | Histórico de envios de uma submissão de sala (metadados, do mais recente para o mais antigo, sem o conteúdo) |
| GET | `/api/submissions/:id/versions/:versionId` | O notebook de UM envio. Exige que a versão seja daquela submissão: sem a checagem, um id de versão de outro aluno passaria pela permissão da sala aberta na tela |

### Contas de aluno pelo gestor (protegidas por `isAuthenticated`)
Além do CRUD e das ações em massa de `/api/admin/students/*` (criar, importar,
excluir, resetar senha, matricular e créditos), uma rota corrige o nome da conta
e duas cuidam do pedido de recuperação de senha, que é só o carimbo
`resetRequestedAt` na conta:

| Método | Caminho | Descrição |
|--------|---------|-----------|
| PATCH | `/api/admin/students/:id` | Altera o NOME da conta (só ele: a matrícula é a chave de login e das entregas de sala). Propaga o nome às submissões de sala de mesma matrícula, que guardam uma cópia do nome da entrada, sem mexer no `lastUpdated` delas. Responde com a conta pública |
| GET | `/api/admin/students/pending-resets` | Quantos alunos estão com pedido de recuperação em aberto (o contador do filtro na tela de Alunos) |
| POST | `/api/admin/students/pending-resets/clear` | Zera o carimbo de TODOS os que pediram: o contador volta a zero e o selo "Solicitou recuperação" some da lista. Não toca em senha nenhuma, e responde `{ cleared }` |

### Turmas: participação e entregas (protegidas por `isAuthenticated`)
| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/api/classes/:id/participation` | Visão leve: exercícios, grupos e alunos. Não lê submissão nenhuma |
| GET | `/api/classes/:id/participation/matrix` | Estado por aluno e exercício (`none`, `opened`, `progress`, `submitted`) |
| GET | `/api/classes/:id/participation/metrics` | Métricas por aluno e exercício (envios, execuções, rodadas de teste, copiar/colar, tempo em foco e fora dele, nota) mais `exercisesWithTests`. Só os pares com algum sinal viajam; alimenta a subpágina Métricas da aba Participação |
| GET | `/api/classes/:id/students/:studentAccountId/submissions` | Entregas de um aluno na turma (metadados, com `submitCount`) |
| GET | `/api/exercises/:id/student-submission/:studentAccountId` | Uma entrega com enunciado, gabarito, métricas, `versions[]` e `hasUnsubmittedChanges` |
| GET | `/api/exercise-submissions/:id/versions/:versionId` | Conteúdo de UMA versão enviada. Exige que a versão seja daquela submissão: sem a checagem, um id de versão de outro aluno passaria pela permissão do exercício aberto na tela |
| POST | `/api/exercise-groups/:id/resubmission` | Aplica `allowResubmission` a todas as questões do grupo (espelha `/ai-assist`) |

### Rotas de aluno (públicas)
| Método | Caminho | Descrição |
|--------|---------|-----------|
| POST | `/api/join` | Entra na sala (checa status, sessão simultânea, reentrada) |
| GET | `/api/submission/:id` | Carrega submissão (revalida reentrada; marca `used`) |
| PATCH | `/api/submission/:id` | Atualiza conteúdo / submete (`submit: true`). No envio grava uma VERSÃO do notebook (`recordSubmissionVersion`) e soma 1 em `submitCount`. Com a visualização pós-envio liberada o envio pode se repetir, e cada reenvio guarda outra versão |
| POST | `/api/rooms/:id/reentry-request` | Solicita reentrada |
| GET | `/api/rooms/:id/reentry-status/:studentId` | Consulta status do pedido |
| POST | `/api/submission/:id/execution` | Contador de execução de uma questão da sala/prova: `{ kind: "run" \| "test", questionId? }` soma 1 em `runCounts`/`testRunCounts`. Responde `204` mesmo quando não grava: um contador não pode atrapalhar a execução que ele mede |
| POST | `/api/submission/:id/student-files` | Grava a lista de anexos do ALUNO numa questão da sala/prova. A permissão é lida da QUESTÃO gravada (`allowStudentFiles`), nunca do corpo do pedido |
| POST | `/api/submission/:id/activity` | Métricas de esforço da sala de NOTEBOOK em DELTAS: `runs`, `testRuns`, `focusMs`, `blurMs` e `events[]` (copiar, recortar, colar, com data e trecho). Espelha a rota do exercício de turma; a autorização é o próprio id da submissão, como nas demais rotas de sala |

### Exercícios de turma (conta de aluno, `isStudent`)
| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/api/my/classes/:id` | A turma do aluno: grupos VISÍVEIS (nome, contador, nota e comentário do grupo) e a disciplina. Cada grupo traz também `submissionOpensAt` e `submissionClosesAt`, as datas agendadas de abertura e de fechamento da entrega que AINDA vão acontecer (um agendamento já aplicado virou o `submissionOpen` atual). As questões não vêm aqui |
| GET | `/api/my/classes/:id/groups/:groupId/exercises` | Questões de um grupo (carregadas ao expandir) |
| GET | `/api/my/exercises/:id` | Uma questão, criando o rascunho na primeira abertura |
| PATCH | `/api/my/exercise-submissions/:id` | Salva o rascunho, os anexos do próprio aluno (`studentFiles`, só se a questão permitir) e envia (`submit: true`). Com `allowResubmission` (padrão) o envio pode se repetir: cada um grava uma versão e soma 1 em `submitCount`. Sem ele, o primeiro envio tranca a questão (`403`) |
| POST | `/api/my/exercise-submissions/:id/activity` | Métricas de esforço da questão em DELTAS: `runs`, `testRuns`, `focusMs`, `blurMs` e `events[]` (copiar, recortar, colar, com data e trecho) |

### Execução de código
| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/api/cpp/info` | Padrão C++ detectado |
| POST | `/api/execute/cpp` | Compila/executa C++ (não-interativo) |
| WS | `/kernel` | Execução C++ interativa via WebSocket |
| POST | `/api/execute/remote` | Executa uma vez no provider (Judge0/Piston). Aceita também Python e C++, que é o caminho quando a plataforma está configurada para o executor remoto; para essas duas pode responder `503 { unavailable, reason }`, e aí o cliente refaz a execução no ambiente local |
| GET | `/api/execute/languages` | Disponibilidade por linguagem, para a UI |
| POST | `/api/execute/tests` | Bateria de TESTES de Python e C++ no Judge0. Responde `503 { unavailable, reason }` quando o cliente deve refazer tudo no ambiente local |

### Segurança de prova (Safe Exam Browser e rede)
| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET/PUT | `/api/seb/settings` | Pré-configuração de SEB do gestor logado (senha de saída). É o PADRÃO herdado pelas salas, não um arquivo |
| GET/PUT | `/api/exam-security/config` | Allowlist de rede institucional (só `admin`) |
| GET | `/api/exam-security/my-ip` | IP do gestor visto pelo servidor, para montar a allowlist |
| GET | `/api/seb/config/room/:code` | Baixa o `.seb` DAQUELA sala, gerado na hora. Público (o aluno ainda não entrou): a senha de saída sai só como SHA-256 |
| POST | `/api/exam/activity` | Evento de segurança reportado pelo aluno |
| GET | `/api/rooms/:id/activity` | Registro de segurança da sala, para o professor dono |

O arquivo `.seb` é por SALA: o filtro de URL dele libera apenas a página inicial
de entrada por código e a sala em questão (mais a tela de login do aluno quando a
sala exige conta). Não existe um arquivo "do professor" nem "da turma" que sirva
para várias provas. Ver [01-arquitetura.md](01-arquitetura.md).

### Armazenamento de imagens e anexos
| Método | Caminho | Descrição |
|--------|---------|-----------|
| POST | `/api/storage/image` | Imagem do material didático (staff) |
| POST | `/api/storage/file` | Anexo de dados de uma questão (staff) |
| POST | `/api/storage/ingest` | Captura imagens externas de um markdown colado (staff) |
| POST | `/api/storage/answer-image` | Imagem que o ALUNO anexa na resposta de texto rico (conta de aluno, ou `submissionId` para quem entrou pelo código da sala) |
| POST | `/api/storage/answer-file` | Arquivo de DADOS que o ALUNO anexa numa questão que permite (`allowStudentFiles`). Mesma autorização da imagem de resposta; preserva o nome, que é o nome pelo qual o código abre o arquivo. Teto de 8 MB |
| GET | `/api/storage/o/:token` | Serve o binário pela mesma origem (token assinado) |

### Materiais do aluno (conta de aluno, `isStudent`)
| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/api/my/materials` | Materiais publicados do escopo (`global`, `discipline` ou `class`). Na turma, soma os guias didáticos privados do próprio aluno |
| GET | `/api/my/materials/:id` | Um material publicado. Guia privado só para o dono |
| PATCH | `/api/my/materials/:id` | Renomeia um guia do próprio aluno (só o campo `title`) |
| DELETE | `/api/my/materials/:id` | Exclui um guia do próprio aluno |

As duas últimas respondem `404` para qualquer material que não seja um guia do
solicitante, inclusive o de outro aluno: um `403` já revelaria que ele existe.

### Notificações do aluno (conta de aluno, `isStudent`)
| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/api/my/notifications` | Lista (mais recentes primeiro), contagem de não lidas e se o Web Push está disponível. **Sincroniza antes de responder** os avisos que dependem do relógio: é o aluno abrindo a plataforma que dispara o cálculo dos prazos dele, porque o servidor do Render dorme e não há tarefa agendada para acordá-lo. Trava de 10 minutos por aluno |
| POST | `/api/my/notifications/:id/read` | Marca uma como lida |
| POST | `/api/my/notifications/read-all` | Marca todas como lidas |
| DELETE | `/api/my/notifications/:id` | Descarta uma |
| POST | `/api/my/notifications/clear-read` | Remove as já lidas (as não lidas ficam) |
| GET | `/api/push/public-key` | (pública) Chave VAPID, ou `null` quando o Web Push não está configurado no ambiente |
| POST | `/api/my/push-subscription` | Registra a inscrição de push deste navegador, com o idioma dele |
| DELETE | `/api/my/push-subscription` | Remove a inscrição |

### Inteligência artificial (professor, além das já citadas)
| Método | Caminho | Descrição |
|--------|---------|-----------|
| POST | `/api/ai/notebook-cells` | Pré-montagem das células de uma questão de NOTEBOOK a partir do enunciado já escrito (com instrução opcional do professor). É o inverso de `generate-question`: ali o enunciado é a saída, aqui é a entrada. A resposta é `{ cells }`, com id gerado no servidor |

### Inteligência artificial (aluno)
| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/api/ai/credits` | Saldo de créditos por funcionalidade do solicitante. Com `?submissionId=` resolve o aluno da sala (conta pela matrícula ou orçamento de convidado) |
| POST | `/api/ai/student-help` | Dica, explicar erro/revisar resposta e chat (cobra `hints` ou `assistant`). Vale para TODOS os tipos de resposta: em código o contexto é o código-fonte; nos demais, `context.answerType`, `context.question` (estrutura) e `context.answer` (resposta do aluno), montados no cliente por `buildAnswerHelpContext` a partir da config já sanitizada, sem gabarito |
| POST | `/api/ai/playground-question` | Questão do playground (cobra `playground` quando vem da IA) |
| POST | `/api/ai/guide/generate` | Guia didático do aluno (cobra `guides`) |

### Autenticação
| Método | Caminho | Descrição |
|--------|---------|-----------|
| POST | `/api/login` | Login do gestor (Passport + sessão). Na falha responde `401 { message, type, attempts, maxAttempts, locked }`, para a tela mostrar o contador nas últimas tentativas e o aviso de conta bloqueada |
| GET | `/api/auth/user` | Gestor da sessão, sem segredos (`toPublicUser`) |
| POST | `/api/logout` | Encerra a sessão do gestor |
| PATCH | `/api/me/profile` | Perfil do PRÓPRIO gestor: nome, sobrenome, email, login e senha. Recusa com `409` login ou email já em uso. Papel, turmas atribuídas e estado ativo ficam fora (são da gestão de usuários) |
| POST | `/api/me/change-password` | Só a senha do próprio gestor (é a rota da troca obrigatória do 1º acesso) |
| POST | `/api/student-auth/login`, `/logout`, `/change-password`, `/request-reset` | Sessão do aluno, troca da própria senha e pedido de recuperação |
| GET | `/api/student-auth/me` | Aluno da sessão |

A rota de perfil existe separada da gestão de usuários porque lá o solicitante
precisa PODER gerenciar o alvo (um professor não gerencia outro professor, e o
ADMIN raiz não é gerenciável por ninguém), enquanto aqui o alvo é sempre ele mesmo.

## 7.2 Fluxo: aluno entra na sala (`POST /api/join`)

```mermaid
sequenceDiagram
    actor S as Aluno
    participant FE as StudentJoin (React)
    participant API as Express /api/join
    participant DB as storage
    participant WS as kernel-ws (sessões ativas)

    S->>FE: código + nome + matrícula
    FE->>API: POST /api/join
    API->>DB: getRoomByCode(code)
    alt sala não existe
        API-->>FE: 404 Room not found
    end
    API->>API: avalia exceção de agenda do aluno
    alt fora da janela / sala fechada
        API-->>FE: 400 (sala fechada / não aberta)
    end
    API->>DB: getSubmissionByStudent(roomId, studentId)
    API->>WS: isSessionActive(submission.id)?
    alt já há sessão ativa
        API-->>FE: 403 SIMULTANEOUS_CONNECTION
    end
    alt submissão existe e allowReentry=false
        API->>DB: getReentryRequestByStudent(...)
        alt sem pedido aprovado
            API-->>FE: 403 REENTRY_BLOCKED
        end
    end
    opt sem submissão ainda
        API->>DB: createSubmission(defaultNotebook)
    end
    API-->>FE: 200 { token, room, submission }
    FE->>FE: redireciona p/ StudentWorkspace
```

**Erros tratados pelo frontend:** `SIMULTANEOUS_CONNECTION` (já conectado em outro lugar)
e `REENTRY_BLOCKED` (oferece botão "solicitar permissão").

## 7.3 Fluxo: editar, salvar e submeter

```mermaid
sequenceDiagram
    actor S as Aluno
    participant WS as StudentWorkspace
    participant API as PATCH /api/submission/:id
    participant DB as storage

    S->>WS: edita célula
    WS->>API: auto-save (content)
    API->>DB: getSubmission(id) + getRoom(roomId)
    alt já submetido e !allowPostSubmissionView
        API-->>WS: 403 (bloqueado)
    end
    API->>API: valida janela (exceção/agenda)
    alt sala fechada p/ o aluno
        API-->>WS: 403 Room is closed
    else ok
        API->>DB: updateSubmission(content, submit?)
        API-->>WS: 200 submission
    end
    S->>WS: clica "Submeter"
    WS->>API: PATCH com submit=true
    API->>DB: define submittedAt
    API-->>WS: 200 (notebook torna-se somente-leitura)
```

O `StudentWorkspace` também permite salvar manual (Ctrl+S) e baixar o notebook como `.ipynb`.

## 7.3.1 Fluxo: reenvio de um exercício de turma

```mermaid
sequenceDiagram
    actor S as Aluno
    participant EX as StudentExercisePage
    participant API as PATCH /api/my/exercise-submissions/:id
    participant DB as storage

    S->>EX: clica "Enviar"
    EX->>API: submit=true
    API->>DB: grava versão 1 + submitCount=1 + submittedAt
    API-->>EX: 200 (tela trava, banner "Enviado")
    S->>EX: clica "Reenviar"
    Note over EX: só reabre a edição na tela;<br/>a entrega anterior continua valendo
    S->>EX: edita e clica "Reenviar"
    EX->>API: submit=true
    API->>API: allowResubmission? (senão 403)
    API->>DB: grava versão 2 + submitCount=2 + novo submittedAt
    API->>DB: autoGrade recalculado; grade só se autoGraded ou vazia
    API->>DB: nota do GRUPO recalculada (também só se autoGraded ou vazia)
    API-->>EX: 200
```

O professor vê as duas versões no seletor da entrega (aba Participação, modal de
envios do aluno). Quando o aluno edita e NÃO reenvia, a resposta corrente difere
do último envio e a tela avisa (`hasUnsubmittedChanges`).

O recálculo alcança as duas notas, a da QUESTÃO e a do GRUPO, e nas duas a marca
`autoGraded` é o que separa "nota que a máquina pôs" de "nota que o professor
lançou": só a primeira é reescrita. Por isso ela precisa ser gravada já na
CRIAÇÃO da nota de grupo (era o defeito do armazenamento em lowdb: a marca se
perdia no primeiro envio e o reenvio seguinte lia a média como nota do
professor, deixando-a congelada na tentativa anterior).

## 7.4 Fluxo: pedido de reentrada

```mermaid
sequenceDiagram
    actor S as Aluno
    actor P as Professor
    participant FE as Frontend aluno
    participant API as Express
    participant DB as storage
    participant MON as RoomMonitor

    S->>API: POST /api/rooms/:id/reentry-request
    API->>DB: cria/reabre pedido (status=pending)
    API-->>S: pedido pending
    loop polling
        S->>API: GET /reentry-status/:studentId
        API-->>S: status atual
    end
    P->>MON: vê pedidos pendentes
    MON->>API: PATCH /api/reentry-requests/:id {approved}
    API->>DB: updateReentryRequest(approved)
    S->>API: GET /reentry-status devolve approved
    S->>API: GET /api/submission/:id
    API->>DB: marca pedido como "used"
    API-->>S: abre notebook (exige nova aprovação se sair)
```

## 7.5 Fluxo: professor cria e monitora sala

```mermaid
flowchart TD
    L[/admin/login/] -->|Passport| D[AdminDashboard]
    D --> NR{Nova sala?}
    NR -->|sim| CRD[CreateRoomDialog]
    CRD --> CFG[nome · linguagem · modelo<br/>lockCells · allowReentry<br/>postSubmissionView · agenda]
    CFG --> POST[POST /api/rooms]
    POST --> CODE[Sala criada c/ código de 6 chars]
    CODE --> SHARE[Compartilha código]
    D -->|abrir sala| MON[RoomMonitor]
    MON --> SUBS[GET submissions em tempo real]
    MON --> RE[Gerencia reentradas]
    MON --> SCH[ScheduleEditorDialog]
    MON --> DL[Baixa .ipynb individual / .zip]
    MON --> TOG[Abre/Fecha sala]
```

## 7.6 Fluxo: execução de código (Python vs C++)

```mermaid
sequenceDiagram
    actor S as Aluno
    participant NE as NotebookEditor
    participant PW as Pyodide Worker (navegador)
    participant WS as WebSocket /kernel
    participant GPP as cpp-executor (g++)

    alt linguagem = python
        S->>NE: Run
        NE->>PW: postMessage(code)
        PW->>PW: executa em WASM
        PW-->>NE: stdout / stderr / figuras
        NE-->>S: renderiza saída na célula
    else linguagem = cpp
        S->>NE: Run
        NE->>WS: { cellId, code, stdin? }
        WS->>GPP: compila + executa
        GPP-->>WS: stream stdout/stderr
        WS-->>NE: mensagens (streaming)
        NE-->>S: renderiza saída na célula
    end
```

- **Python**: 100% no cliente (Pyodide/WASM); nenhuma carga no servidor; requer COOP/COEP.
- **C++**: compilado no NAVEGADOR (clang em WebAssembly) por padrão, com `cin` interativo;
  cai para o `g++` do servidor (também interativo, por WebSocket) quando o aparelho não
  suporta ou quando o gestor escolhe outro modo. Ver [01-arquitetura.md](01-arquitetura.md).
- **Testes automáticos**: em C++, o navegador primeiro, compilando UMA vez para N casos;
  depois o Judge0; depois o local. Em Python, o Judge0 e depois o Pyodide.
- **Execução manual**: interativa em tudo que roda no navegador ou no kernel do servidor.
  Só o executor remoto pede a entrada antecipada, e aí a caixa aparece sozinha. O
  interruptor de "entrada ao vivo" foi removido.

### Quando a caixa de entrada do C++ abre e fecha

Diferente do Python, o binário do `g++` não avisa que parou para ler. O
[`kernel-manager.ts`](../server/kernel-manager.ts) trabalha com dois palpites, e
os dois podem errar para mais:

1. **Primeira caixa:** ao iniciar, se o código casar com `cin|scanf|getline|gets|getchar`.
   Um `cin` que só aparece em comentário ou num ramo não executado também casa.
2. **Caixas seguintes:** depois de cada `stdin_reply`, e só se o processo ainda
   estiver vivo passados 150 ms (`STDIN_FOLLOWUP_DELAY_MS`). A espera existe
   porque o caso comum é a ÚLTIMA leitura: o programa consome, imprime e encerra
   em poucos milissegundos.

Como os dois palpites erram para mais, **quem fecha a caixa é o fim da execução**:
toda tela que chama `executeLegacyStreaming` limpa o `inputPending` no `finally`,
junto com o estado de "executando". Sem isso a caixa aberta pelo palpite ficava na
tela depois do programa terminar, e o aluno achava que a execução ainda esperava
alguma coisa dele. As telas que fazem isso são `StudentPlayground`,
`StudentExercisePage`, `StudentExam`, `ExamReview`, `NotebookEditor` e
`InlineCodeRunner`.

## 7.7 Fluxo: agendamento automático de salas

```mermaid
flowchart LR
    SCHED["startRoomScheduler()<br/>(job em background)"] --> CHK{Para cada sala}
    CHK --> CALC["computeScheduledStatus<br/>(scheduledOpenAt, scheduledCloseAt, now)"]
    CALC -->|deve abrir| OPEN[status = open]
    CALC -->|deve fechar| CLOSE[status = closed]
    CALC -->|sem mudança| NOOP[mantém]
    OPEN --> DB[(atualiza Room)]
    CLOSE --> DB
```

Exceções por aluno (`scheduleExceptions[]`) são avaliadas em tempo de `join`/`updateSubmission`
e **sobrepõem** o status global da sala para aquele aluno específico.

## 7.7.1 Fluxo: notificação do aluno

Duas origens, uma tabela só. Ver [01-arquitetura.md](01-arquitetura.md) para o
porquê da separação.

```mermaid
flowchart TD
    subgraph EV["Origem 1: EVENTO (gestor age, servidor de pé)"]
      A1[Redefinir senha, publicar questões,<br/>abrir sala, matricular, créditos,<br/>publicar material, lançar nota] --> A2["notify* em server/notifications.ts"]
    end
    subgraph TM["Origem 2: TEMPO (servidor pode estar dormindo)"]
      B1["GET /api/my/notifications<br/>(o aluno acorda o servidor)"] --> B2["syncStudentNotifications()"]
      B3["startNotificationScheduler()<br/>a cada 15min, enquanto acordado"] --> B2
      B2 --> B4[Prazo por vencer: 3d, 2d, 1d, 3h<br/>Lembretes de entrega]
    end
    A2 --> C["createNotificationIfNew()"]
    B4 --> C
    C -->|dedupeKey ja existe| D[Nada acontece]
    C -->|linha nova| E[(Notification)]
    E --> F["sendNotificationPush()"]
    E --> G[Painel do sino na proxima consulta]
    F --> H["Service Worker: evento push"]
    G --> I["Aba aberta pede showNotification ao Service Worker"]
    H --> J[Notificacao do sistema operacional]
    I --> J
```

A mesma `tag` (o id da notificação) nos dois caminhos faz o navegador SUBSTITUIR
em vez de empilhar, então o aviso que chega pelo push e pela aba aberta aparece
uma vez só.

## 7.8 Inicialização do servidor

```mermaid
flowchart TD
    A[server/index.ts] --> B[Headers COOP/COEP]
    B --> C[express.json + urlencoded]
    C --> D["setupKernelWebSocket(httpServer)"]
    D --> E["initDb() conecta ao MongoDB ou ao fallback lowdb"]
    E --> F["registerRoutes() registra auth e as rotas REST"]
    F --> G[Middleware central de erros]
    G --> H{NODE_ENV}
    H -->|production| I[serveStatic]
    H -->|development| J["setupVite (catch-all por último)"]
    I --> K["startRoomScheduler()"]
    J --> K
    K --> K2["startExerciseGroupScheduler()"]
    K2 --> K3["startNotificationScheduler()"]
    K3 --> L["listen(PORT=5000)"]
```
