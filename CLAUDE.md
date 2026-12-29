# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

BrainstormVerse is a public idea-sharing app (Next.js App Router, Clerk, MongoDB, UploadThing). Nothing is deployed: there is no deploy config, and the README's Vercel button is for people who clone it (checked 2026-12-29).

## Run and check

```
npm install
npm run demo       # no keys: in-memory MongoDB, seeded, Clerk bypassed, http://localhost:3000
npm run dev        # needs .env.local
npm run lint
npx tsc --noEmit
npm run build      # CI runs npm ci --ignore-scripts, lint and build
```

There is no test suite; `npm run demo` is how features are exercised. Its first run downloads a MongoDB binary. Use npm, not pnpm: `package-lock.json` is the committed lockfile.

## Not visible in the code

- Runtime variables, by name: `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `MONGODB_URL`, `UPLOADTHING_TOKEN`, and `CLERK_WEBHOOK_SIGNING_SECRET` for `/api/webhook/clerk` (400 on every call without it). The build succeeds without them; auth, database and uploads then fail at runtime.
- `docs/screenshots/` comes from `npm run screenshots -- http://localhost:3000` against a running app (needs `npx playwright install chromium`).
- TypeScript stays on 6.x and the `effect` override on 3.x; `renovate.json` says why.

## Gotchas

- `npm run seed` writes to whatever `MONGODB_URL` points at. It first removes the seeded users and the demo visitor with everything under their ideas, including real users' replies and votes.
- Every export of a `"use server"` file is a public endpoint. Keep privileged helpers (like `deleteUserData`) in plain modules.
- Read the session through `lib/session.ts`, not from Clerk directly, or demo mode breaks.
- A deployment with `NEXT_PUBLIC_DEMO_MODE=true` has no auth at all: every visitor is the one Demo Visitor.
- `/communities` (404) and the profile "Tagged" tab are not built yet, not broken.
