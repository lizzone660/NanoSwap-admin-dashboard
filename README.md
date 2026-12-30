# NanoSwap Founder Admin Dashboard

Standalone Vite + React + TypeScript application for the NanoSwap Founder Admin Dashboard.

## Requirements
- Node.js 20 or newer
- npm 10 or newer

## Local development
```bash
npm install
npm run dev
```

## Production build
```bash
npm install
npm run typecheck
npm run build
```

The production output is written to `dist/`. Netlify uses the root `netlify.toml` configuration.

## Environment
Copy `.env.example` to `.env.local` and configure the required Vite variables. The default chain is BNB Smart Chain (56).
