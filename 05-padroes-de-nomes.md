# 5. Padrões de Nomes

Convenções observadas no código. Seguir estes padrões mantém consistência ao adicionar
novos arquivos.

## 5.1 Nomes de arquivos

| Tipo | Padrão | Exemplos |
|------|--------|----------|
| Páginas | `PascalCase.tsx` | `AdminDashboard.tsx`, `StudentWorkspace.tsx` |
| Componentes de domínio | `PascalCase.tsx` | `NotebookEditor.tsx`, `CreateRoomDialog.tsx` |
| Componentes UI (shadcn) | `kebab-case.tsx` | `dropdown-menu.tsx`, `scroll-area.tsx` |
| Hooks | `use-kebab-case.ts` | `use-auth.ts`, `use-rooms.ts`, `use-cpp-kernel.ts` |
| Utilitários | `kebab-case.ts` | `notebook-utils.ts`, `auth-utils.ts`, `queryClient.ts` |
| Modelos (servidor) | `PascalCase.ts` | `Room.ts`, `Submission.ts`, `User.ts` |
| Módulos de servidor | `kebab-case.ts` / nome curto | `kernel-ws.ts`, `cpp-executor.ts`, `schedule-utils.ts`, `routes.ts` |
| Estilos | (sem convenÃ§Ã£o prÃ³pria) | `index.css` |

> Observação: convivem dois estilos no cliente: **PascalCase** para páginas e componentes
> "de produto" e **kebab-case** para os primitivos importados do shadcn/ui e para hooks/utils.

## 5.2 Componentes React

- Componentes **funcionais** com hooks.
- Props tipadas via `interface`/`type` em TypeScript.
- **Páginas**: export default. **Componentes reutilizáveis**: export nomeado.
- Imports via alias `@/` (ex.: `@/components/ui/button`, `@/hooks/use-rooms`,
  `@/lib/utils`) e `@shared/` para o contrato compartilhado.

## 5.3 Banco de dados

| Elemento | Padrão | Exemplos |
|----------|--------|----------|
| Coleções / modelos | `PascalCase` | `Room`, `Submission`, `ReentryRequest`, `User` |
| Campos | `camelCase` | `adminId`, `studentId`, `defaultNotebook`, `scheduledOpenAt` |
| Valores de enum | `lowercase` | `"python"`, `"cpp"`, `"open"`, `"closed"`, `"pending"`, `"approved"`, `"denied"`, `"used"` |

## 5.4 Rotas

| Elemento | Padrão | Exemplos |
|----------|--------|----------|
| Caminhos de API | `kebab-case` sob `/api` | `/api/rooms`, `/api/reentry-requests/:id`, `/api/execute/cpp` |
| Caminhos de página | `kebab-case` | `/admin/login`, `/admin/notebook-editor` |
| Parâmetros de rota | `camelCase` | `:roomId`, `:submissionId`, `:studentId`, `:id`, `:code` |

> O contrato das rotas é centralizado em [`shared/routes.ts`](../shared/routes.ts) no objeto
> `api`, agrupado por recurso (`api.rooms.*`, `api.student.*`), cada entrada com `method`,
> `path`, `input` (Zod) e `responses` por status.

## 5.5 TypeScript / tipos

- **Tipos de domínio** derivados de schemas Zod: `type Room = z.infer<typeof roomSchema>`
  em [`shared/schema.ts`](../shared/schema.ts).
- **Schemas de inserção**: prefixo `insert`: `insertRoomSchema`, `insertSubmissionSchema`,
  `insertReentryRequestSchema` (omitem campos gerados como `id`, `createdAt`).
- **Tipos de requisição/resposta**: sufixos `Request`/`Response`: `CreateRoomRequest`,
  `UpdateRoomRequest`, `JoinRoomRequest`, `RoomResponse`, `RoomSubmissionsResponse`.
- **Interfaces de documentos Mongoose**: prefixo `I`: `IRoom`, `ISubmission` (em `server/models`).
- Schemas Zod nomeados em `camelCase` terminando em `Schema` (`roomSchema`, `submissionSchema`).

## 5.6 Hooks React Query

- **Queries**: `use<Recurso>` / `use<Recurso>s`: `useRoom`, `useRooms`, `useRoomSubmissions`.
- **Mutations**: verbo + recurso: `useCreateRoom`, `useUpdateRoom`, `useDeleteRoom`,
  `useUpdateSubmission`, `useRequestReentry`, `useUpdateReentryRequest`.
