# Contributing to AnFund

Thanks for your interest! Contributions in **Vietnamese or English** are both welcome.

## Getting set up

```bash
bun install
npm run dev        # http://localhost:8080
npm run verify     # run this before you open a pull request
```

`npm run verify` runs typecheck, lint, unit tests, a Prettier check and a production build. Vercel runs the same checks on every pull request and will not deploy if any of them fail.

If you change anything under `src/components/demo/`, also run the end-to-end tests:

```bash
npx playwright install chromium   # first time only
npm run test:e2e
```

## Good places to start

- Issues labelled `good first issue`
- Tests for the helpers in `src/components/demo/format.ts`
- Accessibility fixes (see `docs/accessibility-audit-fixes-anfund-2026-08-28.md`)
- English translations of the landing page

## Ground rules

- **Never commit real customer data** — no real names, ID numbers, account numbers or documents, not even in tests. Use the synthetic data in `seed.ts`.
- Keep pure functions in `format.ts`, components in `shared.tsx` (see `CLAUDE.md` for why).
- Do not hand-edit `src/routeTree.gen.ts`; it is generated.
- One topic per pull request, with a short description of what changes for the user.

## Using AI assistants

You are welcome to use Claude Code or other AI tools. [`CLAUDE.md`](CLAUDE.md) gives an assistant the context it needs. You are responsible for reviewing and testing what it produces.
