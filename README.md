# Hi, I'm Albert 🐸

AI engineer in Montevideo 🇺🇾 · TypeScript all the way down.

I build the plumbing that lets AI agents reach things they can't touch on their own, and the tooling that shows whether those agents actually work in production.

[LinkedIn](https://www.linkedin.com/in/albert-alov-bba867413/) · [npm](https://www.npmjs.com/~vola-trebla) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.vola-trebla)

---

## 🚀 Flagship projects

| Project | What it does |
| ------- | ------------ |
| 👁️ [toad-eye](https://github.com/vola-trebla/toad-eye) | OpenTelemetry observability for LLM apps: auto-instrumentation for OpenAI, Anthropic, Gemini and Vercel AI SDK, cost tracking, budget guards, agent tracing, 8 Grafana dashboards. One line of code. |
| 🚇 [toad-tunnel-mcp](https://github.com/vola-trebla/toad-tunnel-mcp) | One MCP endpoint for all your PostgreSQL environments, with SSH tunnel management built in. |
| 🎭 [toadwright](https://github.com/vola-trebla/toadwright) | Playwright-style tests for AI agents: assert on OpenTelemetry `gen_ai` trajectories, run N times, gate on pass rate. |
| 🐸 [croak](https://github.com/vola-trebla/croak) | Croak before you install: shows what a repo or package install would do before any of its code runs. Built for AI coding agents. *Early-stage.* |
| ✅ [prompt-ci-cd](https://github.com/vola-trebla/prompt-ci-cd) | CI quality gate for LLM prompts: evals, baseline comparison, regression detection. |

---

## 🔌 MCP servers for AI agents

Each tool gives an agent a sense it doesn't have out of the box: binary formats, ASTs, runtime behavior, CI state. Small, self-contained, runs via `npx`, no infrastructure required.

| Package | What the agent can't do without it |
| ------- | ---------------------------------- |
| [playwright-trace-decoder-mcp](https://github.com/vola-trebla/playwright-trace-decoder-mcp) | Read Playwright trace.zip archives |
| [flakiness-knowledge-graph-mcp](https://github.com/vola-trebla/flakiness-knowledge-graph-mcp) | Understand which tests are historically flaky and why |
| [ast-impact-mapper-mcp](https://github.com/vola-trebla/ast-impact-mapper-mcp) | Know which tests are affected by a code change |
| [zod-contract-mock-forge-mcp](https://github.com/vola-trebla/zod-contract-mock-forge-mcp) | Generate typed mocks and boundary violations from Zod schemas |
| [playwright-spatial-layout-mcp](https://github.com/vola-trebla/playwright-spatial-layout-mcp) | See bounding boxes, occlusion, and viewport geometry |
| [playwright-network-chaos-mcp](https://github.com/vola-trebla/playwright-network-chaos-mcp) | Inject network failures into running Playwright tests |
| [v8-cpu-profile-decoder-mcp](https://github.com/vola-trebla/v8-cpu-profile-decoder-mcp) | Parse V8 CPU profiles and identify hotspots |
| [react-render-profile-mcp](https://github.com/vola-trebla/react-render-profile-mcp) | Read React DevTools Profiler exports |
| [release-readiness-triage-mcp](https://github.com/vola-trebla/release-readiness-triage-mcp) | Determine if a release is safe based on CI and flakiness history |
| [tsconfig-inheritance-flattener-mcp](https://github.com/vola-trebla/tsconfig-inheritance-flattener-mcp) | Resolve what TypeScript compiler options actually apply to a file |
| [tailwind-context-resolver-mcp](https://github.com/vola-trebla/tailwind-context-resolver-mcp) | Validate Tailwind classes against the local project config |
| [env-secret-exposure-analyzer-mcp](https://github.com/vola-trebla/env-secret-exposure-analyzer-mcp) | Detect secrets in .env files and logs before they leak |
| [ndjson-local-log-triage-mcp](https://github.com/vola-trebla/ndjson-local-log-triage-mcp) | Query and triage NDJSON logs without loading them into context |
| [sourcemap-retrace-mcp](https://github.com/vola-trebla/sourcemap-retrace-mcp) | Map minified stack traces back to original TypeScript source |

---

## 🧰 Stack

TypeScript · Node.js · MCP · LLM agents · OpenTelemetry · Playwright · PostgreSQL · Docker
