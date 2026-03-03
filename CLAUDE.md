# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language, and Claude generates them into a virtual (in-memory) file system with real-time iframe preview.

## Commands

```bash
npm run setup          # First-time setup: install deps, generate Prisma client, run migrations
npm run dev            # Start dev server with Turbopack on http://localhost:3000
npm run build          # Production build
npm run lint           # ESLint
npm run test           # Run all Vitest tests
npm run test -- <file> # Run a specific test file
npm run db:reset       # Reset SQLite database (destructive)
```

> All commands use `NODE_OPTIONS='--require ./node-compat.cjs'` to fix Node.js 25+ Web Storage API compatibility in SSR environments.

**Optional:** Add `ANTHROPIC_API_KEY` to `.env` for real AI generation. Without it, the app uses a mock provider that returns static placeholder code.

## Architecture

### Virtual File System
The core abstraction is an **in-memory file system** ([src/lib/file-system.ts](src/lib/file-system.ts)) — no files are ever written to disk. It manages a directory tree and file contents, serializing to JSON for database persistence. The entry point for generated components must always be `/App.jsx`.

### AI Integration Flow
1. User sends a message in `ChatInterface`
2. `chat-context.tsx` calls `/api/chat` with the conversation history
3. The API route streams a response from Claude (Anthropic via Vercel AI SDK)
4. Claude uses two tools to manipulate the virtual file system:
   - `str_replace_editor` ([src/lib/tools/str-replace.ts](src/lib/tools/str-replace.ts)): view, create, and edit files
   - `file_manager` ([src/lib/tools/file-manager.ts](src/lib/tools/file-manager.ts)): rename and delete files
5. Tool results update the `FileSystemContext`, triggering a preview re-render

### Preview System
`PreviewFrame` renders generated code in an **isolated iframe**. It dynamically constructs an HTML page with an import map, then Babel-transforms the user's JSX via `@babel/standalone` at runtime. This allows React components to run without a build step.

### State Management
Two React contexts handle global state:
- **`FileSystemContext`** ([src/lib/contexts/file-system-context.tsx](src/lib/contexts/file-system-context.tsx)): virtual file system operations and current file selection
- **`ChatContext`** ([src/lib/contexts/chat-context.tsx](src/lib/contexts/chat-context.tsx)): chat messages, streaming state, and AI tool execution callbacks

### Authentication & Persistence
- JWT sessions in HTTP-only cookies (7-day expiration); validated in [middleware.ts](src/middleware.ts)
- Passwords hashed with bcrypt (salt factor 10)
- Projects stored in SQLite via Prisma — `messages` and `data` fields are JSON strings
- Anonymous users' work is tracked in `sessionStorage` and promoted to a saved project on login

### Key Directories
- `src/app/api/chat/` — AI streaming endpoint
- `src/app/[projectId]/` — Dynamic project routes
- `src/components/` — UI split by feature: `auth`, `chat`, `editor`, `preview`, `ui` (shadcn)
- `src/lib/` — Core logic: file system, contexts, AI tools, prompts, JSX transformer
- `src/actions/` — Next.js server actions for all database operations
- `prisma/` — Schema (User, Project models) and SQLite `dev.db`

### UI & Styling
- Tailwind CSS v4 with PostCSS
- shadcn/ui components (New York style, neutral base, Lucide icons)
- Resizable panels for the main layout (chat | editor/preview)
- Path alias: `@/*` maps to `src/*`

## Testing

Tests use **Vitest** with a `jsdom` environment and `@testing-library/react`. Test files live in `__tests__` directories alongside the code they test. Key test areas: virtual file system, JSX transformer, chat/editor components, and React contexts.
