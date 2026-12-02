# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Common Commands

### Development

```bash
# Install dependencies (using pnpm)
pnpm install

# Start development server
pnpm dev

# Build for production
pnpm build

# Run production server
pnpm start

# Run linting
pnpm lint
```

### Git Workflow

This project uses semantic-release with gitmoji. Commit messages should follow the pattern:

- 🎨 `:art:` - Improve structure/format
- ✨ `:sparkles:` - New feature
- 🐛 `:bug:` - Bug fix
- 🔧 `:wrench:` - Configuration changes
- ♻️ `:recycle:` - Refactor code
- 🔒 `:lock:` - Security fixes
- 🗑️ `:wastebasket:` - Remove code/files

## Architecture Overview

### Core Application Flow

1. **Authentication**: Google OAuth through Supabase Auth (`app/auth/callback`, `middleware.ts` refreshes the session)
2. **Guest trial**: `/dreams/new` works without login → `api/guest/dreams/generate` → after login the dream is claimed via `api/dreams/claim`
3. **Dream creation**: dream fragments → `api/dreams/generate` (story) → `api/dreams/image` (scene image) → saved to Supabase
4. **Library**: personal library (`/library/dreams`) and public dreams (`/dreams`, `/shared/[id]` with OG share images)
5. **Retention & insights**: morning Web Push reminders (Vercel cron), streaks, dream pattern reports, symbol readings, analysis reports

### Key Technical Decisions

#### State Management

- **Server State**: TanStack Query for all data fetching and mutations
- **Form State**: local React state plus `useDreamForm` (`hooks/use-dream-api.ts`); no form library
- **Auth State**: `useAuth` (`hooks/use-auth.ts`)

#### Data Fetching Patterns

- React Query hooks live in `hooks/use-dream-api.ts` (e.g. `useUserDreams`, `useDreamById`, `useGenerateDreamStory`, `useDeleteDream`)
- Hooks call `lib/api.ts`, which either `fetch`es our Route Handlers (`app/api/*`) or queries Supabase directly under RLS
- Browser Supabase client: `utils/supabase/client`; server (cookies): `utils/supabase/server`; service role: `lib/server/supabase-admin.ts` (server only)

#### Component Structure

- **Pages**: `app/` (Next.js App Router)
- **App components**: `app/components/` (most feature components, e.g. `dream-form`, `dream-page`, `auth-guard`)
- **Landing sections & providers**: `components/`
- **UI primitives**: `components/ui/` (shadcn/ui)
- **Server-only logic**: `lib/server/` (Gemini, streaks, patterns, KST date helpers, web push)

#### Styling Architecture

- Tailwind CSS with a single dark theme (`<html className="dark">`); there is no light mode or theme toggle
- Brand tokens are RGB channel CSS variables in `app/globals.css` (밤, 서가, 아이보리 잉크, 금실, 종이, 먹 …) so Tailwind opacity modifiers work; shadcn HSL variables mirror the same colors
- Fonts: self-hosted Pretendard (body), Gowun Batang and Italianno via `next/font` (`font-serif`, `font-italianno`)

### Important Patterns

#### Protected Routes

```typescript
// Client-side guard; redirects to the login path with a return URL
import AuthGuard from "@/app/components/auth-guard";

<AuthGuard>
  <YourProtectedComponent />
</AuthGuard>
```

#### API Calls

```typescript
const { data, isLoading, error } = useUserDreams();

const { mutate } = useGenerateDreamStory();
```

#### Route Handler auth

- Route Handlers authenticate with `getUserFromRequest` (`lib/server/auth.ts`), which verifies `Authorization: Bearer <access_token>`

#### Type Safety

- Generated database types: `types/supabase.ts`
- Always use proper TypeScript types, avoid `any`

### Database Considerations

- Row-level security is enabled on all tables; some tables are server-write-only (e.g. analysis reports)
- Schema changes go in `supabase/migrations/`; apply migrations before deploying the app
- Account withdrawal: `api/auth/withdrawal` (RPC `process_user_withdrawal`), finalized by `api/cron/expired-withdrawals` (RPC `process_expired_withdrawals`)
- Model calls are recorded in `story_generation_metrics` (result, latency, tokens, estimated cost)
- Dream stories stored as JSON for flexibility

### AI Integration

- Gemini 3.8 Flash (`gemini-3.8-flash`) for text generation (stories, analysis reports)
- Nano Banana 2.1 (`gemini-nano-banana-2.1`) for image generation
- Model IDs live in `GEMINI_MODELS` (`lib/server/gemini.ts`)
- Next.js Route Handlers (`app/api/*`) make all AI calls server-side; there are no Supabase Edge Functions
- Daily limits: `DAILY_WEAVING_LIMIT` (`lib/server/kst.ts`), `PATTERN_DAILY_LIMIT` (`lib/server/dream-patterns.ts`); guest quota is reserved in the DB (`reserve_guest_dream_quota`) before the model call

### Performance Optimizations

- `next/image` with `remotePatterns` restricted to the Supabase Storage public bucket and Google avatars
- React Query caching reduces unnecessary API calls
- Suspense boundaries for loading states

### Security Notes

- Never expose API keys in client code; Gemini and the service role key are used only under `app/api/*` and `lib/server/*`
- Authentication required for all user-specific operations
- Validate input on both client and server; Route Handlers must validate request bodies before calling models or the DB

### Verification

- No automated tests yet; verify with `pnpm lint`, `npx tsc --noEmit`, and `pnpm build` (build runs lint and type checks)
