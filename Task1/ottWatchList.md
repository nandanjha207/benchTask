# Phase 1 Deliverable — Prompt Strategy (Option A: OTT Watchlist)

**Feature:** Logged-in users add/remove titles on a Watchlist, browse a dedicated screen, and see an on-card indicator when a title is already saved.



## 1. Feature breakdown — six AI-sized tasks (build order)

1. **Types and API layer** — `WatchlistTitle` shapes and `watchlistApi.get/add/remove` in `src/api/watchlist.ts`, matching the backend contract.
2. **`useWatchlist` hook** — Fetch on mount when authenticated; `isInWatchlist(id)`, `add` / `remove`; loading and error state; no UI inside the hook.
3. **`WatchlistIndicator`** — Presentational icon (saved vs not) with `accessibilityLabel` and `testID`.
4. **Card integration** — Wire indicator + toggle in `src/components/ContentCard.tsx` via hook or a thin container; keep list rows performant.
5. **`WatchlistScreen` + navigation** — `FlatList`, empty state, pull-to-refresh; register on the authenticated stack only (`src/navigation/AuthenticatedStack.tsx`).
6. **Auth guard and polish** — Hide watchlist entry points when logged out; handle 401; optional optimistic mutations with rollback.



## 2. Two full prompts (CDIR)

### Prompt A — Task 2: `useWatchlist`

**Context** — React Native OTT app. Token from `useAuth()` (`src/hooks/useAuth.ts`). Backend: `GET /me/watchlist`, `POST /me/watchlist` `{ titleId }`, `DELETE /me/watchlist/:titleId`. TypeScript strict; use `apiClient` from `src/api/client.ts`.

**Decomposition** — Load watchlist when user is logged in; O(1) membership check; expose `isInWatchlist`, `addToWatchlist`, `removeFromWatchlist`, `isLoading`, `error`, `refetch`; no-op when logged out.

**Instructions** — Add `src/hooks/useWatchlist.ts` with `useCallback` / `useMemo` as needed. Errors as `Error | null`, not thrown from handlers. Mirror patterns from the nearest existing user-data hook.

**Reference** — @-mention `src/api/client.ts`, `src/hooks/useAuth.ts`.

**Result** — Hook file (+ export from `src/hooks/index.ts` if the project uses barrel exports).



### Prompt B — Task 5: `WatchlistScreen` + navigation

**Context** — Auth stack in `src/navigation/AuthenticatedStack.tsx`; React Navigation 6+; theme in `src/theme/colors.ts`.

**Decomposition** — List items with poster/title; tap → `TitleDetail` with `titleId`; empty state with CTA to catalogue; row action to remove using the hook.

**Instructions** — Implement `src/screens/WatchlistScreen.tsx` with `useWatchlist`, `FlatList` (`keyExtractor`, `ListEmptyComponent`, `RefreshControl`). Register route `Watchlist`; match tab/header style used by `Profile`. Respect project safe-area and `.cursor/rules` (e.g. no pink backgrounds).

**Reference** — @-mention `useWatchlist`, `AuthenticatedStack.tsx`, one existing list screen.

**Result** — Screen file + navigation registration only.



## 3. Plan Mode outline — Task 2 (`useWatchlist`)

**Questions** — Paginated watchlist or single response? Optimistic updates and rollback UX? `titleId` type (`string` vs `number`)?

**Files** — `src/api/client.ts`, `src/hooks/useAuth.ts`, OpenAPI/backend docs if available.

**Steps** — (1) Lock request/response shapes and error codes. (2) Pick state shape (`Map` + bump for re-renders). (3) Document hook API in JSDoc. (4) Implement fetch + mutations + refetch strategy. (5) Edge cases: logout during request, double-tap add. (6) Manual test checklist before tests.



## 4. `.cursor/rules` additions

| Rule | Reasoning |
|------|-----------|
| **Mutations only through `useWatchlist` (or one store)** | Stops scattered `fetch` calls and inconsistent “is saved” state. |
| **Indicator is presentational; parent passes `isSaved` + `onToggle`** | Keeps `FlatList` cheap; avoids hook misuse inside `renderItem`. |
| **Watchlist copy and a11y labels in `src/i18n/watchlist.ts` (or feature namespace)** | Reduces hardcoded English in components. |



## 5. AI failure anticipation

| Failure | Catch | Follow-up prompt |
|--------|-------|------------------|
| **`useWatchlist` inside every `renderItem`** → N requests or Rules of Hooks violations. | Grep `useWatchlist` in list files; scroll with network panel open. | “Introduce `WatchlistProvider` at stack level; `useWatchlistItem(id)` reads context. One fetch in provider. Show provider + consumer diff only.” |
| **Wrong REST paths** (e.g. invented `/watchlist/add`). | Diff against OpenAPI or real curl. | “Use only these paths: [paste spec]. Update `watchlistApi` + hook; do not add endpoints.” |



## 6. One thing that changed how I work

Asking the agent for **hook API + edge cases first, no UI** turns the first pass into a cheap design review. One big “build the whole watchlist” prompt invites wrong endpoints and tangled list performance; short, ordered prompts reduce rework more than longer system prompts.

