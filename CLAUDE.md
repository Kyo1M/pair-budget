# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PairBudget (ふたりの財布) is a household budget management app for couples, built with Next.js (App Router) and Supabase. The MVP focuses on expense tracking, income recording, advance payments, and settlement between two household members.

## Development Commands

```bash
# Install dependencies (use Node 20.x if .nvmrc exists)
pnpm install

# Run Next.js dev server
pnpm --filter web dev

# Build the Next.js application
pnpm --filter web build

# Lint code
pnpm --filter web lint

# Run tests
pnpm --filter web test
pnpm --filter web test --coverage

# Database migrations
# Note: supabase CLI v2.6.8 does not support the --config flag; run from the repo root.
supabase db push --dry-run  # Preview changes
supabase db push            # Apply migrations
```

## Architecture

### Workspace Structure

This is a pnpm workspace monorepo:
- `apps/web/` - Next.js App Router application
- `supabase/sql/` - Database SQL files, numbered sequentially (`001_…` to `013_…`); retired scripts in `archive/`
- `docs/` - Architecture documentation and planning materials

### Tech Stack

- **Frontend**: Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui (Radix)
- **Backend**: Supabase (PostgreSQL + Auth + RLS)
- **Receipt OCR**: Gemini (`@google/genai`)
- **State Management**: Zustand
- **Validation**: Zod + react-hook-form
- **Testing**: Vitest + React Testing Library, Playwright (E2E)
- **Package Manager**: pnpm

### Data Model

Core entities and their relationships:

1. **profiles** - Extends Supabase auth.users with email, name
2. **households** - Represents a couple's shared household
3. **household_members** - Links users to households (role: 'owner' | 'member')
4. **household_join_codes** - One-time codes for inviting partners (6-digit, 24h expiry)
5. **transactions** - Records expenses, income, and advances
   - type: 'expense' | 'income' | 'advance'
   - For advances: `advance_to_user_id` = NULL (household advance) or specific user ID (personal advance)
6. **settlements** - Records when advances are paid back

**MVP Constraint**: Each user belongs to exactly one household.

### State Management Architecture

- `useAuthStore` - Session, user, auth actions (signIn, signUp, signOut)
- `useHouseholdStore` - Current household, members, join code generation/consumption
- `useTransactionStore` - Fetch/create/delete transactions
- `useSettlementStore` - Fetch balances (via RPC), record settlements

Other stores (dashboard, recurring expenses/incomes, receipt scans) follow the same `useXStore` pattern in `src/store/`.

### RLS Security

All tables use Row Level Security with helper functions:
- `is_household_member(household_id)` - Check if user belongs to household
- `is_household_owner(household_id)` - Check if user owns household

### Service Layer Pattern

Keep `src/services/*` modules thin:
- `services/households.ts` - create, list, join code generation
- `services/transactions.ts` - list, create, delete
- `services/settlements.ts` - list, create
- `services/joinCodes.ts` - create, verify, invalidate

Return typed objects instead of raw Supabase responses.

### Advance (立替) Logic

Two patterns supported:
1. **Household advance** (`advance_to_user_id` = NULL)
   - Advance payment for shared household expenses (e.g., rent, PC)
   - Full amount added to advance balance

2. **Personal advance** (`advance_to_user_id` = specific user)
   - Advance payment for partner's personal expenses
   - Full amount added to advance balance

Balance calculation uses `get_household_balances(household_id)` RPC function.

## Directory Organization

Under `apps/web/`:
- `src/app/` - App Router pages and route groups (lowercase)
- `src/components/` - React components (PascalCase)
  - `components/layout/` - AppShell, headers
  - `components/dashboard/` - SummaryCards, RecentTransactions, BalanceCard
  - `components/modals/` - CreateHouseholdModal, TransactionModal, etc.
- `src/store/` - Zustand stores (useXStore pattern)
- `src/services/` - Supabase API wrappers
- `src/lib/` - Utility functions; Supabase clients in `src/lib/supabase/` (`client.ts`, `server.ts`)

## Testing Strategy

- **Unit tests**: Zustand stores and service layer (Vitest)
- **Component tests**: React Testing Library, co-locate as `<Component>.test.tsx`
- **E2E tests**: Playwright (`apps/web/e2e/`, `pnpm --filter web test:e2e`) - happy paths for join code → transaction → settlement
- Mock Supabase clients via dependency injection
- Run with `--no-file-parallelism` when using timers or date mocking

## Database Workflow

1. Create new migration files in `supabase/sql/` with sequential numbering
2. Prefer new migrations over editing existing ones
3. Use IF EXISTS / IF NOT EXISTS for idempotent operations
4. Test with `--dry-run` before applying
5. Document schema changes in PR descriptions

## Environment Variables

Required keys (set in `apps/web/.env.local`):
- `NEXT_PUBLIC_SUPABASE_URL` - Supabase project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` - Public anonymous key
- `SUPABASE_SERVICE_ROLE_KEY` - Server-side operations (keep secret)
- `GEMINI_API_KEY` / `GEMINI_MODEL` - Receipt OCR (server-side only)

Commit `.env.example` with placeholder values for onboarding.

## ローカル開発用テストログイン

ローカルで実データ付きの画面を確認するための仕組み（本番では無効）。

1. `apps/web/.env.local` に以下を設定:
   - `SUPABASE_SERVICE_ROLE_KEY`（seed 用）
   - `NEXT_PUBLIC_ENABLE_DEV_LOGIN=true`
   - `NEXT_PUBLIC_DEV_LOGIN_TARO_EMAIL` / `_PASSWORD`, `NEXT_PUBLIC_DEV_LOGIN_HANAKO_EMAIL` / `_PASSWORD`
2. テストデータを投入: `pnpm --filter web seed:test`（`-- --dry-run` で確認のみ）
3. `pnpm --filter web dev` で起動し `/auth` を開く
4. 「テスト太郎でログイン」/「テスト花子でログイン」で即ログイン

**本番安全性**: dev-login は `NEXT_PUBLIC_ENABLE_DEV_LOGIN === 'true'` のときだけ描画される。
Vercel など本番ではこの変数と資格情報変数を設定しないこと（未設定ならボタンは出ず、資格情報もバンドルされない）。

**テストアカウントの削除**: 不要になったら Supabase ダッシュボードの Authentication からテストユーザー
（`@example.com`）を削除し、`households` の「テスト世帯」（固定 UUID `00000000-0000-4000-8000-000000000001`）を削除する。

## Categories

Defined in `apps/web/src/constants/categories.ts` (expense and income categories); treat that file as the source of truth.

## Coding Conventions

- TypeScript strict mode enabled
- 2-space indent, trailing commas (ESLint via `eslint-config-next`; no Prettier config)
- React components: PascalCase
- Utility functions: camelCase
- Zustand hooks: `useXStore` pattern
- Commit messages: Conventional Commits with PB-XX backlog IDs (e.g., `feat: PB-32 add join code modal`)

## Git Workflow

- Base branch: `main`
- Feature branches: `feature/<topic>`
- PR requirements: summary, screenshots/output, backlog IDs, migration notes
- Verify locally before PR: lint, build, tests, `supabase db push --dry-run`

## Reference Documentation

Key planning documents in `docs/`:
- `mvp-plan.md` - MVP requirements and user flows
- `web-app-mvp-architecture.md` - Detailed architecture design
- `mvp-setup-guide.md` - Environment setup and specifications
- `mvp-backlog.md` - Task tracking (PB-XX numbered items)

Refer to `AGENTS.md` for AI agent-specific guidelines when applicable.
