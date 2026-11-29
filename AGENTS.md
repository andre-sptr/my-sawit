# Rekapal (`my-sawit`)

## Architecture & Runtime
- Next.js 16 + Prisma SQLite (`dev.db`) app for `https://rekapal.site`.
- Served via Docker container `rekapal` on `127.0.0.1:5000`, using 1Panel runtime at `/opt/1panel/runtime/node/rekapal`.

## Verification Commands
- Lint: `npm run lint`
- Typecheck: `npx tsc --noEmit`
- Test: `npm test`
- Build: `npm run build` (`prisma generate && next build`) — note that host/sandbox builds may hit `EACCES` because `node_modules/`, `.next/`, and `next-env.d.ts` are owned by `root:root` (container-generated); use lint/typecheck/test locally and run production builds inside the `rekapal` container or with explicit approval.

## Known Gotchas & Guardrails
- Ownership quirk: `node_modules/`, `.next/`, and `next-env.d.ts` are owned by `root:root` (generated inside the Docker container), while source files are owned by `ubuntu:ubuntu`.
- Never overwrite, delete, or commit `/opt/apps/rekapal/dev.db` (root, not `prisma/`) or `/opt/apps/rekapal/.env`.
- Keep service bound to `127.0.0.1:5000` behind OpenResty.
