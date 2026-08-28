# 11. Manutenção, Arquitetura e Granularidade

Regras para o projeto continuar navegável depois de dezenas de alterações. Este é
o documento que evita o cenário mais comum de degradação: cada agente adiciona um
componente parecido com um que já existia, e a base cresce sem ficar mais capaz.

## 11.1 Onde cada coisa vive

Decida o lugar do arquivo ANTES de escrever, usando esta tabela:

| O que estou criando | Vai em | Nome |
|---|---|---|
| Tela com rota própria | `client/src/pages/` | `PascalCase.tsx`, export default |
| Componente de domínio reutilizável | `client/src/components/` | `PascalCase.tsx`, export nomeado |
| Editor ou visualizador de tipo de resposta | `client/src/components/answer-types/` | `PascalCase.tsx` |
| Campo visual de resposta (texto rico, planilha, fórmula, desenho) | `client/src/components/answer-types/visual/` | `PascalCaseField.tsx` |
| Peça da aba de participação | `client/src/components/participation/` | `PascalCase.tsx` |
| Peça do playground | `client/src/components/playground/` | `PascalCase.tsx` |
| Primitivo de UI (shadcn) | `client/src/components/ui/` | `kebab-case.tsx` |
| Acesso a dados (React Query) | `client/src/hooks/` | `use-kebab-case.ts` |
| Estado de ambiente ou navegador | `client/src/hooks/` | `use-kebab-case.ts` |
| Função pura, sem React | `client/src/lib/` | `kebab-case.ts` |
| Tipo ou schema usado nos dois lados | `shared/` | `kebab-case.ts` (ex.: `notebook.ts`, o contrato da célula e das saídas) |
| Modelo Mongoose | `server/models/` | `PascalCase.ts` |
| Service Worker (roda fora da página) | `client/` (raiz), compilado para `client/public/` por um plugin do Vite | `kebab-case.ts` (ex.: `sw.ts`) |
| Regra de negócio do servidor | `server/services/` ou módulo próprio | `kebab-case.ts` |

Detalhes de convenção de nomes em [05-padroes-de-nomes.md](05-padroes-de-nomes.md).

## 11.2 Antes de criar, procure

Ordem obrigatória de busca:

1. **`components/ui/`** tem o primitivo? São mais de 40 (botão, diálogo, tabela,
   menu, aba, seleção, tooltip, toast, painel redimensionável e outros).
2. **`components/`** tem o componente de domínio? Ver o inventário em
   [04-componentes.md](04-componentes.md).
3. **`hooks/`** tem o acesso a dados? Quase todo recurso já tem família de hooks
   (`use-classes`, `use-rooms`, `use-question-bank`, `use-exam`, `use-materials`,
   `use-playground`, `use-disciplines`, `use-admin-students`).
4. **`lib/`** tem a função pura? (`test-runner`, `notebook-utils`, `question-io`,
   `markdown-math`, `moodle-tests`, `question-files`).

Só depois de as quatro buscas falharem, crie. Se o que existe está a 80% do que
você precisa, **estenda com uma prop** em vez de duplicar.

Sinais de que você está duplicando:

- o arquivo novo teria mais de metade do corpo igual a um existente;
- você copiou um bloco de JSX de outra tela e trocou dois rótulos;
- o nome que você quer dar é o nome de um arquivo existente com um sufixo
  (`ExerciseCard2`, `HeaderMobile`, `NewParticipationMatrix`).

## 11.3 Granularidade de código

### Quando extrair um componente

Extraia quando **ao menos duas** destas forem verdade:

- o bloco aparece em duas ou mais telas;
- o bloco passa de 80 linhas de JSX;
- o bloco tem estado próprio que o resto da tela não usa;
- o bloco tem uma regra de layout que precisa ser igual em todo lugar (é o caso do
  `StatementAnswerLayout` e do `PreferencesMenuItems`).

**Não** extraia só porque o arquivo é grande. Várias páginas deste projeto passam
de 2000 linhas e isso é aceitável quando o conteúdo é uma sequência de diálogos e
abas daquela tela específica. Extração cega gera indireção sem reuso: o leitor
passa a pular entre cinco arquivos para entender uma tela.

### Tamanhos de referência

| Unidade | Referência | Quando revisar |
|---|---|---|
| Componente reutilizável | até 300 linhas | acima de 400, procure duas responsabilidades |
| Página | até 1000 linhas | acima disso, extraia os DIÁLOGOS para componentes próprios |
| Hook | até 150 linhas | acima disso, separe query de mutação |
| Função | até 50 linhas | acima disso, nomeie os passos intermediários |
| Props de um componente | até 8 | acima disso, agrupe em objeto (`labels`, `config`) |

### Padrões de composição em uso

| Padrão | Onde | Para que |
|---|---|---|
| Objeto de rótulos (`labels`) | `StatementAnswerLayout`, `PlaygroundGenerateControls`, `NonAiQuestionWarning` | O componente não importa o i18n; a tela injeta os textos |
| Slots como `ReactNode` | `StatementAnswerLayout` (`statement`, `answer`, `statementToolbar`), `AiChatPanel` (`trigger`) | Layout compartilhado com conteúdo específico de cada tela |
| Superfície compartilhada de tela | `QuestionSolveView` (tela do exercício do aluno e teste da questão pelo gestor) | Duas telas que mostram a MESMA coisa montam a mesma peça; o que difere entre elas (persistência, envio, métricas, escopo da IA, rodapé) entra por prop. Foi o que acabou com o modal de teste, que ia ficando atrás da tela do aluno a cada melhoria |
| Constante de layout compartilhada | `participation/layout.ts` (`PANEL_HEIGHT`, `PANEL_SCROLL`) | Dois painéis lado a lado que precisam da MESMA altura |
| Hook de estado com persistência | `useAnswerViewMode`, `use-notebook-draft`, `collapsed-groups.ts` | Preferência guardada por navegador |
| Registry central | `shared/languages.ts`, `shared/answer-types.ts` | Fonte única para enum, rótulo, runtime e config |
| Renderer por tipo | `AnswerTypeRenderer`, `AnswerTypeEditor`, `AnswerTypeReview` | Um `switch` por tipo de resposta, em vez de `if` espalhado |

Ao adicionar uma linguagem, um tipo de resposta ou um rótulo, mexa no **registry**,
nunca num `if` de tela.

## 11.4 Comentários

O padrão da casa é comentar **a decisão e o defeito que ela evita**, não o que a
linha faz. Quem lê o código já vê o que ele faz; o que não se recupera é por que
está daquele jeito.

```tsx
// Ruim: narra o código.
// Define o padding para 2 no mobile e 4 no desktop.
className="p-2 sm:p-4"

// Bom: registra a decisão e o defeito evitado.
// Padding menor no celular: com px-4 cada coluna passava de 50px e caberiam
// só duas na tela.
className="px-2 sm:px-4"
```

Comente sempre que:

- o valor escolhido tem um motivo não óbvio (`min-w-0`, `isolate`, `z-30`, `key`
  num componente);
- a alternativa natural foi tentada e não funcionou;
- existe uma ordem obrigatória (rotas do wouter, camadas de z-index, prioridade da
  configuração de IA);
- o código compensa um comportamento de navegador (dimensões defasadas no
  `orientationchange`, `rAF` que não roda em aba em segundo plano).

E nunca use travessão nem seta nos comentários (ver
[00-regras-para-ia.md](00-regras-para-ia.md)).

## 11.5 Regras que sustentam a arquitetura

Estas não são preferências. Quebrá-las cria retrabalho em cascata.

1. **O contrato vive em `shared/`.** Tipo usado por cliente e servidor entra em
   `shared/schema.ts` (Zod) ou `shared/routes.ts`. Nunca redeclare um tipo do
   servidor no cliente.
2. **A tela não fala com `fetch` direto.** Todo acesso a dados passa por um hook
   de `hooks/` sobre React Query, para o cache e a invalidação ficarem num lugar.
   A única exceção existente é o flush de rascunho no `unmount`, que usa
   `keepalive` porque a navegação já começou (e está comentada como exceção).
3. **A persistência passa por `server/storage.ts`.** Rota nunca chama Mongoose
   direto: existe o fallback lowdb, e furar a abstração quebra o modo local.
4. **Toda string visível vai para `i18n.ts`**, nos dois dicionários. Sem texto
   solto no JSX.
5. **Cor sempre por token.** Ver [03-1-identidade-visual.md](03-1-identidade-visual.md).
6. **Mobile é requisito.** Ver [08-responsividade-mobile.md](08-responsividade-mobile.md).
7. **Rotas do wouter são do mais específico para o mais genérico**, e só o
   integrador mexe em `App.tsx`. `/admin/room/:id/review` precisa vir antes de
   `/admin/room/:id`.
8. **`npm run check` limpo** antes de considerar qualquer coisa pronta.
9. **Nunca rode `script/gen-i18n.mjs`.** As fatias estão defasadas e o gerador
   apagaria linhas vivas do `i18n.ts`.
10. **Nunca faça commit em `main`.** Use branch própria.

## 11.6 Roteiro de alterações comuns

### Adicionar uma linguagem de código

1. `shared/languages.ts`: entrada em `CODE_LANGUAGES` e no registry (rótulo,
   `runtime`, id do Monaco, código inicial, nome no provider remoto).
2. Nada mais no frontend: os seletores leem o registry via `LanguageSelectItems`.
3. Atualize [02-tecnologias.md](02-tecnologias.md) se mudou runtime.

### Adicionar um tipo de resposta

1. `shared/answer-types.ts`: entrada em `ANSWER_TYPES`, tipo de `config`, tipo de
   resposta, e as listas (`STRUCTURED_ANSWER_TYPES`, `VISUAL_ANSWER_TYPES` ou
   `CODE_ANSWER_TYPES`, esta última a dos tipos que têm linguagem de programação).
2. Se é autocorrigível, implemente em `autoGradeAnswer` e `isAnswerFilled`.
3. `AnswerTypeEditor` (professor), `AnswerTypeRenderer` (aluno) e
   `AnswerTypeReview` (correção): um caso em cada.
4. Rótulos nos dois dicionários de `i18n.ts`, em `answerTypes`.
5. Atualize a tabela de tipos em [09-contexto-do-produto.md](09-contexto-do-produto.md).
6. Se o tipo tem seletor de linguagem, decida ONDE ela mora e respeite
   `questionLanguageOf`: `code` usa o campo `language` da questão; projeto e
   notebook usam o da `config`, que é o que o campo de resposta lê. Dois lugares
   para a mesma linguagem viram duas respostas divergentes na mesma tela.
7. O tipo aparece sozinho no banco, na turma, na prova e no playground porque
   todos leem o registry. O que NÃO é automático: os `if` de tela que perguntam
   "é código?" (testes, código inicial, anexos). Prefira `answerTypeUsesLanguage`
   a comparar com `"code"`.

### Adicionar uma tela

1. Página em `pages/`, export default.
2. Rota em `App.tsx`, na posição correta de especificidade, dentro de
   `ProtectedRoute` se for do professor.
3. Header seguindo o padrão de [08-responsividade-mobile.md](08-responsividade-mobile.md),
   com `data-page-header`.
4. Textos nos dois dicionários de `i18n.ts`.
5. Linhas novas nas tabelas de [04-componentes.md](04-componentes.md) e
   [09-contexto-do-produto.md](09-contexto-do-produto.md).

### Adicionar um campo persistido

1. `shared/schema.ts`: campo no schema Zod.
2. `server/models/<Modelo>.ts`: campo no schema Mongoose.
3. `server/storage.ts`: propague na leitura e na escrita, incluindo o caminho lowdb.
4. Rota em `server/routes.ts` e contrato em `shared/routes.ts`.
5. Atualize [06-banco-de-dados.md](06-banco-de-dados.md).

### Adicionar um tipo de notificação do aluno

1. `shared/schema.ts`: novo valor em `NOTIFICATION_TYPES`.
2. `client/src/lib/i18n.ts`: título e corpo nos DOIS dicionários.
3. `client/src/lib/notification-text.ts`: um `case` no `switch`, montando a frase
   com os parâmetros. É o único montador de texto, e serve tanto ao painel
   quanto ao Service Worker.
4. `server/notifications.ts`: um gancho de domínio (`notify*`) com a chave de
   deduplicação. A chave identifica o FATO, não o instante: use `dayKey()` para
   o que o professor pode ligar e desligar no mesmo dia, `minuteKey()` para
   colapsar clique duplo, e o id da entidade para o que acontece uma vez só.
5. Chame o gancho na rota (ou no agendador) que produz o fato, **depois** do
   `res.json`, com `void`: notificar é efeito colateral, e uma falha nele não
   pode virar erro na tela do gestor.
6. Ícone novo em `NotificationIcon`, em `components/NotificationsBell.tsx`.
7. Atualize [09-contexto-do-produto.md](09-contexto-do-produto.md) e
   [01-arquitetura.md](01-arquitetura.md).

Aviso que depende do RELÓGIO (e não de uma ação do gestor) não entra em rota
nenhuma: entra em `syncStudentNotifications`, que é chamada quando o aluno pede
a lista. O servidor dorme no Render, então não existe tarefa agendada para
acordá-lo no minuto do prazo.

## 11.7 Dívidas conhecidas

Registradas para ninguém "descobrir" de novo nem tentar consertar por acidente:

| Dívida | Situação |
|---|---|
| `client/src/lib/i18n-slices/` | Defasado. `i18n.ts` é a fonte única. Não rode o gerador |
| Travessões em comentários antigos | Legado. Não escreva novos; corrija ao editar o trecho |
| Páginas acima de 2000 linhas (`AdminClassDetail`, `AdminQuestionBank`, `ExamReview`) | Aceitável hoje. Ao mexer, extraia diálogos, não fatie por linha |
| `docs/historico/` | Registro histórico, sem autoridade. A verdade atual está em `docs/00` a `docs/11` |
| `client/public/sw.js` com ~230 KB | Aceito. O Service Worker importa os dicionários de i18n inteiros para montar a frase da notificação, e qualquer alteração de i18n invalida o arquivo em cache. É o preço de ter uma fonte única de texto entre o painel e a notificação do sistema; a alternativa (uma segunda cópia dos textos) divergiria da interface |
| Ícones do aplicativo gerados do logotipo | `client/public/icon-*.png` e `apple-touch-icon.png` saíram de `client/src/assets/logo-center.png` recortado e centralizado sobre `#fafafa` (a marca ocupa 86% da largura; 73% na versão maskable, para caber no círculo de recorte do Android). Não há script de geração no repositório: para refazer, repita esse enquadramento. O `favicon.png` é anterior e não combina com a marca; trocá-lo é assunto à parte |
| `client/sw.ts` fora do `tsc` | O `tsconfig.json` inclui só `client/src/**`, então o Service Worker é compilado pelo esbuild sem checagem de tipos, igual ao `pyodide.worker.ts`. Ele usa a lib `webworker`, que conflita com a `dom` do resto do programa |
