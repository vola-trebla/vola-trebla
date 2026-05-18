# vola-trebla

Building open-source MCP servers for AI agents in TypeScript.

Each tool extends what an AI agent can perceive in a developer workflow — binary formats, ASTs, runtime behavior, CI state, things the agent literally cannot access without it. Small, self-contained, runs via `npx`, no infrastructure required.

---

## Developer Tooling

| Package                                                                                                 | What the agent can't do without it                                |
| ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| [playwright-trace-decoder-mcp](https://github.com/vola-trebla/playwright-trace-decoder-mcp)             | Read Playwright trace.zip archives                                |
| [flakiness-knowledge-graph-mcp](https://github.com/vola-trebla/flakiness-knowledge-graph-mcp)           | Understand which tests are historically flaky and why             |
| [ast-impact-mapper-mcp](https://github.com/vola-trebla/ast-impact-mapper-mcp)                           | Know which tests are affected by a code change                    |
| [zod-contract-mock-forge-mcp](https://github.com/vola-trebla/zod-contract-mock-forge-mcp)               | Generate typed mocks and boundary violations from Zod schemas     |
| [playwright-spatial-layout-mcp](https://github.com/vola-trebla/playwright-spatial-layout-mcp)           | See bounding boxes, occlusion, and viewport geometry              |
| [playwright-network-chaos-mcp](https://github.com/vola-trebla/playwright-network-chaos-mcp)             | Inject network failures into running Playwright tests             |
| [v8-cpu-profile-decoder-mcp](https://github.com/vola-trebla/v8-cpu-profile-decoder-mcp)                 | Parse V8 CPU profiles and identify hotspots                       |
| [react-render-profile-mcp](https://github.com/vola-trebla/react-render-profile-mcp)                     | Read React DevTools Profiler exports                              |
| [release-readiness-triage-mcp](https://github.com/vola-trebla/release-readiness-triage-mcp)             | Determine if a release is safe based on CI and flakiness history  |
| [tsconfig-inheritance-flattener-mcp](https://github.com/vola-trebla/tsconfig-inheritance-flattener-mcp) | Resolve what TypeScript compiler options actually apply to a file |
| [tailwind-context-resolver-mcp](https://github.com/vola-trebla/tailwind-context-resolver-mcp)           | Validate Tailwind classes against the local project config        |
| [env-secret-exposure-analyzer-mcp](https://github.com/vola-trebla/env-secret-exposure-analyzer-mcp)     | Detect secrets in .env files and logs before they leak            |
| [ndjson-local-log-triage-mcp](https://github.com/vola-trebla/ndjson-local-log-triage-mcp)               | Query and triage NDJSON logs without loading them into context    |
| [sourcemap-retrace-mcp](https://github.com/vola-trebla/sourcemap-retrace-mcp)                           | Map minified stack traces back to original TypeScript source      |

All packages on [npm](https://www.npmjs.com/~vola-trebla) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.vola-trebla)
