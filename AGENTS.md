# AGENTS.md

A web app for live classroom economics experiments (UCSB Econ 177), replicating Prof. Rod Garratt's auction experiments. Next.js App Router, Supabase (Postgres and Auth), Tailwind CSS. This repository is public: keep student data, keys and AI attribution out of files and commits.

## Commands

```bash
npm run dev      # http://localhost:3000
npm run build    # production build and type check
npm test         # vitest, src/**/*.test.ts (Supabase is mocked in src/test/mocks)
npm run lint     # eslint
```

Gate before merging: `npm test` and `npm run build`.

## Layout and traps

- `src/app/api/` routes read and write Supabase. `createAdminSupabaseClient` (`src/lib/supabase-admin.ts`) uses the service-role key and is for server code only.
- The instructor pages under `src/app/instructor/(protected)/` check the signed-in user in their layout.
- Data is scoped by quarter. Only one quarter is active (`quarters.is_active`); resolve it with `src/lib/get-quarter-id.ts`.
- SQL lives in `supabase/` and is run by hand. `quarter-fixes-migration.sql` was already applied to the live project.
- `/beta` redirects to `/exp5/integer`.

<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->
