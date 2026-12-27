# Baby Cup

The season format is in [SEASON.md](SEASON.md); running, checking and deploying are in [README.md](README.md).

- `data/season.json`, `.env*` and Speedrun.com caches stay out of Git. Production state lives in Redis.
- Category Extensions don't count toward the all-time score, and a GameCube board is the result that counts.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
