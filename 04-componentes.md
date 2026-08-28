# 4. Componentes e Telas

Inventário do frontend em [`client/src/`](../client/src/). Use este documento para
**achar o que já existe antes de criar coisa nova** (ver
[10-manutencao-e-granularidade.md](10-manutencao-e-granularidade.md)).

Para entender o papel de cada tela no produto, ver
[09-contexto-do-produto.md](09-contexto-do-produto.md).

## 4.1 Estrutura de pastas

```
client/src/
├── pages/                    # Telas com rota própria (PascalCase, export default)
├── components/               # Componentes de domínio (PascalCase, export nomeado)
│   ├── ui/                   # Primitivos shadcn/ui (kebab-case)
│   ├── answer-types/         # Editor, renderer e review por tipo de resposta
│   │   └── visual/           # Campos visuais (texto rico, fórmula, planilha, desenho)
│   ├── participation/        # Peças da aba Participação
│   └── playground/           # Peças do Playground
├── hooks/                    # React Query e estado de ambiente (use-kebab-case)
├── lib/                      # Funções puras, sem React (kebab-case)
├── types/                    # Declarações de tipo auxiliares
└── assets/                   # logo-center.png, logo-horizontal.png
```

## 4.2 Providers

Montados em [`App.tsx`](../client/src/App.tsx), nesta ordem:

```mermaid
graph TD
    A[QueryClientProvider] --> B[LanguageProvider]
    B --> C[ThemeProvider]
    C --> D[TooltipProvider]
    D --> E[BackgroundTasksProvider]
    E --> F[Toaster]
    E --> G["Router (wouter)"]
```

| Provider | Arquivo | Fornece |
|---|---|---|
| `QueryClientProvider` | `lib/queryClient.ts` | Cache e mutações do React Query |
| `LanguageProvider` | `components/language-provider.tsx` | `useLanguage()` com `t`, `lang`, `setLang`, e o `LanguageToggle` |
| `ThemeProvider` | `components/theme-provider.tsx` | Tema claro e escuro (next-themes) e o `ThemeToggle` |
| `TooltipProvider` | `components/ui/tooltip.tsx` | Contexto dos tooltips |
| `BackgroundTasksProvider` | `components/background-tasks-provider.tsx` | Tarefas longas de aluno em segundo plano, com indicador na navbar |

`ProtectedRoute` (em `App.tsx`) resolve autenticação, troca de senha obrigatória no
primeiro acesso e restrição por papel.

## 4.3 Telas do professor

| Tela | Rota | Componentes que usa |
|---|---|---|
| `AdminDashboard` | `/admin` | `CreateRoomDialog`, `ExamSecuritySettingsDialog`, `MyProfileDialog`, `BackgroundTasksIndicator`, `PreferencesMenuItems`, `Tabs`, `DropdownMenu`, `AlertDialog` |
| `AdminNotebookEditor` | `/admin/notebook-editor` | `NotebookEditor`, `ExamQuestionsEditor`, `AnswerTypeRenderer`, `RoomFilesDialog`, `LanguageSelectItems`, `CreateRoomDialog` |
| `RoomMonitor` | `/admin/room/:id` | `StudentCard`, `ScheduleEditorDialog`, `RoomFilesDialog`, `NotebookEditor`, `SebGate` |
| `SubmissionViewer` | `/admin/room/:id/submissions/:submissionId` | `NotebookEditor`, `DocumentOutline`, `ActivityMetricsPanel`, `Select` (seletor de envio) |
| `ExamReview` | `/admin/room/:id/review` | `AnswerTypeReview`, `ExerciseAnswerReview`, `AiChatPanel`, `TestResultsPanel`, `FullscreenAnswer`, `Markdown` |
| `AdminDisciplines` | `/admin/disciplines` | `Card`, `Dialog` |
| `AdminDisciplineDetail` | `/admin/discipline/:id` | `DisciplineAiConfigPanel`, `DisciplinePlaygroundsTab`, `MaterialsGrid`, `ClassExams`, `Tabs` |
| `AdminClasses` | `/admin/classes` | `Card`, `Dialog` |
| `AdminClassDetail` | `/admin/class/:id` | `ExerciseGroupsManager`, `ClassParticipation`, `ClassExams`, `MaterialsGrid`, `GroupScheduleDialog`, `GroupAiAssistDialog`, `RichMarkdownEditor`, `AnswerTypeEditor`, `TestsEditorDialog`, `QuestionFilesEditor`, `ExerciseAnswerReview` |
| `AdminStudents` | `/admin/students` | `ImportStudentsDialog`, `StudentCreditsDialog`, `BackgroundTasksIndicator`, `AlertDialog` (resetar senha, excluir e limpar pedidos de recuperação), `Dialog` de informações do aluno (com a edição do nome no próprio painel: clicar no nome ou no lápis troca o texto por um campo), `Table` com `.table-stacked` |
| `AdminUsers` | `/admin/users` | `MyProfileDialog`, `Table`, `Dialog` |
| `AdminQuestionBank` | `/admin/question-bank` | `AnswerTypeEditor`, `QuestionImportDialog`, `ImportPromptDialog`, `TestToolbar`, `QuestionFilesEditor`, `RichMarkdownEditor`, `Table` com `.table-stacked` |
| `AdminQuestionTest` | `/admin/question-test/bank/:id`, `/admin/question-test/exercise/:id` | `QuestionSolveView` (a MESMA superfície da tela do aluno), `QuestionAiActions`, `AiReplyPanel`, `AnswerTypeReview`, `AnswerViewModeToggle`, `PreferencesMenuItems` |
| `AdminMaterials` | `/admin/materials` | `MaterialsGrid` |
| `AdminMaterialEditor` | `/admin/materials/:id` | `RichMarkdownEditor`, `NotionImportDialog`, `DocumentOutline`, `IframeEmbed`, `ResizableImage` |
| `AdminAiSettings` | `/admin/settings/ai` | `AiSettingsDialog`, `Select`, `Card` |
| `AdminChangePassword` | (interstitial) | `Dialog`, `Input` |
| `AuthPage` | `/admin/login` | `Input`, `Button` (tema escuro forçado) |

## 4.4 Telas do aluno

| Tela | Rota | Componentes que usa |
|---|---|---|
| `StudentJoin` | `/` | `Card`, `Input`, `Dialog` (reentrada), histórico em `localStorage` |
| `StudentAuthPage` | `/student/auth` | `Input`, `Dialog` (recuperação) |
| `StudentPortal` | `/student/portal` | `NotificationsBell`, `StudentCreditsCard`, `ChangePasswordDialog`, `PlaygroundAiSettingsDialog`, `PreferencesMenuItems`, `Card` |
| `StudentClassPage` | `/student/class/:id` | `NotificationsBell`, `StudentExerciseGroupSection`, `StudentExerciseCard`, `StudentMaterialsSection`, `ClassExams` |
| `StudentExercisePage` | `/student/exercise/:exerciseId` | `QuestionSolveView` (enunciado, execução, testes e anexos), `AnswerViewModeToggle`, `NotebookEditor` (exercício do tipo notebook), `AiChatPanel`, `AiReplyPanel`, `PlaygroundAiSettingsDialog`, `PreferencesMenuItems`, `NotificationsBell` |
| `StudentWorkspace` | `/student/room/:roomId/submission/:submissionId` | `NotebookEditor`, `StudentExam` (quando a sala é prova), `SebGate` |
| `StudentExam` | (dentro do workspace) | `AnswerTypeRenderer`, `CodeCellEditor`, `FullscreenAnswer`, `QuestionActionBar`, `CodeTerminal`, `ScrollIntoViewOn`, `TestResultsPanel`, `ExamActivityDialog` |
| `StudentMaterialPage` | `/student/material/:id` | `Markdown`, `DocumentOutline`, `IframeEmbed`, `StudentGuideActions`, `NotificationsBell` |
| `StudentPlayground` | `/playground/:language`, `/student/playground/:language`, `/admin/playground/:language` | `StatementAnswerLayout`, `AnswerViewModeToggle`, `PlaygroundGenerateControls`, `NoCreditsSourceDialog`, `NonAiQuestionWarning`, `AnswerTypeRenderer`, `AnswerTypeReview`, `CodeCellEditor`, `CodeTerminal`, `TestResultsPanel`, `AiChatPanel`, `PlaygroundAiSettingsDialog`, `PreferencesMenuItems`, `NotificationsBell` (só no modo `student`) |
| `PlaygroundSetup` | `/playground/setup`, `/student/playground/setup`, `/admin/playground/setup` | `Select`, `Card`, `LanguageSelectItems` |
| `StudentDisciplinePlayground` | `/student/discipline/:disciplineId/playground` | `StudentPlayground` com config da disciplina |
| `not-found` | `*` | 404 |

Uma observação importante: `StudentPlayground` é **a mesma tela** nos três modos
(`anon`, `student`, `admin`), diferenciada pela prop `mode`. Não crie variantes.

Pelo mesmo motivo, `StudentExercisePage` e `AdminQuestionTest` montam a MESMA
superfície de resolução (`QuestionSolveView`): a primeira acrescenta o que é da
entrega (rascunho, envio, métricas, créditos de IA) e a segunda, o que é do teste
(conferir a resposta, gabarito, recomeçar). Toda melhoria na forma de responder
uma questão entra no componente e aparece nas duas.

## 4.5 Componentes de domínio

### Layout e navegação

| Componente | Função |
|---|---|
| `StatementAnswerLayout` | Layout de enunciado e resposta compartilhado por exercício e playground. Divisão automática por orientação, recolher do enunciado, modo de página única. Exporta também `useAnswerViewMode` e `AnswerViewModeToggle` |
| `QuestionSolveView` | **Superfície de resolução de uma questão**: enunciado ao lado da resposta, editor de código, execução (interativa, ou antecipada quando o caminho é o executor remoto), terminal, anexos, testes automáticos e os campos dos demais tipos de resposta. Usada pela tela do aluno e pela de teste da questão. O que varia entre elas entra por prop (persistência, envio, métricas, escopo da IA, rodapé da resposta) |
| `PreferencesMenuItems` | Idioma e tema como itens de um menu já aberto, para headers compactos de celular |
| `BackgroundTasksIndicator` | Indicador de tarefas longas em andamento, na navbar |
| `NotificationsBell` | Sino de notificações do aluno, no header de toda tela da área dele. A superfície da lista é UMA (`NotificationsList`, interna ao arquivo) em dois recipientes: popover ancorado no sino em janela larga e folha de baixo para cima no celular (`useViewport().isMobile` decide). Traz também a faixa que pede a permissão do navegador. Fica fora da sala de prova de propósito: aviso no meio da prova é distração |
| `DocumentOutline` | Sumário navegável de um documento longo |
| `FullscreenAnswer` | Expande a área de resposta mantendo só o header da página visível (mede `[data-page-header]`). Toda tela que embute um componente de resposta precisa marcar o header: sem a marca a expansão começa em 0 e uma barra superior de `z-index` maior cobre o topo do que foi expandido, inclusive o botão de sair |
| `MarqueeOnHover` | Texto longo que desliza ao passar o mouse |
| `QuestionActionBar` | Barra de ações de uma questão de código (executar, testes automáticos e os botões de IA). Com `sticky`, fica fixa no topo da rolagem do painel da resposta: as telas ligam isso na tela dividida de janela larga, onde o painel é alto e rola sozinho, e deixam solta no empilhado, na página única e na visualização corrida da prova |
| `ScrollIntoViewOn` | Card que rola sozinho até ficar visível quando o `trigger` muda. É o que leva o aluno até a resposta da IA recém-gerada, até os testes que começaram a rodar e até a execução manual. Gatilho falso nunca rola, então abrir a questão continua começando do topo |

### Notebook e execução de código

| Componente | Função |
|---|---|
| `NotebookEditor` | Núcleo do notebook: células de código e markdown, execução, saída, figuras, células bloqueadas. Com `initialOutputs` e `onOutputsChange` as SAÍDAS entram e saem do componente, que é o que permite a uma questão de notebook entregar o que o código produziu (e não só o que o aluno escreveu); as saídas são semeadas uma vez na montagem, e trocar de questão é trocar a `key`. Exporta `CodeCellEditor` (editor Monaco de altura automática) e o tipo `NotebookCell`. Com `onExecution(kind)` avisa quem o embute que houve execução ou rodada de testes, sem saber onde a contagem vai parar (métricas da entrega, contadores da sala) |
| `InlineCodeRunner` | Bloco de código executável dentro de um material ou de um teste de questão. Com `onErrorChange`, informa o erro da última execução a quem o embute (é o que habilita o "explicar erro" da IA) |
| `CodeTerminal` | Card da execução manual com cara de terminal, com botão de interromper no cabeçalho e Ctrl+C (só sem texto selecionado, para não roubar o copiar): cabeçalho de janela, fonte monoespaçada, linha de comando, saída, entrada ao vivo no fluxo e a entrada ANTECIPADA dentro dele. Escuro nos dois temas pela classe `dark` no próprio card (ver [03-1-identidade-visual.md](03-1-identidade-visual.md)), sem cor fixa. Usado pelas três telas de questão de código do aluno (exercício de turma, prova e playground). Fica sempre montado onde a tela é de UMA questão (exercício e playground), para o clique em Executar sempre ter resposta na tela; na prova, que na visualização corrida é uma pilha de questões, só aparece quando há entrada antecipada a preencher ou execução a mostrar |
| `TestResultsPanel` | Resultado dos testes de uma questão de código |
| `TestToolbar` | Ações em lote sobre a lista de testes, com geração por IA |
| `TestsEditorDialog` | Edição dos casos de teste de uma questão |
| `BatchInputCard` | Entrada antecipada de execução não interativa, como cartão avulso. Restou no `InlineCodeRunner` (bloco executável de material e teste de questão); nas telas de questão do aluno ela vive dentro do `CodeTerminal` |
| `QuestionFilesEditor` | Anexos de dados da questão, lado do professor, e o interruptor da POLÍTICA de anexo do aluno (`allowStudentFiles`), que aparece quando a tela passa `onAllowStudentFilesChange` |
| `QuestionFilesPanel` | Anexos de uma questão com prévia e download, em duas seções: os do PROFESSOR e os do ALUNO. Com `onStudentFilesChange` o aluno anexa e remove os dele; com `readOnly` o mesmo painel serve à correção (e o título da segunda seção passa a ser "Arquivos do aluno") |

### Tipos de resposta

| Componente | Função |
|---|---|
| `answer-types/AnswerTypeEditor` | Configuração do tipo pelo professor. Exporta `AnswerTypeSelect` e `answerTypeLabel(t, type)`. A prop `context` leva o que a TELA sabe e a config não teria de onde tirar (enunciado e disciplina), hoje usada pela pré-montagem por IA do notebook |
| `answer-types/AnswerTypeRenderer` | Interface de resposta do aluno, por tipo |
| `answer-types/AnswerTypeReview` | Visualização corrigida, com gabarito. Na múltipla escolha de **uma** alternativa mostra veredito (cápsula "Certa resposta" ou "Resposta incorreta"), a resposta esperada e a escolhida; com **várias** marcações mantém a lista item a item, com acerto e erro por alternativa |
| `answer-types/CodeProjectField` e `CodeProjectAnswerField` | Mini projeto multiarquivo, estilo VS Code |
| `answer-types/NotebookAnswerField` | Campo de resposta do tipo `code_notebook`: a ponte entre a resposta serializada (`{ cells }`, com as saídas dentro de cada célula) e o `NotebookEditor`, que é quem desenha o notebook. Não guarda estado do documento (ele vive no editor); semeia a pré-montagem do professor quando a resposta está vazia. Usado nas TRÊS pontas: autoria (pré-montagem e gabarito), resposta do aluno e correção em leitura |
| `answer-types/NotebookAiAssembleButton` | "Montar com IA" das células de uma questão de notebook, a partir do enunciado já escrito. Roda na hora ou em segundo plano (tarefa `notebook-cells` do `BackgroundTasksProvider`) |
| `answer-types/visual/RichTextField` | Texto rico (TipTap), com fórmulas, tabelas e **imagens** (anexar, colar ou arrastar; enviadas ao storage e redimensionáveis pela mesma extensão `ResizableImage` do material) |
| `answer-types/visual/MathField` | Fórmulas (MathLive) |
| `answer-types/visual/SpreadsheetField` | Planilha |
| `answer-types/visual/DrawioField` | Desenho e diagrama (draw.io embutido) |

`answerTypeLabel(t, type)` é a função canônica para exibir o nome de um tipo de
resposta. Use-a sempre que o rótulo puder não ser uma linguagem de código.

### Salas, provas e correção

| Componente | Função |
|---|---|
| `CreateRoomDialog` | Criação de sala e de prova: nome, linguagem, modelo, regras, agendamento. Recebe `disciplineId` do Editor de Notebook e grava na sala (contexto de IA do aluno) |
| `ScheduleEditorDialog` | Agendamento e regras da sala, com exceções por aluno |
| `RoomFilesDialog` | Anexos de dados da sala, vários arquivos por vez (enviados um a um, porque a rota recebe um por requisição) |
| `ExamQuestionsEditor` | Montagem das questões de uma prova ou questionário. O "criar pacote" (2 a 10 do mesmo tipo) tem um bloco recolhido de pré-montagem por IA (disciplina, dificuldade e uma instrução para o pacote inteiro), que gera as questões em série passando os títulos já criados para elas não saírem iguais. Sem `disciplineId` vindo de cima, cada questão ganha o próprio seletor de disciplina. Nos dois tipos com linguagem (código único e projeto de código) os diálogos de IA mostram um seletor de linguagem a mais, porque é ela que a IA usa para escrever código inicial, testes e exemplos |
| `ExamAdvancedSettings` | Regras avançadas da prova, incluindo a config de Safe Exam Browser DA SALA: por padrão herda a pré-configuração do gestor logado, e a opção de config customizada abre as mesmas opções do painel |
| `ExamSecuritySettingsDialog` | Pré-configuração de SEB do gestor (senha de saída) e rede autorizada. É um PADRÃO herdado pelas salas: nenhum arquivo `.seb` sai desta tela |
| `ExamActivityDialog` | Registro de atividade do aluno durante a prova |
| `SebGate` | Bloqueia a tela quando a prova exige Safe Exam Browser ou rede autorizada |
| `StudentCard` | Cartão de um aluno no monitor da sala |
| `ExerciseAnswerReview` | Resposta de um aluno em um exercício, para correção. Com histórico de envios, ganha o seletor de versão (a resposta corrente ou qualquer envio anterior, com aviso quando o aluno editou depois do último) e o `ActivityMetricsPanel` abaixo da resposta. Exporta também `ExerciseAnswerReviewLoader`, que busca a entrega |
| `ActivityMetricsPanel` | Como o aluno trabalhou numa entrega: envios, execuções, rodadas de testes, tempo em foco e fora de foco, e a linha do tempo de copiar e colar. Serve às DUAS entregas, a questão de exercício (`ExerciseAnswerReview`) e a submissão da sala de notebook (`SubmissionViewer`), que passa o próprio título pela prop `title`. É o equivalente do `ExamActivityDialog` da prova, sem bloqueio (exercício é trabalho de casa e aula é aula, e colar de um material é uso legítimo). Exporta `formatDuration`, usada também pela subpágina de métricas |

### Turmas, exercícios e participação

| Componente | Função |
|---|---|
| `ExerciseGroupsManager` | Grupos de exercícios da turma: ordenar por arraste ou pelo menu de ordenação do grupo (customizada, alfabética, alfabética inversa, inverter a customizada e aleatorizar, esta com confirmação), visibilidade, entrega, correção ao vivo, reenvio, IA do grupo, prazo, nota de grupo. O interruptor de reenvio existe em toda questão (agrupada ou avulsa) e no cabeçalho do grupo, que o aplica a todas de uma vez e mostra "reenvio variado" quando elas discordam |
| `GroupScheduleDialog` | Agendamento de um grupo de exercícios |
| `GroupAiAssistDialog` | Ajuda de IA de um grupo, aplicada de uma vez a todas as questões dele (só nesta turma) |
| `ClassExams` | Provas da turma, nas visões de professor e de aluno |
| `ClassParticipation` | Orquestrador da aba Participação, com duas subpáginas (Participação e Métricas). O seletor de exercícios fica FORA delas, porque é o filtro das duas |
| `participation/ParticipationSummary` | Três cartões de resumo |
| `participation/ParticipationExerciseSelector` | Seleção de quais exercícios entram no cálculo |
| `participation/ParticipationStudentList` | Participação por aluno |
| `participation/ParticipationMatrix` | Matriz aluno por exercício, com coluna de nomes fixa |
| `participation/ParticipationMetrics` | Subpágina Métricas: uma linha por aluno com totais, taxas e médias das entregas (envios e reenvios, execuções, rodadas de teste, uso dos testes, copiar e colar, tempo em foco e fora dele, nota média) e a média da turma no rodapé. As médias dividem pelos exercícios INICIADOS, não pelos selecionados |
| `participation/layout.ts` | `PANEL_HEIGHT` e `PANEL_SCROLL`, compartilhados pelos dois painéis lado a lado |
| `participation/order.ts` | Agrupamento e rótulos (`E1`, `E2`) dos exercícios |
| `participation/pct.tsx` | Barra e cor de porcentagem |
| `StudentParticipationDialog` | Entregas de um aluno na turma, abertas da matriz ou da lista. Marca com "N envios" as questões reenviadas |
| `StudentExerciseCard` | Cartão de um exercício na lista da turma do aluno |
| `StudentExerciseGroupSection` | Seção de um grupo na lista do aluno, com carga sob demanda. No cabeçalho, na ponta direita, os selos de quando a entrega abre e de quando fecha (se o professor agendou), seguidos da nota, do comentário e do "entregas encerradas". No celular esse bloco ocupa a linha inteira abaixo do nome, e o prazo é o primeiro dele |

### Alunos e contas

| Componente | Função |
|---|---|
| `ImportStudentsDialog` | Importação de alunos em massa |
| `StudentCreditsCard` | Créditos de IA do aluno, no portal. Com "minha IA" ativa, troca a dica de como ganhar créditos pelo aviso de que nada é consumido |
| `StudentCreditsDialog` | Ajuste de créditos pelo professor |
| `MyProfileDialog` | Perfil do PRÓPRIO gestor logado: nome, sobrenome, email, login e senha (com confirmação). Não mexe em papel, turmas atribuídas nem estado ativo, que são da gestão de usuários |
| `ChangePasswordDialog` | Troca de senha com confirmação para quem já está autenticado. Só valida e confirma; a rota é injetada por `onSubmit` (o portal do aluno passa o `changePassword` de `use-student-auth`) |

### Materiais e conteúdo

| Componente | Função |
|---|---|
| `MaterialsGrid` | Grade de materiais, nas visões de professor e de aluno |
| `StudentMaterialsSection` | Bloco de materiais na página da turma |
| `StudentGuideActions` | Menu de renomear e excluir de um guia didático do próprio aluno. Usado no cartão do guia e na tela de leitura dele |
| `RichMarkdownEditor` | Editor com aba visual (TipTap) e aba Markdown crua. Armazena Markdown. Com `allowImages`, liga o pacote de documento rico (imagem anexada, iframe de link do Drive/Docs, links); com `expandable`, ganha o botão que reabre o editor num diálogo grande, para os casos em que ele vive dentro de um modal |
| `Markdown` | Renderização de Markdown com matemática |
| `Math` | Fórmula KaTeX isolada |
| `Callout.ts` | Extensão de bloco de destaque do TipTap |
| `ResizableImage` | Imagem redimensionável por arraste no editor |
| `IframeEmbed` | Incorporação de link como visualização |
| `NotionImportDialog` | Importação de página do Notion |

O `RichMarkdownEditor` é o mesmo editor do material didático e dos **enunciados**
de questão (banco de questões, exercício de turma e prova), então imagem anexada,
iframe de link do Drive e link valem nos dois: é só passar `allowImages`. A
diferença é a tela cheia. No material vem do `FullscreenAnswer`; dentro de um
modal ela não funciona (o `DialogContent` tem `transform`, que vira bloco de
contenção e prende o `position: fixed` à caixa do modal), e por isso os
enunciados usam `expandable`, que abre o editor num diálogo próprio.

### Banco de questões

| Componente | Função |
|---|---|
| `QuestionImportDialog` | Importação de questões (`xlsx`, `csv`, `json`, Moodle `.mbz`) |
| `ImportPromptDialog` | Prompt para a IA montar questões a partir de um texto |

### Inteligência artificial

| Componente | Função |
|---|---|
| `AiReplyPanel` | Resposta da IA de uma questão (dica, revisão ou explicação do erro), com rolagem até ela ao aparecer |
| `AiChatPanel` | Chat com a IA. Recebe `trigger` como slot, também na forma de função `({ pending }) => ReactNode`, para o botão mostrar que ESTE chat está esperando resposta. O `context` é o mesmo do `/api/ai/student-help`: código-fonte nas questões de código, e o pacote de `buildAnswerHelpContext` nos demais tipos |
| `AiCreditsBadge` | Créditos restantes NAQUELA funcionalidade, junto do botão que gasta. Não renderiza para quem não é cobrado (gestor, anônimo, aluno com IA própria) |
| `QuestionAiActions` | Barra de ajuda de IA de UMA questão (dica, explicar erro ou revisar resposta, e assistente) com a resposta abaixo. Usada nas telas do GESTOR que reproduzem a experiência do aluno: teste de questão do banco e da turma, e prévia do questionário no editor. Ali o escopo é `playground`, então a IA é a do próprio gestor e nada é cobrado. `disciplineId` diz de qual matéria a IA deve falar (só vale no escopo `playground`); em sala e prova quem manda é o `questionId`, e o servidor lê a disciplina da questão gravada. Com `onReply` a resposta NÃO é mostrada aqui: sobe para a tela, que a põe onde quiser (é o que a tela de teste da questão faz, para os botões ficarem na barra de ações e a resposta no fim da coluna) |
| `AiSettingsDialog` | Configuração de provedor, modelo e chave |
| `PlaygroundAiSettingsDialog` | "Minha IA" do aluno ou do visitante anônimo |
| `DisciplineAiConfigPanel` | IA da disciplina |
| `playground/PlaygroundGenerateControls` | Níveis de dificuldade e instrução do aluno |
| `playground/NoCreditsSourceDialog` | Alternativas quando os créditos acabam |
| `playground/NonAiQuestionWarning` | Aviso de que a questão veio do banco, não da IA |
| `DisciplinePlaygroundsTab` | Playgrounds configurados da disciplina |

### Auxiliares

| Componente | Função |
|---|---|
| `LanguageSelectItems` | Itens de seleção de linguagem, lidos do registry `shared/languages.ts` |
| `language-provider` | `useLanguage()` e `LanguageToggle` |
| `theme-provider` | `ThemeProvider` e `ThemeToggle` |
| `background-tasks-provider` | `useBackgroundTasks()`. Tarefas: exclusões e importações em massa, envio de questões para turmas e a pré-montagem das células de uma questão de notebook por IA (`notebook-cells`) |

## 4.6 Biblioteca de UI (`components/ui/`)

Primitivos **shadcn/ui** sobre Radix, estilizados com Tailwind e
`class-variance-authority`. Mais de 40 arquivos, entre eles: `button`, `card`,
`dialog`, `alert-dialog`, `drawer`, `sheet`, `dropdown-menu`, `context-menu`,
`menubar`, `navigation-menu`, `form`, `input`, `input-otp`, `textarea`, `label`,
`checkbox`, `radio-group`, `switch`, `slider`, `select`, `command`, `popover`,
`hover-card`, `tooltip`, `tabs`, `accordion`, `collapsible`, `table`, `badge`,
`avatar`, `separator`, `skeleton`, `progress`, `toast`, `toaster`, `carousel`,
`resizable`, `scroll-area`, `sidebar`, `toggle`, `toggle-group`, `aspect-ratio`,
`breadcrumb`, `pagination`, `calendar`, `chart`.

Import por alias: `@/components/ui/...`.

Não edite um primitivo para atender uma tela: passe `className` (eles usam `cn()`,
que é `twMerge` e desempata classes conflitantes). Editar o primitivo muda todas as
telas de uma vez.

## 4.7 Hooks

### Estado de servidor (React Query)

| Hook | Cobre |
|---|---|
| `use-auth` | Usuário admin, troca de senha obrigatória, perfil próprio (`updateProfile`), logout |
| `use-student-auth` | Sessão do aluno |
| `use-rooms` | Salas, submissões, histórico de envios de uma submissão (`useSubmissionVersions` e `useSubmissionVersion`), reentrada, recuperação de sala |
| `use-classes` | Turmas, exercícios do aluno, participação, matriz, métricas das entregas, entregas e versões enviadas, e UM exercício pelo id na visão do gestor (`useExercise`, que a tela de teste da questão usa por ter URL própria) |
| `use-disciplines` | Disciplinas e playgrounds da disciplina |
| `use-exercise-groups` | Grupos de exercícios, agendamento, IA do grupo, nota de grupo |
| `use-question-bank` | Banco de questões, UMA questão pelo id (`useQuestionBankItem`), geração por IA, importação e exportação |
| `use-question-groups` | Grupos do banco |
| `use-exam` | Prova, correção, ajuda de IA ao aluno, status da IA |
| `use-materials` | Materiais, e os guias didáticos do aluno (gerar, renomear, excluir) |
| `use-execution-mode` | Onde o C++ é compilado. `useCppTarget()` para as telas de execução, `useExecutionSettings()` para o gestor escolher |
| `use-admin-students` | Contas de aluno (criar, alterar o nome com `useRenameStudent`, excluir), pedidos de recuperação (contagem e limpeza de todos), créditos, paginação |
| `use-users` | Contas de professor e monitor |
| `use-ai-settings` | Configuração de IA |
| `use-ai-credits` | Saldo de créditos de IA do solicitante (`useAiCredits`) e invalidação após um uso (`invalidateAiCredits`) |
| `use-playground` | Playground, "minha IA", créditos, origem das questões |
| `use-room-files` | Anexos da sala |
| `use-notebook-draft` | Rascunho local do notebook |
| `use-paginated` | Base de paginação por rolagem, com sentinela |
| `use-notifications` | Mural do aluno: lista, contagem de não lidas, marcar como lida, descartar e limpar. Consulta de minuto em minuto, **inclusive com a aba em segundo plano** (`refetchIntervalInBackground`, sem o qual o React Query para o intervalo e o aviso só apareceria com o aluno olhando para a tela), e também ao voltar o foco. Emite pelo navegador o que chegou desde a última vez, guiado por uma marca-d'água em `localStorage`, e é ele quem pede a permissão e faz a inscrição de push. A emissão tem um dono só: quem passa `emitToBrowser` (o sino) |

### Estado de ambiente e navegador

| Hook | Cobre |
|---|---|
| `use-viewport` | Largura, altura, `isMobile`, `isPortrait` e `splitDirection`, reativos a redimensionamento e rotação. Ver [08-responsividade-mobile.md](08-responsividade-mobile.md) |
| `use-mobile` | Só o booleano `isMobile` (768px). Para novo código, prefira `use-viewport` |
| `use-cpp-kernel` | WebSocket do kernel C++, execução com streaming e `stdin` |
| `use-activity-metrics` | Rastreio da tela de uma entrega: devolve `countRun`/`countTestRun` e reporta ao servidor, em deltas periódicos, os contadores, o copiar/colar (com data e trecho) e o tempo em foco e fora de foco. Recebe o ENDEREÇO da rota, e não o id, porque serve ao exercício de turma e à sala de notebook. Não usa React Query porque não há cache nem invalidação, e o envio final acontece no unmount, com `keepalive` |
| `use-toast` | Notificações efêmeras da própria tela (toasts). Não confundir com `use-notifications`, que é o mural persistente do aluno |

## 4.8 Utilitários (`lib/`)

| Arquivo | Função |
|---|---|
| `utils.ts` | `cn()` (merge de classes Tailwind) |
| `i18n.ts` | Dicionários `ptBR` e `en`, tipo `Dict`, `format()`, `LANGUAGES`. **Fonte única de texto** |
| `language-preference.ts` | Idioma escolhido, por navegador |
| `queryClient.ts` | `QueryClient` e função base de requisição |
| `auth-utils.ts` | Auxiliares de autenticação no cliente |
| `notebook-utils.ts` | Conversão entre células internas e `.ipynb`, pacote ZIP de sala |
| `py-worker.ts` | Ciclo de vida do worker Pyodide, `stdin` e `stdout` |
| `cpp-wasm.ts` | Ciclo de vida do worker de C++, entrada bloqueante por `SharedArrayBuffer`, teto de tempo e bateria de testes no navegador |
| `cpp-target.ts` | Modo de execução configurado, guardado em memória. Fonte única do hook e do corredor de testes |
| `test-runner.ts` | `executeCode()` e `runTests()` para as estratégias de execução. Em C++, a bateria tenta o NAVEGADOR primeiro (uma compilação para N casos), depois o Judge0, depois o local |
| `monaco-setup.ts` | Configuração do Monaco |
| `markdown-math.ts` | Tokenizers de matemática para o Markdown |
| `safe-exam-browser.ts` | `isSafeExamBrowser()`: a tela está aberta dentro do navegador seguro. Só ADAPTA A INTERFACE (a página inicial esconde os atalhos para área do aluno, playground e painel do professor; a sala esconde logo clicável, "Voltar", "Sair" e os "Voltar ao Início", para que sair da prova seja fechar o SEB com a senha do professor). Não é controle de acesso: quem decide é o filtro de URL do SEB e a validação do header no servidor |
| `run-metrics.ts` | `reportRoomExecution(submissionId, kind, questionId?)`: soma 1 ao contador de execução ou de testes de uma questão de sala/prova. Best-effort e silencioso, pelo mesmo motivo do hook de atividade do exercício |
| `room-test.ts` | `startRoomTest(roomId, { reset })`: entra no teste da sala pelo gestor (grava as chaves de sessão do aluno mais `admin_test_room`) e devolve a URL da tela do aluno. Usado pelo Monitor ("Testar sala", que retoma) e pela própria tela de teste ("Reiniciar teste", que recomeça) |
| `material-nav.ts` | Destino do botão voltar do material didático. Monta e lê a origem (`?from=`) que viaja na URL, e resolve o voltar: subpágina sobe para o pai, página de topo volta para a tela de origem e, sem ela, para a tela do escopo do material |
| `question-io.ts` | Importação e exportação de questões |
| `question-files.ts` | Anexos: base64 e escrita no sistema de arquivos do Pyodide |
| `question-import-prompt.ts` | Prompt de importação por IA |
| `moodle-tests.ts` | Leitura de testes de pacote Moodle |
| `notion-import.ts` | Importação do Notion |
| `file-context.ts` | Contexto de arquivos da questão |
| `collapsed-groups.ts` | Grupos recolhidos, por navegador |
| `storage.ts` | Cliente do storage de arquivos: envio de imagem do material, de anexo de questão, de imagem da resposta do aluno (`uploadAnswerImage`) e captura de imagens externas |
| `notification-text.ts` | Traduz o FATO de uma notificação (tipo + parâmetros) na frase exibida, a partir dos dicionários do `i18n.ts`. É o **único** montador de texto de notificação, e por isso é importado pelos dois lados que exibem uma: o painel do sino e o Service Worker (`client/sw.ts`). Exporta também `notificationAge` (o "há 3 min", com formatador próprio para não puxar o date-fns para dentro do Service Worker) e `notificationTag` |
| `browser-notifications.ts` | Ponte com o navegador: suporte, permissão, registro do Service Worker, emissão a partir da aba aberta e inscrição no Web Push. A emissão passa pelo registro (e não por `new Notification(...)`) porque o Android só aceita assim e porque é o Service Worker que sabe para onde levar o clique. Exporta também `needsIosInstall()`: no iPhone e no iPad sem a plataforma instalada o Web Push não existe, e o painel troca o "sem suporte" pelo caminho de adicionar à Tela de Início |
| `i18n-slices/` | **Defasado.** Não use e não rode o gerador. Ver dívidas em [10-manutencao-e-granularidade.md](10-manutencao-e-granularidade.md) |

## 4.9 Composição de uma tela protegida

```mermaid
graph LR
    R["/admin/class/:id"] --> PR[ProtectedRoute]
    PR -->|useAuth ok| ACD[AdminClassDetail]
    ACD --> H1[useClass]
    ACD --> H2[useClassExercises]
    ACD --> H3[useExerciseGroups]
    ACD --> EGM[ExerciseGroupsManager]
    ACD --> CP[ClassParticipation]
    CP --> PM[ParticipationMatrix]
    CP --> PSL[ParticipationStudentList]
    ACD --> CE[ClassExams]
    PR -->|sem usuario| LOGIN["Redirect /admin/login"]
```
