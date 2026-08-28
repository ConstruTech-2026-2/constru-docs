# 10. Contexto do Produto

Este documento responde "o que a plataforma faz e para quem", antes de qualquer
detalhe técnico. Se você é um agente de IA chegando ao projeto, comece por aqui.

## 10.1 O que é

O **Colab Arena** é a plataforma de exercícios de programação usada nas disciplinas
de engenharia do Inatel. Ela cobre o ciclo inteiro de uma atividade prática:

1. o professor monta o conteúdo (notebook, lista de exercícios, prova ou banco de questões);
2. o aluno resolve no navegador, com execução real de código;
3. o professor acompanha, corrige e lança nota.

A execução de código acontece de três maneiras, escolhidas pela linguagem
(ver [01-arquitetura.md](01-arquitetura.md)):

- **Python** roda no próprio navegador (Pyodide/WebAssembly), com `numpy`, `pandas`,
  `matplotlib` e `seaborn` disponíveis offline;
- **C++** compila no servidor com `g++`, por WebSocket, com `stdin` interativo;
- **as outras linguagens** (Java, C#, Rust, Go, SQL e mais de 20) vão para um
  executor remoto, sem interação ao vivo: a entrada é informada de uma vez.

Os **testes automáticos** de Python e C++ rodam no Judge0, e não na máquina de quem
executa: é a bateria de testes que multiplica a carga por caso e por aluno. Se o Judge0
estiver fora do ar, ou se a questão depender de anexos de dados ou de pacotes que só
existem no navegador, a rodada volta sozinha para o ambiente local.

## 10.2 Os dois lados da plataforma

### Lado do professor (admin)

Entra com usuário e senha em `/admin/login`. Há três papéis:

| Papel | Pode |
|---|---|
| `admin` | tudo, incluindo gerenciar usuários e a IA global |
| `teacher` | tudo do conteúdo e dos alunos das suas turmas |
| `monitor` | acompanhar salas e turmas atribuídas, sem gerenciar alunos nem banco |

Hierarquia do conteúdo:

```
Disciplina (ex.: C09 Computação Gráfica)
├── Turmas (C09-A, C09-B, C09-C)
│   ├── Grupos de exercícios (Lista 1, Lista 2, ...)
│   │   └── Exercícios (questões)
│   ├── Provas da turma
│   └── Materiais da turma
├── Materiais da disciplina
├── Playgrounds da disciplina
└── Configuração de IA da disciplina
```

### Lado do aluno

Existem **dois caminhos de entrada**, e a diferença importa:

| Caminho | Precisa de conta | Usado para |
|---|---|---|
| **Código de sala** (6 caracteres em `/`) | Não | Aula ao vivo, prova, notebook colaborativo |
| **Portal do aluno** (`/student/auth`) | Sim (matrícula e senha) | Turmas, listas de exercícios, materiais, playground |

O código de sala é o caminho rápido para uma atividade pontual. O portal é o
caminho persistente: o aluno vê as turmas em que está matriculado, o que precisa
entregar, as notas e os materiais.

#### Notificações

Quem tem conta tem um **sino** no header de toda tela da área do aluno, com um
painel flutuante que lista o que aconteceu. Nove coisas viram aviso:

| Aviso | Quando |
|---|---|
| Senha redefinida | O gestor devolveu a senha da conta para a padrão |
| Prazo de entrega | Faltam 3 dias, 2 dias, 1 dia, e o último 3 horas antes de a entrega fechar |
| Questões novas | O professor deixou uma lista (ou uma questão avulsa) visível E aberta para entrega |
| Sala ou prova disponível | Uma sala listada na turma abriu. Quando ela exige navegador seguro, o aviso diz que o caminho é baixar a configuração |
| Matrícula em turma | O aluno foi incluído numa turma |
| Lembrete de entrega | Um mês sem entregar nada, ou cinco dias para um prazo sem nada entregue naquela lista |
| Créditos de IA | O gestor alterou os créditos do aluno |
| Material novo | Material publicado na turma, na disciplina ou no geral |
| Nota lançada | Nota de uma entrega, de um grupo de questões ou de uma prova, com o link para ela |

O aviso não fica só na plataforma: com a permissão do aluno, o **navegador**
emite a notificação no computador ou no celular. Ele pede essa permissão dentro
do próprio painel, nunca de surpresa ao abrir a tela.

No **iPhone e no iPad** há um passo a mais, imposto pelo Safari: só site
adicionado à Tela de Início recebe notificação. O painel reconhece o aparelho e
mostra o caminho ali mesmo, em vez de dizer que o navegador não tem suporte. No
Android e no computador não é preciso instalar nada.

A sala de prova é a única tela do aluno **sem** o sino, de propósito: aviso no
meio da prova é distração, e ali a plataforma já esconde até as saídas da
interface. Como isso funciona por dentro (e por que o servidor dormir no Render
muda o desenho) está em [01-arquitetura.md](01-arquitetura.md).

## 10.3 Os cinco tipos de atividade

Esta é a distinção que mais confunde quem chega ao projeto. São conceitos
diferentes, com telas e modelos diferentes.

### 1. Sala de notebook (`Room` com `mode: "notebook"`)

Notebook estilo Jupyter com células de código e markdown. O professor monta o
modelo no **Editor de Notebook** e abre a sala; os alunos entram pelo código e
cada um recebe uma cópia (`Submission`). O professor acompanha em tempo real no
**Monitor da Sala**.

Recursos: bloqueio de células, execução por célula ou script único, agendamento de
abertura e fechamento, pedido de reentrada, anexos de dados, download em `.ipynb`.

**O envio guarda histórico, e o esforço é medido.** Cada envio do notebook grava
uma versão, e o professor abre qualquer uma delas no seletor de envio do
visualizador de entrega, com download do `.ipynb` daquela tentativa. Quando a
sala libera a visualização pós-envio, o aluno pode reenviar: antes ele já podia
editar depois de entregar, e o auto-save gravava por cima da resposta enviada
sem que nada registrasse um novo envio.

A sala também registra COMO o aluno trabalhou, na mesma régua do exercício de
turma: execuções manuais, rodadas dos testes automáticos, copiar e colar (com
data, hora e o começo do trecho) e o tempo de permanência, separado em foco e
fora de foco. O painel aparece no visualizador de entrega, junto do notebook.
Aqui nada é bloqueado, porque sala de notebook é aula: o que o professor recebe é
o padrão de trabalho, não uma acusação. A PROVA continua com o registro dela, o
que ela bloqueia, no `ExamActivityDialog`.

### 2. Sala de prova ou questionário (`Room` com `mode: "exam"`)

Mesma entidade `Room`, mas dividida em **questões** em vez de células. O
`examKind` separa prova (`exam`) de questionário (`quiz`). Tem regras de segurança
próprias: exigir Safe Exam Browser, restringir por rede da instituição,
restringir a turmas, exigir login, bloquear colar de fora, registrar atividade.
A correção acontece na tela de **Correção de Prova**, com apoio de IA.

A configuração do Safe Exam Browser é **por sala**. O professor mantém uma
pré-configuração no painel (senha de saída), que as salas herdam, e pode marcar
uma configuração customizada só daquela sala ao criá-la ou editá-la. O arquivo
`.seb` nasce da sala e dá acesso a duas telas apenas: a entrada por código e
aquela prova. Na área do aluno, a sala que exige o navegador seguro oferece o
download dessa configuração no lugar do botão de entrar.

Dentro do navegador seguro a prova não tem botão de saída: o "Voltar", o "Sair" e
o "Voltar ao Início" ficam escondidos, porque devolveriam o aluno à tela de
entrada com a prova ainda aberta. Quem encerra a sessão é o professor, fechando o
SEB com a senha de saída.

O gestor da sala é exceção a todas essas regras: o "Testar sala" do Monitor abre
a prova em navegador comum, sem SEB, sem rede autorizada e sem login de aluno, e
qualquer saída do teste volta para o Monitor. O teste também não aparece no
acompanhamento: a submissão nasce marcada como `isTest` e fica fora da lista do
monitor, da correção, dos ausentes e das médias. Entrar de novo RETOMA o que o
gestor já respondeu (menos o estado de enviado, que travaria o teste seguinte), e
o botão "Reiniciar teste", dentro da tela de teste, devolve a prova ao estado em
que o aluno a encontra.

### 3. Exercício de turma (`Exercise` + `ExerciseSubmission`)

Lista de exercícios que vive na turma, sem sala e sem código de entrada. O aluno
acessa pelo portal, a qualquer momento, enquanto a entrega estiver aberta. Cada
exercício é de tipo `single` (uma questão) ou `notebook`.

Organizados em **grupos** (`ExerciseGroup`), que controlam visibilidade, abertura
de entrega, correção ao vivo, prazo e nota de grupo.

O professor pode agendar quando a entrega do grupo abre e quando fecha. **O aluno
vê essas datas**: no cabeçalho do grupo, na tela da turma, aparecem a data e a
hora de fechamento da entrega e, quando também houver abertura agendada, a data e
a hora em que ela abre. Só o que ainda vai acontecer é anunciado, porque um
agendamento já aplicado virou o estado atual da entrega (aberta ou encerrada).

**Reenviar é o padrão.** Depois de entregar, o aluno pode enviar de novo: a
questão trava e o banner oferece "Reenviar", que reabre a edição. Cada envio
guarda uma versão, o contador de envios sobe, e o professor abre qualquer
tentativa no seletor de versão da entrega. A permissão é por questão, e o
cabeçalho do grupo a aplica a todas as questões dele de uma vez. Desligada, o
primeiro envio tranca a questão como antes. Com a correção ao vivo ligada, o
reenvio atualiza a nota automática, mas nunca uma nota lançada pelo professor.

**Como o aluno trabalhou também é registrado.** Em cada exercício a plataforma
conta as execuções manuais e as rodadas dos testes automáticos, registra o
copiar e o colar (com data, hora e o começo do trecho) e mede o tempo de
permanência na página, separando foco de fora de foco. É o mesmo tipo de
registro que a prova faz no monitor da sala, com uma diferença de propósito:
no exercício nada é bloqueado, porque trabalho de casa com material aberto é
uso legítimo. O que o professor recebe é o padrão de trabalho, não uma
acusação. Os contadores de execução e de testes valem também em sala e prova,
por questão, e aparecem na Correção de Prova.

A ordem das questões dentro de um grupo é do professor: ele arrasta uma a uma ou
escolhe uma ordenação pronta no menu do grupo (customizada, alfabética,
alfabética inversa, inverter a ordem customizada atual, ou aleatorizar). As
ordenações alfabéticas mudam só a exibição, então voltar para "customizada"
reencontra a ordem que ele arrastou; arrastar em qualquer momento devolve o
grupo para a ordem customizada. Inverter e aleatorizar reescrevem a ordem
manual, e por isso o sorteio pede confirmação: ele não tem desfazer. O aluno vê
a lista na mesma ordem.

### 4. Banco de questões (`QuestionBank` + `QuestionGroup`)

Acervo reutilizável do professor, por disciplina. Uma questão do banco pode ser
enviada para turmas (virando `Exercise`), usada para montar uma prova, ou sorteada
no playground. Importa e exporta em `xlsx`, `csv`, `json` e Moodle `.mbz`.

### 5. Playground

Prática livre, sem nota. A IA gera a questão (enunciado e testes) no nível de
dificuldade escolhido; sem IA configurada, sorteia do banco, da comunidade ou do
LeetCode. Existe em três modos: anônimo (público, pela página inicial), do aluno
logado, e do professor (que pode salvar a questão gerada no banco).

### O enunciado é um documento rico

Vale para os três lugares onde se escreve uma questão (banco de questões,
exercício de turma e prova): o enunciado aceita imagem anexada (colar, arrastar ou
pelo botão), visualização embutida de link do Google Drive/Docs (iframe),
fórmulas, tabelas, bloco de destaque e link, e pode ser escrito em tela expandida.
É o mesmo editor do material didático. O conteúdo é guardado como Markdown, então
imagem e iframe aparecem também na visualização do aluno (exercício, prova e sala)
e nas telas de correção.

## 10.4 Tipos de resposta de uma questão

Definidos em [`shared/answer-types.ts`](../shared/answer-types.ts). Valem para
prova, banco e exercício de turma. O tipo determina qual editor o aluno vê e como
a correção acontece.

| Tipo | Editor do aluno | Correção |
|---|---|---|
| `code` | Editor de código (Monaco) + testes | Automática pelos testes |
| `code_project` | Vários arquivos, estilo VS Code | Manual |
| `code_notebook` | O editor de NOTEBOOK completo: células de código e de texto, execução por célula, saídas e figuras. O aluno entrega um `.ipynb` | Manual, com apoio de IA lendo as saídas |
| `multiple_choice` | Alternativas | Automática |
| `true_false` | Verdadeiro ou falso por afirmação | Automática |
| `matching` | Correlação de colunas | Automática |
| `fill_blanks` | Lacunas em frase | Automática |
| `fill_table` | Lacunas em tabela | Automática |
| `rich_text` | Documento de texto rico (TipTap), com fórmulas, tabelas e imagens anexadas pelo aluno | Manual |
| `math` | Fórmulas (MathLive) | Manual |
| `spreadsheet` | Planilha | Manual |
| `drawing` | Desenho e diagrama (draw.io) | Manual |
| `open` | O ALUNO escolhe entre texto rico, desenho, fórmulas ou planilha | Manual |

A resposta do aluno é **sempre uma string**: código-fonte em `code`, JSON
serializado nos demais. Isso mantém um único caminho de submissão para todos os tipos.

### A questão de notebook (`code_notebook`)

É o tipo em que o campo de resposta é o **editor de notebook inteiro**, o mesmo da
sala: o aluno escreve nas células, executa cada uma e entrega o notebook com o que
ele produziu. A resposta guarda as células E as SAÍDAS de cada execução (texto e
figuras, com teto de tamanho), e é isso que muda a correção: o professor e a IA
não leem só o código, leem o que ele imprimiu.

Do lado de quem cria a questão, a `config` guarda:

- a **linguagem** do notebook (é ela que vale, não o campo `language` da questão);
- a **pré-montagem das células**, o que o aluno encontra ao abrir: montada à mão,
  gerada por IA a partir do enunciado (botão "Montar com IA", que também roda em
  segundo plano) ou trazida pela geração da questão inteira por IA;
- `lockCells`, que deixa as células do professor somente-leitura;
- um **gabarito opcional** (células de referência resolvidas e/ou a descrição do
  resultado esperado) que NUNCA vai ao aluno e serve à correção e à análise da IA.

Não confunda com a **sala de notebook** (`Room` com `mode: "notebook"`), que é uma
atividade inteira em cima de um notebook sem enunciado nem questões, nem com o
**exercício de turma do tipo `notebook`**, que é a lista antiga sem enunciado. A
questão de notebook é uma QUESTÃO: tem enunciado, peso, nota e vive no banco, na
turma, na prova e no playground como qualquer outro tipo.

### Anexos: os do professor e os do aluno

Toda questão de código (arquivo único, projeto e notebook) pode levar **arquivos
de dados** que o programa abre pelo nome. Eles vêm do professor, e agora existe
uma segunda porta: o interruptor "deixar o aluno anexar arquivos"
(`allowStudentFiles`, desligado por padrão) libera o ALUNO a subir os arquivos que
o código dele precisa.

Os arquivos do aluno ficam gravados na entrega (não na resposta), aparecem
separados dos do professor no painel de anexos e são visíveis na correção: o
professor vê com quais dados aquele código rodou. Quando os dois lados têm um
arquivo de mesmo nome, vale o do aluno, porque foi ele quem escolheu trazer outro
dado.

## 10.5 Inteligência artificial

A IA é opcional e configurável em três níveis, que se sobrepõem nesta ordem:

1. **IA global** (`/admin/settings/ai`, só `admin`): provedor, modelo e chave padrão.
2. **IA da disciplina** (`DisciplineAiConfig`): sobrepõe a global naquela disciplina.
3. **"Minha IA"** do aluno ou do visitante anônimo: chave própria, guardada no
   servidor (aluno logado) ou no navegador (anônimo). Quando presente, libera o
   nível máximo de ajuda.

"Minha IA" é **uma configuração só, geral do aluno**. Ele a abre pelo header do
portal, pelo header do exercício, pelo playground ou pela tela do material: é
sempre o mesmo registro, e vale para todo recurso de IA em que a chave própria é
permitida (playground, dica, explicar erro, assistente, guia didático e
material). Enquanto ela está ativa, nenhum crédito é consumido.

A exceção é **sala e prova**: ali a IA é sempre a do ADMIN raiz e o crédito é
cobrado, porque a chave própria libera o nível `chat` e passaria por cima do
`aiAssist` que o professor definiu para a atividade.

O que a IA faz:

| Onde | Função |
|---|---|
| Banco de questões | Gerar questão completa (enunciado, config, testes) |
| Editor de prova e de exercício | Montar questão a partir de uma instrução, uma por vez ou o pacote inteiro. Nos tipos de código a linguagem é informada no próprio diálogo: ela define o que a IA escreve e fica gravada na questão |
| Playground | Gerar a questão do nível escolhido |
| Exercício e prova do aluno | Dica, explicar erro (código) ou revisar resposta (demais tipos), assistente em chat |
| Teste de questão do gestor | As mesmas dica, revisão e assistente, no teste do banco e da turma e na prévia do questionário, com a IA do próprio gestor e sem cobrar crédito |
| Materiais da turma | Gerar um guia de estudo privado do aluno, que ele mesmo pode renomear e excluir |
| Correção de prova | Sugerir nota e comentário |
| Testes | Gerar casos de teste de uma questão de código |

### De qual matéria a IA fala

O contexto de conteúdo e as instruções vêm da **disciplina** do recurso. Sem
disciplina resolvida, a IA cai no contexto legado por linguagem das
configurações globais, e é assim que uma questão de struct recebia dica sobre
pandas. A resolução, em ordem de prioridade:

| Onde | Disciplina usada |
|---|---|
| Sala e prova | a da QUESTÃO (`ExamQuestion.disciplineId`), depois a da SALA (`Room.disciplineId`), depois a da primeira turma autorizada |
| Exercício de turma | a da turma |
| Material | a do material (ou a da turma dele) |
| Teste do gestor (banco, turma, prévia do questionário) | a informada na tela: a questão do banco, a turma, ou a escolhida no Editor de Notebook |

Nas telas do aluno o servidor NUNCA aceita a disciplina vinda do cliente: ele lê
a do recurso gravado. Só no escopo de teste do gestor (`playground`) a tela
informa qual é, porque ali não existe sala nem turma de onde herdar.

**Uma disciplina resolvida encerra a busca por material de aula**: vale o
contexto dela, ou nenhum. Não há queda para o contexto global nem para o legado
por linguagem, porque esses são material de OUTRA matéria e o prompt os
apresenta como "o que foi ensinado nesta disciplina". Foi o que fazia uma
questão de struct, numa disciplina configurada para C++, receber dica sobre
pandas: a disciplina tinha instruções preenchidas e o contexto vazio, e o balde
`python` das configurações globais entrava no lugar.

A consequência prática é que **preencher só as instruções da disciplina deixa a
IA sem material**: ela passa a dar dicas corretas, porém genéricas. Para dicas
alinhadas ao que foi dado em aula, preencha também o contexto da disciplina em
`/admin/discipline/:id`. Quando a disciplina escolhida não tem configuração de
IA nenhuma, o servidor registra um aviso no log (`[ai] student-help: disciplina
... sem configuração de IA`), que é o que separa "a disciplina não chegou" de
"a disciplina chegou e está vazia".

As instruções seguem outra regra, porque não são material: a da disciplina
primeiro e, sem ela, a global `general`, que é de conduta e vale para qualquer
matéria. O eixo legado por linguagem só entra quando não há disciplina.

No **Editor de Notebook** a disciplina é escolhida no topo e vale para o
documento inteiro (e vai gravada na sala criada). Deixando o topo em "sem
disciplina", cada questão do questionário ganha o próprio seletor, que é o caso
de um questionário que mistura matérias.

O acesso do aluno é limitado por `aiAssist` (`off`, `hints`, `explain`, `chat`) e
por **créditos** (`StudentAccount.aiCredits`), para o custo não escapar.

A dica e o assistente valem para **todos os tipos de resposta**, não só código.
Numa questão de código a IA recebe o código-fonte, a saída e o erro; nos demais
tipos ela recebe o formato da resposta, a estrutura da questão (alternativas,
afirmações, colunas, lacunas) e o que o aluno respondeu, em texto legível. Esse
contexto é montado por `buildAnswerHelpContext`
([`shared/answer-types.ts`](../shared/answer-types.ts)) a partir da config **já
sanitizada** que o aluno recebeu: o gabarito não chega à IA, e por isso o aluno
não consegue pedir a resposta certa ao assistente. O nível `explain`, que em
código é o "explicar erro" de uma execução falha, nos demais tipos vira "revisar
minha resposta".

O `aiAssist` fica gravado em cada questão. Na tela da turma o professor pode
ajustá-lo questão por questão ou pelo cabeçalho do **grupo de exercícios**, que
grava o mesmo nível em todas as questões daquele grupo. O alcance da ação do
grupo é só a turma aberta: o banco de questões e as outras turmas que usam as
mesmas questões ficam como estavam.

O saldo aparece junto do botão que gasta (dica, assistente, guia e geração do
playground), pelo componente `AiCreditsBadge`, além do resumo no portal do aluno. O
contador só existe para quem é cobrado: gestor, visitante anônimo e aluno usando a
própria IA não consomem crédito e não veem o número. Numa sala ou prova, o aluno sem
conta usa um orçamento de convidado, contado por submissão.

## 10.6 Mapa de telas

Rotas em [`client/src/App.tsx`](../client/src/App.tsx). Componentes de cada tela
em [04-componentes.md](04-componentes.md).

### Público e entrada

| Rota | Tela | Para que serve |
|---|---|---|
| `/` | Entrada do aluno | Código de 6 caracteres, nome e matrícula, histórico recente, atalho para o portal e para o playground público |
| `/playground/setup` | Criador de playground (anônimo) | Escolhe linguagem ou tipo teórico antes de praticar |
| `/playground/:language` | Playground (anônimo) | Prática livre sem conta |
| `/student/auth` | Login do aluno | Matrícula e senha, com pedido de recuperação |
| `/admin/login` | Login do professor | Usuário e senha, tema escuro forçado |

### Aluno

| Rota | Tela | Para que serve |
|---|---|---|
| `/student/room/:roomId/submission/:submissionId` | Área de trabalho | Notebook da sala, ou prova quando `mode` é `exam` |
| `/student/portal` | Portal | Turmas do aluno, créditos de IA, playgrounds. No header, o sino de notificações, "minha IA" e a troca da própria senha |
| `/student/class/:id` | Turma | Materiais, playgrounds, grupos de exercícios e provas da turma |
| `/student/exercise/:exerciseId` | Exercício | Enunciado e resposta, com tela dividida ou página única |
| `/student/material/:id` | Material | Leitura do material didático. No guia gerado pelo próprio aluno, o menu de renomear e excluir |
| `/student/discipline/:disciplineId/playground` | Playground da disciplina | Prática configurada pelo professor |
| `/student/playground/setup` e `/student/playground/:language` | Playground do aluno | Prática livre com a conta |

### Professor

| Rota | Tela | Para que serve |
|---|---|---|
| `/admin` | Painel | Salas e provas ativas, criar, importar, duplicar, baixar |
| `/admin/notebook-editor` | Editor de Notebook | Monta o notebook-modelo ou o questionário e cria a sala. No topo escolhe a disciplina do conteúdo (contexto da IA). Testando o questionário, alterna entre a visualização dividida e a vertical, como o aluno faz na sala |
| `/admin/room/:id` | Monitor da Sala | Alunos em tempo real, abrir e fechar, reentrada, agendamento |
| `/admin/room/:id/submissions/:submissionId` | Visualizador de entrega | Notebook de um aluno, com anterior e próximo |
| `/admin/room/:id/review` | Correção de prova | Questão por questão, com nota, comentário e apoio de IA |
| `/admin/disciplines` e `/admin/discipline/:id` | Disciplinas | Turmas, alunos, provas, materiais, playgrounds e IA da disciplina |
| `/admin/classes` e `/admin/class/:id` | Turmas | Exercícios, alunos, participação (com a subpágina de métricas das entregas), provas e materiais da turma |
| `/admin/students` | Alunos | Contas, importação, matrícula em turmas, senha, créditos e os pedidos de recuperação de senha (filtrar por quem pediu e limpar todos os pedidos). No painel de informações do aluno, o nome pode ser corrigido depois de criado: clicar no nome (ou no lápis ao lado) abre o campo ali mesmo |
| `/admin/users` | Usuários | Contas de professor e monitor, e o perfil do próprio usuário logado (também pelo nome dele no header do painel) |
| `/admin/question-bank` | Banco de questões | Acervo, grupos, importação, exportação, geração por IA |
| `/admin/question-test/bank/:id`, `/admin/question-test/exercise/:id` | Testar questão | Responder a questão na MESMA tela do aluno, sem entrega e sem nota, para conferir enunciado, execução, testes e gabarito antes de aplicá-la |
| `/admin/materials` e `/admin/materials/:id` | Materiais | Biblioteca e editor de material didático |
| `/admin/settings/ai` | IA | Provedor, modelo e chave globais |
| `/admin/playground/setup` e `/admin/playground/:language` | Playground do professor | Testar e salvar questões no banco |

## 10.7 Conceitos com nome parecido (não confunda)

| Termo | O que é | O que NÃO é |
|---|---|---|
| **Sala** (`Room`) | Atividade com código de entrada, ao vivo | Não é a turma |
| **Turma** (`ClassGroup`) | Grupo de alunos matriculados | Não é uma atividade |
| **Prova** (`Room` com `mode: "exam"`) | Sala dividida em questões | Não é `Exercise` |
| **Exercício** (`Exercise`) | Questão da lista da turma | Não tem código de entrada |
| **Questão do banco** (`QuestionBank`) | Modelo reutilizável | Não é entregável por si |
| **Grupo de exercícios** (`ExerciseGroup`) | Lista dentro da turma | Não é `QuestionGroup` |
| **Grupo de questões** (`QuestionGroup`) | Pasta dentro do banco | Não é `ExerciseGroup` |
| **Submissão** (`Submission`) | Entrega de sala | Não é `ExerciseSubmission` |
| **Entrega de exercício** (`ExerciseSubmission`) | Entrega de exercício de turma | Não é `Submission` |
