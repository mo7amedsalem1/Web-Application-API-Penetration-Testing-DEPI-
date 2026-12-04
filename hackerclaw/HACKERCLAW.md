# HackerClaw

HackerClaw is the PentesterFlow agent (https://github.com/PentesterFlow/agent),
release **v0.1.20**, with a rebranded start-up banner.

## What was changed

Only `src/ui/Banner.tsx`, two lines:

- The logo now reads **HC** (it was **PF**).
- The banner heading now reads **Welcome to hackerclaw** (it was "Welcome to pentesterflow").

Everything else is the original v0.1.20 code. The command is still `pentesterflow`.
The original Apache-2.0 license is in `LICENSE`.

## Build and run (Windows cmd)

You need Node.js 20 or newer (https://nodejs.org).

```cmd
cd hackerclaw
npm ci
npm run build
node dist\cli.js
```

To start it with the `pentesterflow` command instead, run `npm link` inside the
`hackerclaw` folder. If you already have the official PentesterFlow installed,
run `where pentesterflow`: the copy listed first is the one that runs.

## Build and run (Linux / macOS)

```sh
cd hackerclaw
npm ci
npm run build
node dist/cli.js
```
