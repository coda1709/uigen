# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset database
npm run db:reset
```

The `dev` script requires `NODE_OPTIONS='--require ./node-compat.cjs'` — this is already embedded in the npm script, so always use `npm run dev` rather than invoking `next` directly.

## Architecture

UIGen is a Next.js 15 App Router application where users describe React components in a chat and see them rendered in a live preview. No generated files are ever written to disk — everything lives in a client-side virtual file system.

### Data flow

1. **User types a prompt** → `ChatInterface` → `useChat` (Vercel AI SDK) → `POST /api/chat`
2. **API route** reconstructs a `VirtualFileSystem` from the serialized file state sent with every request, then calls Claude (via `streamText`) with two tools: `str_replace_editor` and `file_manager`
3. **Streaming tool calls** come back to the client; `onToolCall` in `ChatProvider` dispatches to `FileSystemContext.handleToolCall`, which mutates the in-memory VFS and increments `refreshTrigger`
4. **`PreviewFrame`** watches `refreshTrigger`, calls `createImportMap` to Babel-transform every file into blob URLs, injects an import map into an `<iframe srcdoc>`, and renders the component

### Key abstractions

- **`VirtualFileSystem`** ([src/lib/file-system.ts](src/lib/file-system.ts)) — in-memory tree. `serialize()` / `deserializeFromNodes()` convert between the Map-based internal structure and plain JSON for network transport.
- **`FileSystemContext`** ([src/lib/contexts/file-system-context.tsx](src/lib/contexts/file-system-context.tsx)) — React context wrapping VFS; exposes file CRUD and `handleToolCall` which maps AI tool calls to VFS mutations.
- **`ChatContext`** ([src/lib/contexts/chat-context.tsx](src/lib/contexts/chat-context.tsx)) — wraps Vercel AI SDK's `useChat`, sends the serialized VFS with every request, and pipes tool calls into `FileSystemContext`.
- **JSX transformer** ([src/lib/transform/jsx-transformer.ts](src/lib/transform/jsx-transformer.ts)) — uses `@babel/standalone` to transpile JSX/TSX in-browser, builds an ES module import map with blob URLs, resolves third-party packages via `esm.sh`, and creates placeholder modules for missing local imports.
- **AI tools** ([src/lib/tools/str-replace.ts](src/lib/tools/str-replace.ts), [src/lib/tools/file-manager.ts](src/lib/tools/file-manager.ts)) — Vercel AI SDK tool builders that operate on a `VirtualFileSystem` instance. `str_replace_editor` handles `create`, `str_replace`, and `insert`; `file_manager` handles `rename` and `delete`.
- **Provider** ([src/lib/provider.ts](src/lib/provider.ts)) — returns the real Anthropic model (`claude-haiku-4-5`) when `ANTHROPIC_API_KEY` is set, or a `MockLanguageModel` that generates static counter/form/card examples otherwise.

### Auth

JWT sessions via `jose`, stored in an `httpOnly` cookie. `getSession()` is server-only. Anonymous users can use the app fully; their work is tracked in `sessionStorage` via `anon-work-tracker.ts` and can be migrated to a project upon sign-up. Projects (messages + serialized VFS) are persisted in SQLite via Prisma.

### Routing

- `/` — anonymous landing or redirect to most-recent project for authenticated users
- `/[projectId]` — loads a saved project (messages + file system) from the database
- `/api/chat` — streaming AI endpoint (max duration 120s)

### UI components

shadcn/ui components live in [src/components/ui/](src/components/ui/). The three-panel layout (chat | code editor | preview) is built with `react-resizable-panels`.

### Testing

Vitest + jsdom + React Testing Library. Tests are co-located in `__tests__` directories next to the source files.
