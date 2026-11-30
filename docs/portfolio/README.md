# Caderno Online de Estudos

Aplicação web para organizar matérias, páginas de estudo, provas e anexos. O editor permite estruturar o conteúdo em blocos de texto, listas e tabelas.

## Stack

TypeScript, React, Vinext e Tiptap na interface, com Drizzle e SQLite/D1 na camada de dados. O projeto usa Cloudflare Workers e R2.

## Onde começar

| Pasta | Conteúdo |
| --- | --- |
| [app/](../../app/) | Páginas e rotas da aplicação. |
| [components/](../../components/) | Componentes de interface e do editor. |
| [drizzle/](../../drizzle/) | Migrações do banco de dados. |
| [tests/](../../tests/) | Testes automatizados. |

## Verificações de desenvolvimento

Use Node.js 24 e pnpm 11.25.0. Os testes automatizados usam SQLite em memória e simulam o transporte de e-mail.

```bash
pnpm install --frozen-lockfile
pnpm test
pnpm typecheck
pnpm build
```
