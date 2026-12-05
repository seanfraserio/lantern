# Development toolchain

Use Node.js **20.19 or newer in the Node 20 line**, **22.13 or newer in the Node 22 line**, or a supported Node 24+ release for repository development. Vite 7 requires Node 20.19+/22.12+ and ESLint 10 requires Node 20.19+/22.13+. This development requirement does not change published packages' production `engines.node` declarations (`>=20.0.0`).

The test runner and V8 coverage plugin use matching Vitest 4.1.x versions (minimum 4.1.11). Vite stays on the compatible 7.x line; tsup stays on 8.x because tsup 9 requires Node 22.18+/24.11+. ESLint uses `eslint.config.mjs` (flat configuration), with the existing unused-variable error and explicit-any warning policy retained.

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm test
pnpm typecheck
pnpm lint
pnpm test:dependency-contracts
pnpm pack:check
pnpm audit --prod --json
pnpm audit --json
```

Native `better-sqlite3` bindings must match the active Node ABI. After switching Node major versions, rebuild the native module with lifecycle scripts enabled and verify an actual in-memory database query. A successful install or a no-op rebuild alone does not establish native compatibility.

## Patched transitive advisories

`pnpm audit` and `pnpm audit --audit-level=high` are both expected to exit 0. Do not add audit ignores, and do not lower `--audit-level`.

- **OpenTelemetry Core** (GHSA-8988-4f7v-96qf) is patched by the parent override `@google-cloud/pubsub>@opentelemetry/core` (`>=2.8.0 <3`). Pub/Sub 5 stays on Node 20 and only constructs `W3CTraceContextPropagator`, which Core 2.12.1 still exports with the same signature. Core 3 and Pub/Sub 6 require Node 22, so do not take those majors and do not replace `@opentelemetry/core` globally.
- **esbuild** (GHSA-g7r4-m6w7-qqqr) is patched by the version override `esbuild@0.27` (`>=0.28.1 <0.29`). tsup 8.5.1 still declares `esbuild@^0.27.0`; Vite 7.3 allows `^0.28.0`, and `bundle-require` accepts `esbuild@>=0.18`. Do not add a global `esbuild` override, and do not upgrade to Node-22-only tsup 9.
