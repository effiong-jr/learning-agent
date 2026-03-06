# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup
npm run setup          # install + prisma generate + migrate

# Development
npm run dev            # Next.js dev server with Turbopack (http://localhost:3000)

# Build & Production
npm run build
npm run start

# Linting
npm run lint           # next lint

# Testing
npm run test           # vitest (all tests)
npx vitest run src/lib/__tests__/file-system.test.ts  # single test file

# Database
npm run db:reset       # force reset SQLite database
npx prisma generate    # regenerate Prisma client after schema changes
npx prisma migrate dev # apply schema changes
```

All dev/build/start commands require `NODE_OPTIONS="--require ./node-compat.cjs"` — this is handled automatically by the npm scripts via `cross-env`.

## Architecture

UIGen is an AI-powered React component generator. Users describe components in a chat interface and Claude generates/edits files in a virtual file system, with live preview in an iframe.

### Request Flow

1. User sends a message → `POST /api/chat` (streaming)
2. API route calls `streamText` (Vercel AI SDK) with the Anthropic Claude Haiku 4.5 model
3. Claude uses tools (`str_replace_editor`, `file_manager`) to create/modify virtual files
4. Tool call results flow back to `FileSystemContext` which updates the in-memory VFS
5. `PreviewFrame` picks up file changes and renders the updated React component in an iframe using `@babel/standalone` for JSX transformation

### Key Modules

- **`src/lib/file-system.ts`** — Virtual file system (in-memory, no disk writes). Core data structure for all generated code.
- **`src/lib/contexts/file-system-context.tsx`** — React context wrapping the VFS; handles tool calls from AI to mutate files.
- **`src/lib/contexts/chat-context.tsx`** — Manages conversation history and orchestrates tool call dispatch.
- **`src/app/api/chat/route.ts`** — Streaming API endpoint; persists chat history and VFS state to the database after each turn.
- **`src/lib/provider.ts`** — Returns Anthropic Claude or `MockLanguageModel` (when no API key is set). Mock generates static example components.
- **`src/lib/transform/`** — JSX transformation pipeline that makes AI-generated imports work in the browser iframe.
- **`src/lib/prompts/generation.tsx`** — System prompt instructing Claude to write React + Tailwind components with `/App.jsx` as the entry point and `@/` alias for cross-file imports.

### Database (Prisma + SQLite)

Schema in `prisma/schema.prisma`. Two models:
- `User` — email/password auth
- `Project` — stores `messages` (JSON) and `data` (serialized VFS, JSON); userId is optional for anonymous use

Prisma client is generated to `src/generated/prisma/`.

### Authentication

Session-based JWT (`src/lib/auth.ts`). Middleware (`src/middleware.ts`) guards `/api/projects` and `/api/filesystem`. Both authenticated and anonymous users can create projects.

### AI Tool Protocol

The system prompt constrains Claude to always create `/App.jsx` as the root component. Tools available to the model:
- `str_replace_editor` — create files, replace text ranges, insert lines
- `file_manager` — rename, delete files

Max 40 tool steps and 10k output tokens per request.

### Path Aliases

`@/*` maps to `./src/*` (configured in `tsconfig.json` and `components.json`).

## Code Style

Use comments sparingly. Only comment complex code and implementations.

### UI Component Library

shadcn/ui components live in `src/components/ui/`. Style variant: `new-york`. Add new shadcn components with `npx shadcn@latest add <component>`.
