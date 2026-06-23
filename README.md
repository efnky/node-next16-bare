# node-next16-bare ❌

**Next.js 16** with a **bare `next build`** (no bundler flag).

## Expected on deploy
**DZNODE001 ERROR — correct rejection.** In Next.js ≥16, `next build` defaults
to **Turbopack**. Under the buildpack/Kaniko environment Turbopack hits a
symlink panic, so the `BuildpackPreflightLinter` should detect "Next ≥16 + bare
build (Turbopack default)" and **reject the build with DZNODE001** before it
panics.

This is the intended rejection — the ERROR is the pass condition. Do not add
`--webpack`.

## Run
```bash
npm install
npm run build
```
