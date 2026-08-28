# 6. Banco de Dados

## 6.1 Estratégia

A persistência é abstraída por [`server/storage.ts`](../server/storage.ts), que expõe uma
interface única de CRUD. Há dois backends:

- **Primário: MongoDB** via **Mongoose** (modelos em [`server/models/`](../server/models/)).
- **Fallback: lowdb** (arquivo JSON). Se o MongoDB não conectar em
  [`server/db.ts`](../server/db.ts) (`initDb()`), o sistema usa lowdb automaticamente,
  permitindo desenvolvimento sem infraestrutura externa.

> As pastas `migrations/` e `migrations-sqlite/` são **legado** da fase anterior
> (Drizzle + PostgreSQL/SQLite). O esquema atual é gerido diretamente pelos schemas
> Mongoose. Não há migrações ativas.

A fonte de verdade dos tipos é [`shared/schema.ts`](../shared/schema.ts) (Zod), espelhada
pelos schemas Mongoose do servidor.

## 6.2 Diagrama Entidade-Relacionamento

```mermaid
erDiagram
    USER ||--o{ ROOM : "cria (adminId)"
    ROOM ||--o{ SUBMISSION : "contém (roomId)"
    SUBMISSION ||--o{ SUBMISSION_VERSION : "guarda um por envio (submissionId)"
    ROOM ||--o{ REENTRY_REQUEST : "recebe (roomId)"
    ROOM ||--o{ SCHEDULE_EXCEPTION : "embute (scheduleExceptions[])"
    EXERCISE ||--o{ EXERCISE_SUBMISSION : "recebe (exerciseId)"
    EXERCISE_SUBMISSION ||--o{ EXERCISE_SUBMISSION_VERSION : "guarda um por envio (submissionId)"
    STUDENT_ACCOUNT ||--o{ NOTIFICATION : "recebe (studentAccountId)"
    STUDENT_ACCOUNT ||--o{ PUSH_SUBSCRIPTION : "inscreve navegadores (studentAccountId)"

    USER {
        string id PK
        string username "único, esparso (login)"
        string email "único, esparso, opcional"
        string firstName "opcional"
        string lastName "opcional"
        string passwordHash "scrypt"
        enum role "admin | teacher | monitor"
        bool mustChangePassword
        bool active
        array assignedClassIds
        date createdAt
        date updatedAt
    }

    ROOM {
        string id PK
        string code "único, 6 caracteres"
        string name
        string adminId FK "ref User"
        array defaultNotebook "células-modelo"
        enum language "python | cpp"
        enum status "open | closed"
        date scheduledOpenAt "opcional"
        date scheduledCloseAt "opcional"
        array scheduleExceptions "ScheduleException[]"
        bool lockCells "default false"
        bool allowReentry "default true"
        bool allowPostSubmissionView "default false"
        date createdAt
    }

    SUBMISSION {
        string id PK
        string roomId FK "ref Room"
        string studentName
        string studentId
        array content "células do notebook"
        date submittedAt "nulo até submeter"
        date lastUpdated
        number submitCount "envios contados"
        object metrics "execuções, testes, copiar/colar, tempo"
    }

    SUBMISSION_VERSION {
        string id PK
        string submissionId FK "ref Submission"
        string roomId FK "ref Room (cascata de exclusão)"
        number version "1 = envio original"
        array content "notebook como foi enviado"
        date submittedAt
        object metrics "snapshot dos contadores"
    }

    REENTRY_REQUEST {
        string id PK
        string roomId FK "ref Room"
        string studentId "índice composto (roomId, studentId)"
        string studentName
        enum status "pending | approved | denied | used"
        date createdAt
    }

    NOTIFICATION {
        string id PK
        string studentAccountId FK "ref StudentAccount"
        string type "password_reset | exercise_due | ..."
        object params "valores da frase, montada no cliente"
        string link "rota interna do clique"
        string dedupeKey "único por aluno: identidade do FATO"
        date readAt "nulo enquanto não lida"
        date createdAt
    }

    PUSH_SUBSCRIPTION {
        string id PK
        string studentAccountId FK "ref StudentAccount"
        string endpoint "único: o navegador inscrito"
        string p256dh
        string auth
        string lang "idioma daquele navegador"
        date createdAt
    }

    SCHEDULE_EXCEPTION {
        string studentId
        string scheduledOpenAt "ISO, opcional"
        string scheduledCloseAt "ISO, opcional"
    }

    EXERCISE {
        string id PK
        string classId FK "turma dona"
        string title
        bool allowResubmission "default true"
        bool visible
        bool submissionOpen
        bool liveGrading
    }

    EXERCISE_SUBMISSION {
        string id PK
        string exerciseId FK "ref Exercise"
        string studentAccountId FK "ref StudentAccount"
        any content "resposta atual"
        date submittedAt "nulo até enviar"
        number submitCount "envios contados"
        bool autoGraded "a nota vigente é da autocorreção"
        object metrics "execuções, testes, copiar/colar, tempo"
    }

    EXERCISE_SUBMISSION_VERSION {
        string id PK
        string submissionId FK "ref ExerciseSubmission"
        number version "1 = envio original"
        any content "resposta como foi enviada"
        date submittedAt
        number autoGrade "opcional"
        object metrics "snapshot dos contadores"
    }
```

## 6.3 Modelos

### Room: [`server/models/Room.ts`](../server/models/Room.ts)
A entidade central: uma "sala de aula" com notebook-modelo e regras de acesso.

| Campo | Tipo | Notas |
|-------|------|-------|
| `code` | string | **único**, 6 caracteres, usado pelo aluno para entrar |
| `name` | string | Nome da sala |
| `adminId` | string | Referência ao `User` (professor dono) |
| `disciplineId` | string? | Disciplina do CONTEÚDO, só para o contexto de IA do aluno. Vem do topo do Editor de Notebook. Sem ela a matéria é herdada da primeira turma de `allowedClassIds`, e uma sala sem restrição de turma ficaria sem contexto nenhum |
| `defaultNotebook` | array | Células-modelo copiadas para cada nova submissão |
| `language` | `"python" \| "cpp"` | Define qual kernel é usado |
| `status` | `"open" \| "closed"` | Estado atual (pode ser dirigido pelo agendamento) |
| `scheduledOpenAt` | Date? | Abertura automática |
| `scheduledCloseAt` | Date? | Fechamento automático |
| `scheduleExceptions` | `ScheduleException[]` | Janelas individuais por aluno |
| `lockCells` | boolean | Células do modelo ficam read-only |
| `allowReentry` | boolean | Permite reentrar após sair/submeter |
| `allowPostSubmissionView` | boolean | Permite visualizar/editar após submeter |
| `sebRequired` | boolean | A sala só abre dentro do Safe Exam Browser |
| `sebCustomConfig` | boolean | Falso: herda a pré-configuração do gestor dono (`SebSettings`). Verdadeiro: usa `sebConfig` |
| `sebConfig` | `{ quitPassword }` | Config de SEB só desta sala. **Nunca vai para o aluno**: `sanitizeRoomForStudent` a remove, porque a senha de saída fica em texto claro |
| `createdAt` | Date | (automÃ¡tico) |

### Submission: [`server/models/Submission.ts`](../server/models/Submission.ts)
O notebook de um aluno em uma sala (criado no primeiro `join`).

| Campo | Tipo | Notas |
|-------|------|-------|
| `roomId` | string | Sala à qual pertence |
| `studentName` | string | Nome informado pelo aluno (cópia do momento da entrada, porque a sala aceita quem entra sem conta). Quando o gestor corrige o nome de uma conta, `renameStudentSubmissions` propaga o novo nome para as submissões de mesma matrícula, sem tocar no `lastUpdated` |
| `studentId` | string | Matrícula informada pelo aluno |
| `content` | array | Células do notebook (estado atual) |
| `submittedAt` | Date? | Definido ao submeter; torna o notebook somente-leitura |
| `lastUpdated` | Date | Atualizado a cada auto-save |
| `grades` | objeto? | `{ [questionId]: { score, feedback, reviewed } }` (prova) |
| `isTest` | boolean? | Submissão do "Testar sala" do Monitor. `getRoomSubmissions` a exclui, então ela não entra no monitor, na correção, na lista de ausentes nem nas médias da turma |
| `runCounts` | objeto? | `{ [questionId]: número }`: quantas vezes o aluno EXECUTOU o código daquela questão, em PROVA (por questão) e em prova de script único, onde a chave é `RUN_METRICS_SCRIPT_KEY` (`__script__`). A sala de NOTEBOOK não escreve aqui: os contadores dela vivem em `metrics`, porque ali não existe questão para nomear e dois lugares dariam dois números para a mesma pergunta |
| `testRunCounts` | objeto? | Igual, para as rodadas da bateria de TESTES automáticos. Os dois são somados por `incrementSubmissionRunCount` (incremento, não escrita do total) e aparecem no cabeçalho da questão na Correção de Prova |
| `metrics` | objeto? | Métricas de esforço da submissão INTEIRA, no mesmo formato da entrega de exercício (`activityMetricsSchema`): `runCount`, `testRunCount`, `copyCount`, `pasteCount`, `focusMs`, `blurMs` e `entries[]` (linha do tempo de copiar e colar, limitada a `MAX_ACTIVITY_ENTRIES` = 200). Escritas por `incrementSubmissionMetrics`, que soma DELTAS e **não** toca no `lastUpdated`: medir a aula não é o aluno salvando. Alimentadas pela sala de notebook; a prova continua registrando o que ela BLOQUEIA em `ExamActivityLog` |
| `studentFiles` | objeto? | `{ [questionId]: QuestionFile[] }`: anexos que o ALUNO enviou, por questão, e só nas que permitem (`allowStudentFiles`). Gravados por `setSubmissionStudentFiles`, que não toca no `lastUpdated`: anexar dado de apoio não é salvar a resposta |
| `submitCount` | number? | Envios contados (1 no original, 2 no primeiro reenvio) e número da última versão em `SubmissionVersion`. Ausente nas submissões anteriores ao campo, onde um `submittedAt` vale 1 (`submitCountOf` em routes.ts, o mesmo do exercício) |

### SubmissionVersion: [`server/models/SubmissionVersion.ts`](../server/models/SubmissionVersion.ts)
Uma linha por ENVIO do notebook de uma sala, para o professor abrir qualquer
tentativa e não só o estado atual. Espelha `ExerciseSubmissionVersion`.

| Campo | Tipo | Notas |
|-------|------|-------|
| `submissionId` | string | Submissão dona (índice composto com `version`) |
| `roomId` | string | Redundante por conveniência: é por ele que a cascata de exclusão da SALA encontra as versões |
| `version` | number | 1 = envio original |
| `content` | any | O notebook COMO FOI ENVIADO |
| `submittedAt` | Date | Quando aquele envio aconteceu |
| `metrics` | objeto? | Snapshot dos contadores no instante do envio, sem `entries` (a linha do tempo é única e vive na submissão). A diferença entre duas versões é o que o aluno fez entre elas |

É coleção separada, e não um array dentro da submissão, pelo mesmo motivo das
versões de exercício: cada versão carrega o notebook inteiro, e a submissão é
lida na listagem do Monitor a cada atualização.

Quem grava é `recordSubmissionVersion` ([`server/routes.ts`](../server/routes.ts)),
no `PATCH /api/submission/:id` com `submit: true`, ANTES de a submissão ser
atualizada: o resgate da versão 1 das submissões anteriores ao contador precisa do
conteúdo que ainda está gravado.

### ReentryRequest: [`server/models/ReentryRequest.ts`](../server/models/ReentryRequest.ts)
Pedido de permissão para reentrar quando `allowReentry = false`.

| Campo | Tipo | Notas |
|-------|------|-------|
| `roomId` | string | Sala |
| `studentId` | string | Aluno (índice composto com `roomId`) |
| `studentName` | string | Nome do aluno |
| `status` | `"pending" \| "approved" \| "denied" \| "used"` | Ciclo de vida do pedido |
| `createdAt` | Date | (automÃ¡tico) |

**Ciclo de vida do `status`:**

```mermaid
stateDiagram-v2
    [*] --> pending: aluno solicita
    pending --> approved: professor aprova
    pending --> denied: professor nega
    approved --> used: aluno acessa o notebook
    denied --> pending: aluno solicita novamente
    used --> pending: aluno solicita novamente
```

> Regra importante (em [`server/routes.ts`](../server/routes.ts)): ao acessar a submissão
> com reentrada restrita, um pedido `approved` é imediatamente marcado como `used`, e assim
> um *refresh* ou acesso direto pela URL exige **nova** aprovação. Pedidos `denied`/`used`
> voltam a `pending` quando o aluno solicita de novo.

### User: [`server/models/User.ts`](../server/models/User.ts)
Conta de gestor (ADMIN, TEACHER ou MONITOR), autenticada por Passport. O contrato
Zod está em [`shared/models/auth.ts`](../shared/models/auth.ts).

| Campo | Tipo | Notas |
|-------|------|-------|
| `username` | string? | único, esparso. É o login |
| `email` | string? | único, esparso |
| `firstName` / `lastName` | string? | opcionais |
| `profileImageUrl` | string? | opcional |
| `passwordHash` | string? | scrypt (`server/password.ts`). Nunca sai em resposta |
| `adminEnvPasswordHash` | string? | Só o ADMIN raiz usa: hash do `ADMIN_PASSWORD` na última sincronização do boot. É o que deixa o raiz trocar a própria senha sem o boot desfazer. Nunca sai em resposta |
| `role` | `"admin" \| "teacher" \| "monitor"` | padrão `teacher` |
| `mustChangePassword` | boolean | força a troca no 1º acesso |
| `active` | boolean | conta desativada não faz login |
| `failedLoginAttempts` | number | tentativas malsucedidas seguidas. Zera em todo login válido e em toda redefinição de senha |
| `lockedOutAt` | Date? | quando a conta travou por esgotar as 6 tentativas. Ver [01-arquitetura.md](01-arquitetura.md) |
| `assignedClassIds` | string[] | turmas que este gestor vê além das próprias |
| `createdBy` | string? | quem criou (um TEACHER só gerencia os MONITORs que criou) |
| `createdAt` / `updatedAt` | Date | (automático) |

`toPublicUser()` remove `passwordHash` e `adminEnvPasswordHash`: é a única forma
autorizada de devolver um usuário ao cliente.

### ExerciseGroup: [`server/models/ExerciseGroup.ts`](../server/models/ExerciseGroup.ts)
Grupo de questões de uma turma (a "Lista 1" da aba Exercícios).

| Campo | Tipo | Notas |
|-------|------|-------|
| `classId` | string | Turma dona |
| `name` | string | Nome exibido |
| `order` | number | Ordem entre grupos |
| `visible` / `submissionOpen` / `liveGrading` | boolean | Regras aplicadas a todas as questões do grupo |
| `sortMode` | `"custom" \| "alpha" \| "alpha_desc"` | Como as questões são EXIBIDAS. `custom` (padrão) usa o `order` de cada questão (a ordem arrastada); os outros dois ordenam por título **sem** tocar no `order`, e é por isso que voltar para `custom` reencontra a ordem manual. A ordenação é aplicada por `sortExercisesByMode` ([`shared/exercise-order.ts`](../shared/exercise-order.ts)) nos DOIS lados |
| `schedules` | array | Ações agendadas (mostrar/ocultar, abrir/fechar entrega) |

### Exercise: [`server/models/Exercise.ts`](../server/models/Exercise.ts)
Questão da lista de uma turma. Os campos de conteúdo espelham o banco de
questões; o que interessa registrar aqui são as regras de entrega:

| Campo | Tipo | Notas |
|-------|------|-------|
| `visible` / `submissionOpen` / `liveGrading` | boolean | Regras da questão avulsa (dentro de grupo, valem as do grupo) |
| `allowStudentFiles` | boolean? | O ALUNO pode anexar arquivos próprios nesta questão. Desligado por padrão (ausente = desligado). Existe também em `QuestionBankItem` e em `ExamQuestion`, e acompanha a questão quando ela é enviada para uma turma ou usada numa prova |
| `allowResubmission` | boolean | **Padrão true.** O aluno pode enviar de novo depois de entregar, e cada envio guarda uma versão. A permissão mora SEMPRE na questão: o interruptor do cabeçalho do grupo é um atalho que grava o mesmo valor em todas as questões dele (`POST /api/exercise-groups/:id/resubmission`), e por isso o cabeçalho mostra "reenvio variado" quando elas discordam. Guardar a escolha também no grupo criaria duas verdades para a mesma pergunta |

### ExerciseSubmission: [`server/models/ExerciseSubmission.ts`](../server/models/ExerciseSubmission.ts)
A entrega de um aluno em uma questão de turma (criada na primeira abertura).

| Campo | Tipo | Notas |
|-------|------|-------|
| `content` | any | `{ code }` (tipo `single`) ou `NotebookCell[]` (tipo `notebook`) |
| `submittedAt` | Date? | Último envio. Com reenvio liberado a questão continua editável depois dele |
| `grade` / `autoGrade` / `feedback` | | Nota oficial, nota sugerida pela autocorreção e comentário |
| `autoGraded` | boolean? | A `grade` vigente foi escrita pela autocorreção, não pelo professor. É o que deixa o REENVIO atualizar a nota da correção ao vivo sem passar por cima de uma nota lançada à mão: sem a marca, `grade != null` não distingue as duas. As rotas de nota do professor gravam `false` |
| `creditGranted` | boolean? | O +1 crédito de IA da entrega já foi concedido. O reenvio não concede de novo |
| `submitCount` | number? | Quantos envios (1 no original, 2 no primeiro reenvio). Ausente nas entregas anteriores ao campo: ali um `submittedAt` vale 1 (`submitCountOf` em routes.ts) |
| `studentFiles` | `QuestionFile[]`? | Anexos que o ALUNO enviou nesta entrega (só quando a questão permite). Ficam na ENTREGA e não na resposta: a resposta de uma questão de código é a string do código-fonte e não tem onde guardar referência de arquivo, e o professor precisa ver na correção com quais dados aquele código rodou |
| `metrics` | objeto? | Métricas de esforço: `runCount`, `testRunCount`, `copyCount`, `pasteCount`, `focusMs`, `blurMs` e `entries[]` (a linha do tempo de copiar/colar, com data e trecho, limitada a `MAX_EXERCISE_ACTIVITY_ENTRIES` = 200, descartando os mais antigos). Escritas por `incrementExerciseSubmissionMetrics`, que soma DELTAS e **não** toca no `lastUpdated`: contar execução não é o aluno salvando |

### ExerciseSubmissionVersion: [`server/models/ExerciseSubmissionVersion.ts`](../server/models/ExerciseSubmissionVersion.ts)
Uma linha por ENVIO de uma questão de turma, para o professor abrir qualquer
tentativa e não só a última.

| Campo | Tipo | Notas |
|-------|------|-------|
| `submissionId` | string | Entrega dona (índice composto com `version`) |
| `exerciseId` / `studentAccountId` | string | Redundantes por conveniência: é o `exerciseId` que a cascata de exclusão usa |
| `version` | number | 1 = envio original |
| `content` | any | A resposta COMO FOI ENVIADA |
| `submittedAt` | Date | Quando aquele envio aconteceu |
| `autoGrade` | number? | Nota automática calculada naquele envio |
| `metrics` | objeto? | Snapshot dos contadores no instante do envio, sem `entries` (a linha do tempo é única e vive na submissão). A diferença entre duas versões é o que o aluno fez entre elas |

É uma coleção separada, e não um array dentro da submissão, porque cada versão
carrega a resposta inteira: num exercício de notebook isso são centenas de KB por
tentativa, e a submissão é lida em toda listagem de turma.

Ao REENVIAR uma entrega anterior ao contador (`submitCount` ausente e
`submittedAt` presente), `recordExerciseSubmissionVersion` grava primeiro a
versão 1 com o conteúdo antigo. Sem esse resgate o histórico começaria no
reenvio e o envio original desapareceria da tela do professor exatamente no
momento em que passa a existir um segundo.

### ExerciseGroupGrade: [`server/models/ExerciseGroupGrade.ts`](../server/models/ExerciseGroupGrade.ts)
Nota e comentário do GRUPO para um aluno. Além de `grade` e `feedback`, tem
`autoGraded`, com a mesma função da marca homônima na entrega: a média
recalculada no reenvio sobrescreve uma nota automática, nunca uma do professor.

### Notification: [`server/models/Notification.ts`](../server/models/Notification.ts)
Um aviso para UM aluno. Guarda o FATO, nunca o texto pronto: quem monta a frase é
o cliente, com os dicionários de `client/src/lib/i18n.ts`. Gravar a frase
congelaria o idioma no instante em que o evento aconteceu, e o servidor não sabe
em que língua o aluno está lendo.

| Campo | Tipo | Notas |
|-------|------|-------|
| `studentAccountId` | string | Dono do aviso |
| `type` | enum | Um de `NOTIFICATION_TYPES` (`shared/schema.ts`): senha redefinida, prazo de entrega, questões novas, sala aberta, matrícula, lembrete, créditos de IA, material novo, nota lançada |
| `params` | objeto | Valores que entram na frase (nome da turma, título, quantidade, nota). Só dado, nunca rótulo de interface |
| `link` | string? | Rota interna para onde o clique leva |
| `dedupeKey` | string | **Identidade do FATO**, única por aluno (índice único com `studentAccountId`). É ela que deixa a sincronização de prazos rodar a cada consulta sem gerar aviso repetido: o aviso de um dia de um grupo é `exercise_due:g<id>:1d` e existe uma vez só |
| `readAt` | Date? | Nulo enquanto não lida |
| `createdAt` | Date | (automático) |

Há um teto de `MAX_NOTIFICATIONS_PER_STUDENT` (60) por aluno: o painel é um mural
do que está acontecendo agora, não um histórico, e sem o corte a coleção
cresceria sem teto ao longo de um semestre. A poda roda a cada inserção.

A conta apagada leva junto as notificações e as assinaturas de push: uma
assinatura órfã continuaria fazendo o servidor bater no serviço de push a cada
evento.

### PushSubscription: [`server/models/PushSubscription.ts`](../server/models/PushSubscription.ts)
Um navegador inscrito no Web Push. Um aluno pode ter várias (o celular e o
computador do laboratório são inscrições diferentes).

| Campo | Tipo | Notas |
|-------|------|-------|
| `studentAccountId` | string | Dono da inscrição |
| `endpoint` | string | **único**. É a identidade do navegador para o serviço de push, e por isso é a chave: reinscrever o mesmo aparelho atualiza a linha em vez de somar uma cópia que receberia a notificação duas vezes |
| `p256dh` / `auth` | string | Chaves de criptografia da inscrição |
| `lang` | string | Idioma escolhido NAQUELE navegador. Viaja com a inscrição, e não com a conta, porque quem monta a frase é o Service Worker, sem a plataforma aberta para consultar a preferência |
| `createdAt` | Date | (automático) |

### NotebookDraft: [`server/models/NotebookDraft.ts`](../server/models/NotebookDraft.ts)
Rascunho do Editor de Notebook, um por gestor, para continuar de outro computador.

| Campo | Tipo | Notas |
|-------|------|-------|
| `userId` | string | **único**. Dono do rascunho |
| `cells` | array | `NotebookCell[]` do modo Código |
| `language` | CodeLanguage | Linguagem do modo Código |
| `questions` | array | `ExamQuestion[]` do modo Questionário |
| `mode` | `"code" \| "quiz"` | Último modo aberto |
| `disciplineId` | string? | Disciplina escolhida no topo do editor. Viaja com o rascunho para o contexto de IA ser o mesmo em outro computador |
| `updatedAt` | Date | (automático) |

### ExecutionSettings: [`server/models/ExecutionSettings.ts`](../server/models/ExecutionSettings.ts)
Onde o C++ dos alunos é compilado. Só a linha do ADMIN raiz é consultada: o modo
vale para a plataforma inteira. Resolver o dono da turma a cada execução custaria
uma ida ao banco no caminho mais quente da aula para responder uma pergunta cuja
resposta muda uma vez por semestre.

| Campo | Tipo | Notas |
|-------|------|-------|
| `userId` | string | **único**. Sempre o id do ADMIN raiz |
| `cppMode` | `"auto" \| "navegador" \| "servidor" \| "remoto"` | Padrão `auto`. Ver [`shared/execution-mode.ts`](../shared/execution-mode.ts) |
| `updatedAt` | Date | (automático) |

### ExamQuestion (embutida em `Room.questions`)
Não é uma coleção: é o objeto validado por `examQuestionSchema`
([`shared/schema.ts`](../shared/schema.ts)), gravado dentro da sala e do rascunho.
O campo que interessa aqui é o mais recente:

| Campo | Tipo | Notas |
|-------|------|-------|
| `disciplineId` | string? | Matéria DESTA questão, só para o contexto de IA. Existe porque um questionário montado no Editor de Notebook pode misturar disciplinas. Ausente: herda a da sala |

## 6.4 Abstração de acesso (`storage.ts`)

A classe de storage expõe métodos como:

- **Salas:** `getRooms(adminId)`, `getRoom(id)`, `getRoomByCode(code)`, `createRoom()`,
  `updateRoom(id, input)`, `deleteRoom(id)`
- **Submissões:** `getSubmission(id)`, `getSubmissionByStudent(roomId, studentId)`,
  `getRoomSubmissions(roomId)` (só as dos ALUNOS: as de teste do gestor ficam de
  fora), `createSubmission()`, `updateSubmission(id, content, submit)`,
  `reopenTestSubmission(id, content)` (retoma o teste do gestor: mantém o
  conteúdo e limpa o envio), `markLegacyTestSubmissions()` (conversão única no
  boot das submissões de teste anteriores ao campo `isTest`, identificadas pela
  matrícula `TESTE-`), `incrementSubmissionRunCount(id, questionKey, kind)`,
  `incrementSubmissionMetrics(id, delta)` (soma deltas e anexa eventos),
  `setSubmissionStudentFiles(id, questionKey, files)`
- **Versões enviadas de sala:** `createSubmissionVersion()`,
  `getSubmissionVersions(submissionId)` (metadados, do envio mais recente para o
  mais antigo, sem o conteúdo), `getSubmissionVersion(id)`
- **Entregas de exercício:** `getExerciseSubmission(id)`,
  `getExerciseSubmissionByStudent(exerciseId, studentAccountId)`,
  `getExerciseSubmissions(exerciseId)`,
  `getStudentSubmissionsInExercises(ids, studentAccountId)`,
  `createExerciseSubmission()`, `updateExerciseSubmission(id, updates)`,
  `incrementExerciseSubmissionMetrics(id, delta)` (soma deltas e anexa eventos)
- **Versões enviadas:** `createExerciseSubmissionVersion()`,
  `getExerciseSubmissionVersions(submissionId)` (metadados, do envio mais recente
  para o mais antigo, sem o conteúdo), `getExerciseSubmissionVersion(id)`
- **Reentrada:** `getReentryRequests(roomId)`, `getReentryRequestByStudent(roomId, studentId)`,
  `createReentryRequest()`, `updateReentryRequest(id, status)`, `updateAllReentryRequests(roomId, status)`
- **Notificações:** `getStudentNotifications(id)`, `countUnreadNotifications(id)`,
  `createNotificationIfNew(data)` (devolve `undefined` quando o `dedupeKey` já
  existia, e é por isso que a sincronização de prazos pode rodar a cada consulta),
  `markNotificationRead()`, `markAllNotificationsRead()`, `deleteNotification()`,
  `clearReadNotifications()`
- **Assinaturas de push:** `getStudentPushSubscriptions(id)`,
  `upsertPushSubscription(data)`, `deletePushSubscription(endpoint)`

Os handlers de [`server/routes.ts`](../server/routes.ts) usam exclusivamente essa
interface, sem acoplar a regra de negócio ao backend de persistência escolhido.
