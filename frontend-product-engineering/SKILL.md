---
name: frontend-product-engineering
description: Reference skill for React, Next.js, TypeScript, Tailwind CSS, TanStack Query, shadcn/ui, and Branch Web deep-linking/attribution. Use when building React/Next.js apps, typing TypeScript APIs, styling with Tailwind/shadcn, managing server state with TanStack Query, or integrating Branch attribution links.
---

# Frontend & Product Engineering

Reference guide synthesizing patterns from:
- `facebook/react`
- `vercel/next.js`
- `microsoft/TypeScript`
- `tailwindlabs/tailwindcss`
- `TanStack/query`
- `shadcn-ui/ui`
- `BranchMetrics/web-branch-deep-linking-attribution`

## 1. React & Next.js (`facebook/react`, `vercel/next.js`)
- **Server vs. Client**: Default to React Server Components (RSC) in Next.js App Router; push `'use client'` boundaries down to interactive leaves. Never import server-only secrets/DB clients into Client Components.
- **Rendering & Caching**: Understand static vs. dynamic rendering (`cookies()`, `headers()`, `noStore()`); revalidate mutated data with `revalidatePath`/`revalidateTag`.
- **Effects**: Avoid `useEffect` for derived state or event-driven logic—compute during render or handle in event handlers.

## 2. TypeScript (`microsoft/TypeScript`)
- **Strictness**: Enable `"strict": true` and `"noUncheckedIndexedAccess": true`.
- **Type Safety**: Prefer `unknown` over `any` at boundaries and narrow with runtime validators (e.g., Zod); use discriminated unions for state machines (`{ status: 'loading' } | { status: 'error'; error: Error } | { status: 'success'; data: T }`).

## 3. Server State (`TanStack/query`)
- **Query Keys**: Structure keys hierarchically (`['orders', { status, page }]`) for targeted invalidation (`queryClient.invalidateQueries({ queryKey: ['orders'] })`).
- **Mutation & Optimism**: Handle `onMutate` (snapshot + optimistic update), `onError` (rollback), and `onSettled` (invalidate) cleanly; separate server state (TanStack Query) from ephemeral UI state.

## 4. Styling & Components (`tailwindlabs/tailwindcss`, `shadcn-ui/ui`)
- **Tailwind**: Use semantic design tokens/CSS variables (`bg-background`, `text-foreground`) rather than hardcoded hex values; compose variants with `cva` + `cn()` (`clsx` + `tailwind-merge`).
- **shadcn/ui**: Keep Radix accessibility primitives intact (keyboard nav, focus trap, `aria-*` attributes); customize owned component files directly in `components/ui/`.

## 5. Deep Linking & Attribution (`web-branch-deep-linking-attribution`)
- **Initialization**: Initialize the Branch Web SDK once with your Branch Key; defer link creation/tracking until user consent if GDPR/CMP applies.
- **Attribution**: Preserve UTM/referrer parameters across web-to-app Journeys and Deepviews; call `branch.setIdentity(userId)` on login and `branch.logout()` on sign-out to avoid cross-user attribution bleed.
