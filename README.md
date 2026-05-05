# qa-practice-nuxt

A viiibin **practice repo**. Bare Nuxt minimal scaffold paired with a
[`SPEC.md`](./SPEC.md) describing exactly what the agent should build.

## Use it

1. Open viiibin → New Project → Import from GitHub
2. Paste: `https://github.com/iii-Partners/qa-practice-nuxt`
3. Once the workspace loads, ask the agent: **"Read SPEC.md and build it."**
4. Watch the preview update with the implemented feature.

## What you get

- Nuxt 4 + Vue 3 + TypeScript
- Dev server bound to `0.0.0.0:3000` (so viiibin's preview proxy finds it)
- A clean `app/app.vue` placeholder — empty `<div />`, no `<NuxtWelcome />`
- A standard `SPEC.md` with strict, parseable acceptance criteria

## Why "practice"?

This repo is part of viiibin's framework validation matrix
([milestone M57](https://github.com/iii-Partners/viiibin/milestone/103)).
The same SPEC across nine framework variants — React, Next.js, Astro, Vue,
Nuxt, Svelte/Kit, Remix, Angular — proves the platform handles each one
end-to-end. The repos are also a clean starting point for anyone evaluating
viiibin.

## Local sanity check

```bash
npm install
npm run dev    # http://localhost:3000
npm run build  # → .output/
```

## Framework notes

- Nuxt's CLI is not Vite's CLI: it accepts `--host` and `--port` directly,
  but if you let the platform's prep script append flags via
  `npm run dev -- --host 0.0.0.0 --port 3000`, Nuxt will see duplicate args
  (one set baked into `dev`, one appended). Nuxt is tolerant of this —
  duplicates collapse to the last value — but it's worth knowing if you
  customize the dev script.
- Build output lives at `.output/public/` (after `nuxt build`); that's what
  `viiibin.config.json:outputDir` points to for the Cloudflare Pages target.
- Nuxt 4 is a recent release — if it surfaces issues with the platform's
  preview tunnel, file against [M57 milestone](https://github.com/iii-Partners/viiibin/milestone/103).

## License

MIT — see [LICENSE](./LICENSE).
