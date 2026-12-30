# Loop Quantum Gravity Lab

Loop Quantum Gravity Lab presents concepts from loop quantum gravity and spin-foam research as interactive visual research surfaces. The theory panel includes EPRL vertex-amplitude material, a Barrett–Crane comparison and black-hole entropy; chart and field components provide associated visual exploration.

## Explore the workspace

- `src/components/theory-panel.tsx` and `formula.tsx`: explanatory models and expressions
- `src/components/spin-network.tsx`: spin-network representation
- `src/components/action-landscape.tsx`, `hessian-chart.tsx` and `bounce-chart.tsx`: research visualization components
- `src/components/entropy-panel.tsx` and `gw-chart.tsx`: additional visual research surfaces

The client lives in `src/`; companion server components are in `server/`, database migrations in `migrations/`, and application assets in `public/`. The Vite and TypeScript setup is recorded in `vite.config.ts` and `tsconfig.json`, with dependencies locked in `package-lock.json`.

## Development and verification

The package defines development, build, type-check, test, and lint scripts. See the exact [source revision](https://github.com/aixaria0/loop-quantum-gravity-lab/tree/605f2758877bb50737c0b9ad88559f3d2c2fc542) for the script definitions and dependencies.

Current status: exploratory application source; the reviewed revision's runtime behavior and research quantities have not been independently verified. Scientific validation of these models and quantitative outputs is a separate step.
