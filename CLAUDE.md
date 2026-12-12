# DragTalk

## Deploy
- `npm run deploy` builds and pushes to the `gh-pages` branch.
- Keep `public/CNAME`. Deleting it breaks the custom domain (dragxtalk.com).

## Local dev
- The site is served from `/`, so the dev site is at localhost:5173/.

## Content
- Site content lives in Supabase and is edited through the admin panel, not in the repo.

## Git hygiene
- Do not commit `.DS_Store`.
- Do not commit `package-lock.json` changes unless dependencies actually changed.

## Working style
- Work on one scoped task at a time.
- Explain changes before making them, and run the build to confirm before saying a task is done.
