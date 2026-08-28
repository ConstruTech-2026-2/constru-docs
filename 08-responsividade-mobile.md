# 8. Responsividade Mobile (regra do projeto)

> **Mobile não é polimento: é requisito de aceitação.** A plataforma é usada por
> alunos no celular, em sala e fora dela. Uma tela que só funciona no desktop está
> incompleta, não "pendente de ajuste".

## 8.1 O contrato

Toda tela precisa cumprir isto em **360px de largura**:

1. **A página nunca rola na horizontal.** `document.documentElement.scrollWidth`
   deve ser igual a `window.innerWidth`. Scroll horizontal é permitido apenas
   DENTRO de um container que o justifique (matriz de participação, bloco de
   código, tabela larga por natureza), nunca no `body`.
2. **Nada de conteúdo cortado ou sobreposto.** Título, ações e status precisam
   coexistir: se não cabem na mesma linha, empilham ou vão para um menu.
3. **Alvos de toque de 36px ou mais.** Botões `size="icon"` do projeto já entregam
   isso; não reduza abaixo disso no celular.
4. **O header da página é prioritário.** Nenhum cabeçalho preso de tabela ou
   painel interno passa por cima dele.
5. **Sem texto essencial abaixo de 11px.** Prefira encurtar o texto a diminuir a fonte.

## 8.2 Breakpoints

Padrão do Tailwind, mais um degrau próprio definido em
[`tailwind.config.ts`](../tailwind.config.ts):

| Nome | Largura mínima | Quando usar |
|---|---|---|
| (base) | 0 | Celular em pé. **É o padrão: escreva o mobile primeiro.** |
| `xs` | 420px | Celular largo. Um rótulo a mais que não cabe em 360px |
| `sm` | 640px | Celular em paisagem, tablet pequeno |
| `md` | 768px | Tablet. Fronteira entre "compacto" e "completo" |
| `lg` | 1024px | Desktop. Rótulos longos ao lado dos ícones |
| `xl` | 1280px | Desktop largo. Informação opcional (nome do usuário) |

Regra de decisão:

- **`md`** separa header compacto (com menu de mais ações) de header completo.
- **`sm`** separa cartão empilhado de linha de tabela.
- **`lg`** separa ícone sozinho de ícone com rótulo.

## 8.3 Orientação da janela (não é preferência do usuário)

O hook [`use-viewport.ts`](../client/src/hooks/use-viewport.ts) expõe o viewport de
forma reativa, acompanhando redimensionamento **e rotação do aparelho, sem recarregar**:

```ts
const { width, height, isMobile, isPortrait, splitDirection } = useViewport();
```

`splitDirection` vale `"vertical"` em retrato e `"horizontal"` em paisagem. Ele
existe porque a direção da divisão de tela **não é gosto do usuário**: dividir um
celular em pé em duas colunas deixa cada painel com menos de 200px, o que é
inutilizável. Quem decide é o formato da janela.

Detalhes de implementação que importam:

- a leitura é **síncrona** no evento, sem `requestAnimationFrame`: com rAF a
  atualização ficaria presa enquanto a aba não estivesse compondo quadros, e a
  tela apareceria com a divisão errada ao voltar para o primeiro plano;
- há uma segunda leitura 150ms após `orientationchange`, porque parte dos
  navegadores móveis ainda reporta as dimensões antigas durante o evento;
- o estado mantém a mesma referência quando nada mudou, para o teclado virtual
  não remontar os painéis a cada abertura.

## 8.4 Tela de altura fixa: nunca use `h-screen`

Numa tela que ocupa a janela inteira e rola só por dentro (exercício,
playground, prova, monitor), o `h-screen` do Tailwind resolve para `100vh`, e no
celular `100vh` **inclui a área atrás das barras dinâmicas do navegador**. A tela
fica mais alta que o visível e a página inteira passa a rolar por baixo dessas
barras: o header sai de cena e o aluno acaba com dois scrolls, o externo da
página e o interno do painel.

Use a classe `.h-viewport` de [`client/src/index.css`](../client/src/index.css),
que declara `100vh` como reserva e `100dvh` em seguida (a unidade dinâmica
acompanha a barra em tempo real):

```tsx
<div className="h-viewport overflow-hidden flex flex-col bg-background">
  <header data-page-header className="shrink-0 ...">...</header>
  {/* min-h-0 é obrigatório: sem ele o flex-1 se recusa a encolher abaixo do
      conteúdo e empurra a altura da raiz, recriando o scroll externo. */}
  <main className="flex-1 min-h-0 overflow-hidden">...</main>
</div>
```

Os três pedaços trabalham juntos e nenhum é dispensável:

| Classe | Papel |
|---|---|
| `h-viewport` na raiz | A tela tem exatamente a altura visível |
| `overflow-hidden` na raiz | A página em si não rola; só os painéis internos |
| `min-h-0` no `main` | O `main` pode encolher, em vez de esticar a raiz |

Em uso: `StudentExercisePage`, `StudentPlayground`. O modo de página única
continua rolando normalmente, porque o scroll dele é de um container interno do
`StatementAnswerLayout`, não do documento.

## 8.5 Padrões prontos (reaproveite, não reinvente)

### Enunciado e resposta: `StatementAnswerLayout`

[`components/StatementAnswerLayout.tsx`](../client/src/components/StatementAnswerLayout.tsx)
é o layout compartilhado pela tela de exercício do aluno e pelo playground. Ele
concentra num só lugar a divisão automática por orientação, o recolher do
enunciado e o modo de página única.

```tsx
const { viewMode, toggleViewMode } = useAnswerViewMode("chave_no_localStorage");

<StatementAnswerLayout
  viewMode={viewMode}
  statementOpen={statementOpen}
  onStatementOpenChange={setStatementOpen}
  labels={{ statement, collapseStatement, showStatement }}
  statementToolbar={<FaixaDeAcoesOpcional />}
  statement={<ConteudoRolavelDoEnunciado />}
  answer={<ConteudoDaResposta />}
/>
```

Dois modos de visualização, escolhidos pelo usuário e guardados por navegador:

| Modo | Comportamento |
|---|---|
| `split` | Painéis redimensionáveis. A direção vem de `splitDirection`: empilha em retrato, colunas em paisagem |
| `page` | Página comum de scroll único, enunciado acima e resposta abaixo, igual à visualização vertical da prova |

O botão de alternância é o `AnswerViewModeToggle` do mesmo arquivo. Não crie outro.

O `statementToolbar` (no playground, a faixa de gerar nova questão) muda de
comportamento conforme a direção, de propósito:

| Direção | Faixa |
|---|---|
| Colunas (paisagem) | Fica **fixa** abaixo do cabeçalho. O painel é alto e sobra enunciado visível |
| Empilhado (retrato) | **Rola junto** com o enunciado. Aqui o painel é meia tela, e uma faixa fixa deixaria uma fresta para o enunciado |

A barra de ações da resposta (`QuestionActionBar`, com executar, testes e IA)
segue a mesma regra, e por isso recebe `sticky` da tela em vez de decidir
sozinha:

| Situação | Barra |
|---|---|
| Colunas (paisagem, janela larga) | Fica **fixa** no topo da rolagem do painel. Sem ela, rolar até a saída ou até os testes tirava o "Executar" da tela |
| Empilhado (retrato), página única, visualização corrida da prova | **Rola junto** com o conteúdo. No empilhado ela roubaria altura de um painel curto; na corrida, a barra de uma questão passaria por cima da seguinte |

As margens negativas dela (`-mx-4 -mt-4` mais `-top-4`) casam com o padding de
16px do painel: sem isso, o conteúdo aparecia rolando na faixa de padding acima
da barra. Ao mudar o padding do painel, mude as duas coisas juntas.

Ao escrever o conteúdo passado em `statement` e `answer`: **não** use `h-full` para
centralizar, porque no modo `page` a altura do container é o conteúdo e `h-full`
resolve para zero. Use `min-h-[40vh]`.

### Header compacto com menu de mais ações

Padrão usado em `StudentExercisePage`, `StudentPlayground` e `AdminDashboard`:

```tsx
<header data-page-header className="... px-2 sm:px-4 py-2 sm:py-3 flex items-center gap-2">
  {/* Título: min-w-0 + flex-1 para truncar em vez de empurrar as ações */}
  <div className="flex items-center gap-2 min-w-0 flex-1">
    <BotaoVoltar />
    <div className="min-w-0">
      <h1 className="text-sm sm:text-base truncate">{titulo}</h1>
      <Badge className="shrink-0 max-w-[45vw] truncate">{subtitulo}</Badge>
    </div>
  </div>

  <div className="flex items-center gap-1.5 sm:gap-2 shrink-0">
    {/* Ações completas a partir de md */}
    <div className="hidden md:flex items-center gap-2">...</div>

    {/* A ação principal fica visível em qualquer largura */}
    <BotaoPrincipal />

    {/* O resto vai para o menu compacto abaixo de md */}
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline" size="icon" className="h-9 w-9 md:hidden">
          <MoreVertical className="w-4 h-4" />
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end" className="w-56">
        ...
        <PreferencesMenuItems />
      </DropdownMenuContent>
    </DropdownMenu>
  </div>
</header>
```

O atributo `data-page-header` é medido pelo `FullscreenAnswer` para calcular a
altura útil. Mantenha-o.

`min-w-0` no bloco do título é o detalhe que resolve a sobreposição: sem ele, o
título com `truncate` não encolhe e empurra as ações para fora da tela.

### Idioma e tema em menu compacto: `PreferencesMenuItems`

[`components/PreferencesMenuItems.tsx`](../client/src/components/PreferencesMenuItems.tsx)
renderiza idioma e tema como **itens** de um menu já aberto. Os botões
`LanguageToggle` e `ThemeToggle` são dropdowns completos e não podem virar item de
outro dropdown; onde não cabem dois botões só para preferências, use este bloco.

### Painel flutuante: popover na janela larga, folha no celular

Um painel ancorado num botão do header (o sino de notificações) precisa dos dois
recipientes, e a escolha não é gosto: um `PopoverContent` de 352px numa tela de
360px encosta nas duas bordas, e o teclado virtual disputa espaço com ele.

O padrão é escrever a superfície UMA vez e trocar só o recipiente
(`components/NotificationsBell.tsx`):

```tsx
const { isMobile } = useViewport();

if (isMobile) {
  return (
    <Sheet open={open} onOpenChange={setOpen}>
      <SheetTrigger asChild>{gatilho}</SheetTrigger>
      <SheetContent side="bottom" className="p-0 rounded-t-2xl max-h-[85vh] flex flex-col gap-0">
        {/* O SheetContent exige um título; aqui ele é só para leitor de tela,
            porque o cabeçalho visível já vem dentro do conteúdo. */}
        <SheetTitle className="sr-only">{titulo}</SheetTitle>
        <Conteudo reserveCloseButton />
      </SheetContent>
    </Sheet>
  );
}

return (
  <Popover open={open} onOpenChange={setOpen}>
    <PopoverTrigger asChild>{gatilho}</PopoverTrigger>
    <PopoverContent align="end" className="w-[22rem] p-0">
      <Conteudo />
    </PopoverContent>
  </Popover>
);
```

Dois detalhes que só aparecem testando:

- o `SheetContent` desenha o **próprio** botão de fechar em `right-4 top-4`. Se o
  cabeçalho do conteúdo tem ações na direita, elas ficam por baixo dele. Daí a
  prop `reserveCloseButton`, que acrescenta `pr-11` só no recipiente que precisa;
- a lista rola com `max-h-[60vh] sm:max-h-[380px] overflow-y-auto`, e **não** com
  `ScrollArea`: o viewport do Radix usa `h-full`, que não resolve contra um
  `max-h`, e a lista longa é clipada em vez de rolar. É o mesmo motivo do painel
  de tarefas em segundo plano.

### Tabela que vira cartão: `.table-stacked`

Classe definida em [`client/src/index.css`](../client/src/index.css). Abaixo de
`md`, cada `<tr>` vira um cartão empilhado; de `md` para cima volta a ser tabela.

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
| `cell-title` | Ocupa o resto da linha do checkbox, quebra em mais de uma linha |
| `cell-actions` | Desce para uma faixa própria, com os botões alinhados à esquerda |
| `hidden md:table-cell` | Coluna secundária sai de cena |

Em uso: `AdminStudents`, `AdminQuestionBank`. É a alternativa ao scroll horizontal
que o wrapper do `<Table>` produz quando há muitas colunas.

### Item de lista: empilhar em vez de dividir ao meio

Um item com título à esquerda e status à direita deixa o título com menos de 150px
em 375px. O padrão é empilhar no celular e voltar a uma linha em `sm`:

```tsx
<div className="flex-1 min-w-0 flex flex-col gap-2 sm:flex-row sm:items-center sm:gap-4">
  <div className="min-w-0 sm:flex-1">
    <h3 className="break-words line-clamp-2 sm:line-clamp-none sm:truncate">{titulo}</h3>
    <div className="flex items-center gap-1.5 flex-wrap mt-1.5">{selos}</div>
  </div>
  <div className="flex items-center gap-2 shrink-0">{status}</div>
</div>
```

Em uso: `StudentExerciseCard`, `ExerciseGroupsManager`.

### Cabeçalho de grupo com controles

Com três interruptores à direita, o nome do grupo sobra truncado em duas letras. O
padrão é `flex-wrap` com `basis-full` no bloco do nome, para os controles descerem
uma linha no celular:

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

Em uso: `ExerciseGroupsManager`, `StudentExerciseGroupSection`.

### Abas que não caibam numa linha

Cinco ou seis abas não cabem em 375px. Duas soluções aceitas:

```tsx
{/* Grid de 3 colunas em duas linhas (AdminClassDetail) */}
<TabsList className="grid w-full h-auto grid-cols-3 gap-1 md:h-10 md:grid-cols-5 md:gap-0">

{/* Quebra livre (AdminDisciplineDetail) */}
<TabsList className="flex-wrap h-auto">
```

Em qualquer das duas, o gatilho recebe `min-w-0`, o ícone `shrink-0` e o rótulo
vai dentro de um `<span className="truncate">`.

### Barra de ferramentas densa

Barras com dois grupos de botões que somam mais que a largura da tela (Editor de
Notebook) quebram em linhas em vez de serem cortadas. A altura **acompanha** a
quebra:

```tsx
<div className="... py-2 min-h-16 flex flex-wrap items-center justify-between gap-x-2 gap-y-1.5">
  <div className="flex items-center gap-2 sm:gap-3 flex-wrap min-w-0">{grupoEsquerdo}</div>
  <div className="flex items-center gap-1.5 sm:gap-2 flex-wrap ml-auto">{grupoDireito}</div>
</div>
```

**Nunca combine altura fixa com `flex-wrap`.** A versão anterior deste padrão
tinha `lg:h-16 lg:py-0 lg:flex-nowrap`: de 1024px para cima os dois grupos eram
proibidos de quebrar entre si, mas cada grupo mantinha o `flex-wrap` próprio.
Em largura intermediária o grupo da esquerda quebrava em duas linhas dentro de
uma caixa de 64px e transbordava por cima do conteúdo da página. O defeito
aparecia em toda a faixa de `lg` até a largura em que a barra inteira cabia numa
linha (perto de 1900px nesse editor), e não só num ponto isolado.

`min-h-16` dá o piso de 64px quando tudo cabe numa linha; sem `h-16` a barra
cresce sozinha quando não cabe.

Uma barra assim precisa também de rótulos que saiam de cena antes de forçar a
quebra. Regra prática: ação principal com rótulo desde `sm`, ações de apoio a
partir de `lg`, e as menos usadas (importar, exportar) só em `xl`. Todas com
`title`, que é o que sustenta o modo só-ícone. Quando nem isso basta, o caminho
é o menu de mais ações descrito acima, não empurrar rótulos para `2xl`.

### Cabeçalho preso dentro de container rolável: `isolate`

Um `sticky` com `z-30` dentro de uma tabela competia com o `z-10` do header da
página e passava por cima dele. A correção é local: `isolate` no container
rolável cria um contexto de empilhamento próprio, e os z-index internos passam a
valer só ali dentro.

```tsx
<div className="isolate rounded-xl border overflow-auto max-h-[70vh]">
```

Em uso: `ParticipationMatrix`, `ParticipationStudentList`. **Nunca** resolva esse
tipo de sobreposição subindo o z-index do header da página: a correção certa é
isolar o container interno.

### Coluna fixa de nomes em matriz

Numa matriz aluno por exercício, a coluna de nomes com `min-w-[180px]` e
`whitespace-nowrap` toma quase a tela toda e não sobra espaço para os dados. O
padrão é limitar a largura e truncar no celular, jogando o nome completo no
`title`:

```tsx
className="w-[108px] min-w-[108px] max-w-[108px] px-2 sm:w-auto sm:min-w-[180px] sm:max-w-none sm:px-4"
```

E o padding das células de dados cai para `px-2 py-2` no celular (`sm:px-4 sm:py-3`),
para caberem mais colunas na tela.

## 8.6 Antipadrões

| Não faça | Faça |
|---|---|
| `flex items-center justify-between` sem `min-w-0` no bloco de texto | `min-w-0 flex-1` no bloco de texto e `shrink-0` nas ações |
| Largura fixa acima de 320px sem prefixo | `w-full sm:w-[220px]` |
| `px-6` fixo no container | `px-4 sm:px-6` |
| `text-3xl` fixo em título de página | `text-2xl sm:text-3xl` |
| Fila de botões `size="lg"` sem quebra | `flex-wrap` e `w-full sm:w-auto` |
| Subir o z-index do header para vencer uma tabela | `isolate` no container da tabela |
| `h-full` para centralizar em container de altura automática | `min-h-[40vh]` |
| Esconder a ação principal num menu | Ação principal sempre visível; o resto no menu |
| Deixar o usuário escolher a direção da divisão | `useViewport().splitDirection` decide |
| `h-screen` em tela de altura fixa | `h-viewport` mais `overflow-hidden` na raiz |
| `flex-1` sem `min-h-0` num container de altura fixa | `flex-1 min-h-0` |
| Altura fixa (`h-16`) num container `flex-wrap` | `min-h-16`: quem quebra precisa poder crescer |
| Faixa de ações fixa dentro de painel empilhado | Rolar junto com o conteúdo em retrato |
| `ml-auto` no título de `Sheet` ou `Dialog` sem reservar a faixa do botão de fechar | `pr-8` na linha do título: o `X` é `absolute right-4 top-4` e fica por cima do que encostar na borda |

## 8.7 Como verificar

Manual, no navegador:

1. abra as ferramentas de desenvolvedor em modo dispositivo, 360x800;
2. confirme que a página não rola na horizontal;
3. nas telas de altura fixa, confirme que a página não rola na vertical e que o
   header não sai de cena ao rolar um painel interno;
4. gire para 800x360 e confirme que a divisão de tela virou colunas **sem recarregar**;
5. repita nos dois temas.

O passo 3 precisa de um aparelho ou emulação com barra dinâmica para valer de
verdade: no navegador de desktop `100vh` e a altura visível coincidem, então o
defeito de `h-screen` não aparece.

Automático, no console, para achar o culpado de um scroll horizontal:

```js
document.querySelectorAll('body *').forEach(el => {
  const r = el.getBoundingClientRect();
  if (r.width > 0 && r.right > innerWidth + 1) console.log(el, Math.round(r.right));
});
```

E a verificação de que a página está limpa nos dois eixos:

```js
document.documentElement.scrollWidth === window.innerWidth &&
  document.documentElement.scrollHeight <= window.innerHeight
```

A segunda condição vale só para as telas de altura fixa. Numa página de conteúdo
longo (portal, turma, banco), rolar na vertical é o comportamento correto.
