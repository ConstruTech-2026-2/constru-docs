# 0. Regras para IA

> **Leia este documento antes de qualquer alteração no projeto.** Ele vale para
> qualquer agente de IA (Claude Code, Copilot, Cursor, ChatGPT ou outro) e tem
> precedência sobre preferências próprias do modelo.

## 0.1 As três regras obrigatórias

### Regra 1: consultar a documentação ANTES de implementar

Antes de escrever a primeira linha, leia os documentos desta pasta que tocam o que
você vai mexer:

| Vou mexer em... | Leia antes |
|---|---|
| Qualquer coisa | [09-contexto-do-produto.md](09-contexto-do-produto.md) |
| Estrutura de pastas, camadas, boot, kernels | [01-arquitetura.md](01-arquitetura.md) |
| Dependências, versões, build | [02-tecnologias.md](02-tecnologias.md) |
| Cores, tipografia, espaçamento, tema | [03-1-identidade-visual.md](03-1-identidade-visual.md) |
| Telas e componentes existentes | [04-componentes.md](04-componentes.md) |
| Nomes de arquivos, tipos, rotas, hooks | [05-padroes-de-nomes.md](05-padroes-de-nomes.md) |
| Modelos, coleções, persistência | [06-banco-de-dados.md](06-banco-de-dados.md) |
| Fluxos de entrada, envio, correção | [07-fluxos-aplicacao.md](07-fluxos-aplicacao.md) |
| Layout, largura, qualquer coisa visual | [08-responsividade-mobile.md](08-responsividade-mobile.md) |
| Criar arquivo, componente ou hook novo | [10-manutencao-e-granularidade.md](10-manutencao-e-granularidade.md) |

Consultar não é opcional: quase toda necessidade de "componente novo" já tem um
componente pronto documentado em [04-componentes.md](04-componentes.md). Criar
duplicata é o defeito mais comum de agentes neste repositório.

### Regra 2: atualizar a documentação DEPOIS de implementar

Se a alteração mudou qualquer informação registrada aqui, atualize o documento
correspondente **no mesmo trabalho**, não depois. Casos que sempre exigem atualização:

- criou, renomeou ou removeu uma página, um componente reutilizável ou um hook
  (atualize [04-componentes.md](04-componentes.md));
- criou ou mudou uma rota do frontend ou da API
  (atualize [01-arquitetura.md](01-arquitetura.md) e [05-padroes-de-nomes.md](05-padroes-de-nomes.md));
- criou ou mudou um modelo, coleção ou campo persistido
  (atualize [06-banco-de-dados.md](06-banco-de-dados.md));
- mudou token de cor, tipografia, raio ou utilitário visual
  (atualize [03-1-identidade-visual.md](03-1-identidade-visual.md));
- criou um padrão de layout responsivo reaproveitável
  (atualize [08-responsividade-mobile.md](08-responsividade-mobile.md));
- adicionou ou removeu dependência
  (atualize [02-tecnologias.md](02-tecnologias.md));
- mudou um fluxo de aluno ou de professor
  (atualize [07-fluxos-aplicacao.md](07-fluxos-aplicacao.md) e [09-contexto-do-produto.md](09-contexto-do-produto.md)).

Documentação que descreve algo que não existe mais é pior que documentação
ausente: ela faz o próximo agente implementar contra uma realidade falsa. Se
encontrar uma informação defasada enquanto trabalha, corrija na hora, mesmo que
não seja o assunto da sua tarefa.

### Regra 3: nunca usar travessão nem caractere de seta

**Proibido** em qualquer texto gerado: enunciado, título, rótulo (label),
descrição, placeholder, mensagem de toast, comentário de código, mensagem de
commit, texto de documentação, string de i18n.

| Proibido | Caractere | Use no lugar |
|---|---|---|
| Travessão | `—` (em dash) | dois pontos, vírgula, parênteses ou ponto |
| Meia-risca | `–` (en dash) | "a" e "até" em faixas, ou hífen simples `-` |
| Seta para a direita | `→` | "para", "leva a", "vira", "resulta em" |
| Seta para a esquerda | `←` | "vem de", "a partir de" |
| Outras setas | `⟶` `⇒` `↔` `⬅` `➜` | palavras equivalentes |

Exemplos de reescrita:

```
Ruim:  // Salva o rascunho — o envio final é outra rota.
Bom:   // Salva o rascunho. O envio final é outra rota.

Ruim:  toast({ title: "Aluno criado — senha padrão aplicada" })
Bom:   toast({ title: "Aluno criado com a senha padrão" })

Ruim:  main.tsx → App.tsx → Router
Bom:   main.tsx monta App.tsx, que monta o Router

Ruim:  "Enviar → confirmar"
Bom:   "Enviar e confirmar"
```

O hífen simples (`-`) é permitido. Setas desenhadas por **ícones** (`ArrowLeft`,
`ArrowRight` do lucide-react) e as setas de sintaxe do Mermaid (`-->`) são
permitidas: a regra é sobre CARACTERES de texto, não sobre ícones nem sintaxe.

O código legado ainda tem travessões em comentários antigos. Não saia caçando
para trocar todos, mas nunca escreva um novo, e ao editar um trecho que já tem
um, aproveite e corrija.

## 0.2 Regras de implementação

Estas valem sempre, sem precisar pedir:

1. **Idioma da interface: pt-BR.** Toda string visível vive em
   [`client/src/lib/i18n.ts`](../client/src/lib/i18n.ts), nos dois dicionários
   (`ptBR` e `en`). Nunca escreva texto solto no JSX.
2. **Nunca rode `script/gen-i18n.mjs`.** As fatias em `lib/i18n-slices/` estão
   defasadas e o gerador apagaria linhas vivas. Edite `i18n.ts` direto.
3. **Nunca use cor hardcoded.** Use os tokens (`bg-background`, `text-foreground`,
   `border-border`, `text-muted-foreground`). Ver
   [03-1-identidade-visual.md](03-1-identidade-visual.md).
4. **Sempre suporte tema claro e escuro.** Se precisar de uma cor semântica fora
   da paleta (verde de sucesso, âmbar de atenção), dê o par
   `text-emerald-600 dark:text-emerald-400`.
5. **Mobile é requisito, não polimento.** Toda tela precisa funcionar em 360px de
   largura, sem scroll horizontal na página. Ver
   [08-responsividade-mobile.md](08-responsividade-mobile.md).
6. **Reaproveite antes de criar.** Procure em `components/ui/`,
   `components/` e `hooks/` (documentados em
   [04-componentes.md](04-componentes.md)) antes de escrever um componente novo.
7. **Comente o POR QUÊ, não o o quê.** O padrão da casa é explicar a decisão e o
   defeito que ela evita, não narrar o código. Ver
   [10-manutencao-e-granularidade.md](10-manutencao-e-granularidade.md).
8. **Rode `npm run check` antes de entregar.** Nenhuma alteração entra com erro
   de tipo.
9. **Nunca faça commit na branch `main`.** Trabalhe em branch própria.

## 0.3 Checklist de fim de tarefa

Antes de dizer que terminou:

- [ ] `npm run check` passa sem erro.
- [ ] Nenhum travessão nem caractere de seta no que eu escrevi
      (`grep -rn "[—–→←]" <arquivos alterados>`).
- [ ] Strings novas estão nos dois dicionários do `i18n.ts`.
- [ ] Nenhuma cor hardcoded; tema claro e escuro conferidos.
- [ ] Testei mentalmente (ou no navegador) em 360px de largura, sem scroll
      horizontal da página.
- [ ] Documentos afetados desta pasta foram atualizados.
- [ ] Não criei componente/hook duplicado do que já existia.
