# CLAUDE.md

## Project Overview

**PipeMagic** is a browser-based image processing pipeline platform. It consists of a visual node editor UI (Nuxt 3) and a standalone runtime library (npm package `pipemagic`). All processing runs client-side using WebGPU and Transformers.js — no server required.

- **Live site**: pipemagic.mo1.app
- **License**: MIT

## Repository Structure

```
├── app/                    # Nuxt 3 editor UI (srcDir)
│   ├── components/         # Vue components (nodes/, PipelineCanvas, NodeInspector, TopBar)
│   ├── composables/        # Vue composables (usePipelineRunner, useModelLoader, useFileIo)
│   ├── stores/             # Pinia stores (pipeline.ts)
│   ├── pages/              # Single page (index.vue)
│   ├── assets/css/         # Tailwind CSS
│   └── shims.d.ts          # WGSL import type shim
├── packages/
│   ├── runtime/            # Published npm package "pipemagic" (tsup build)
│   │   └── src/
│   │       ├── executors/  # Node executor implementations
│   │       ├── types/      # Pipeline & param type definitions
│   │       ├── utils/      # GPU helpers, graph algorithms, image conversion
│   │       ├── shaders/    # WGSL shaders for outline rendering
│   │       ├── runner.ts   # Pipeline execution orchestrator
│   │       └── index.ts    # Package entry point
│   └── example/            # Minimal Vite demo app
├── shared/types/           # Shared type definitions (MUST stay in sync with runtime types)
├── workers/                # Web Workers for AI inference
├── gpu/                    # WebGPU shaders (WGSL)
├── public/                 # Static assets (favicon, service worker)
├── nuxt.config.ts          # Nuxt configuration
└── .github/workflows/      # CI/CD (GitHub Pages deployment)
```

## Tech Stack

- **Framework**: Vue 3 + Nuxt 3 (SPA mode, SSR disabled)
- **Node Editor**: Vue Flow (@vue-flow/core)
- **State Management**: Pinia
- **Styling**: Tailwind CSS v4 (via @tailwindcss/vite plugin)
- **AI Inference**: @huggingface/transformers (WebGPU/WASM backends)
- **GPU**: WebGPU with WGSL shaders
- **Runtime Bundler**: tsup (ESM + CJS output)
- **Package Manager**: Yarn 4 (workspaces)
- **Icons**: @heroicons/vue
- **TypeScript**: Strict mode, ES2022 target

## Common Commands

```bash
# Install dependencies
yarn install

# Development
yarn dev              # Main editor app (port 3003)
yarn dev:runtime      # Runtime package in watch mode
yarn dev:all          # Both editor + runtime in parallel
yarn dev:example      # Example app (port 3005)

# Build
yarn build:runtime    # Build runtime package (must run before main build)
yarn build            # Build main Nuxt app
yarn generate         # Generate static site for deployment
```

## CI/CD

The deploy workflow (`.github/workflows/deploy.yml`) runs on push to `main`:
1. `yarn install --immutable` (Node.js 22, corepack enabled)
2. `yarn build:runtime`
3. `yarn generate` (Nuxt static generation)
4. Builds example app into Nuxt output
5. Deploys to GitHub Pages

## Architecture Notes

### Dual Type Definitions
Type definitions exist in **two locations** that must stay in sync:
- `shared/types/` — used by the Nuxt app
- `packages/runtime/src/types/` — used by the npm package

When modifying types, update both copies.

### Executor Registration (Two Places)
Executors must be registered in:
1. `packages/runtime/src/runner.ts` — runtime executor map
2. `app/composables/usePipelineRunner.ts` — app executor map (separate from runtime)

Missing the app registration causes "No executor for node type" errors at runtime.

### Cross-Origin Isolation
The app requires COEP/COOP headers for SharedArrayBuffer (needed by WebGPU). These are configured in `nuxt.config.ts` route rules and via the `coi-serviceworker.min.js` script.

### Web Workers
AI model inference runs in Web Workers (`workers/`) to avoid blocking the main thread. Worker format is ES modules (`vite.worker.format: 'es'`).

## Adding a New Node

See `CONTRIBUTING.md` for the full 14-file checklist. Key steps:
1. Add type definitions (both `shared/types/` and `packages/runtime/src/types/`)
2. Create executor in `packages/runtime/src/executors/`
3. Wire into `runner.ts` and `index.ts`
4. Register in `app/composables/usePipelineRunner.ts`
5. Create Vue component in `app/components/nodes/`
6. Add to `PipelineCanvas.vue`, `TopBar.vue`, `NodeInspector.vue`
7. Add store label in `app/stores/pipeline.ts`
8. Rebuild runtime and sync to node_modules

## Common Pitfalls

- **Stale node_modules after runtime build**: After building the runtime, you may need to copy dist to `node_modules/pipemagic/dist` and clear the Vite cache (`rm -rf node_modules/.cache/vite`)
- **Forgetting app executor map**: Both `runner.ts` and `usePipelineRunner.ts` need executor entries
- **Type sync**: Both type definition locations must match
- **No test suite**: There is no formal test framework configured
- **No linter**: No ESLint/Prettier configuration exists

## Code Conventions

- Executor signature: `(ctx: ExecutionContext, inputs: ImageFrame[], params: Record<string, unknown>) => Promise<ImageFrame>`
- Return `{ bitmap, width, height, revision: Date.now() }` from executors
- Use `ctx.onProgress`, `ctx.onStatusMessage`, `ctx.onDownloadProgress` for UI feedback
- Check `ctx.abortSignal.aborted` before heavy computation
- Wrap node components in `BaseNode`, use icons from `@heroicons/vue/20/solid`
- Use `markRaw()` when registering node components in Vue Flow's `nodeTypes`
- IDs generated with `nanoid`
