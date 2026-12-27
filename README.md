# Engineering Domain Skills

9 portable Agent Skills (\`SKILL.md\`) covering 61 engineering repositories across 9 domains. Compatible with Antigravity, Muse Code, Claude Code, Codex, OpenCode, and Cursor.

## Included Skills
- \`core-architecture-engineering\` — system-design-primer, etcd, microservices-demo, OpenAPI-Specification, kong, postgres
- \`auth-identity-authorization\` — firebase-admin-node, quickstart-js, openid-client, keycloak, opa, node-jsonwebtoken
- \`cybersecurity-anti-fraud\` — CheatSheetSeries, API-Security, wstg, ASVS, threat-dragon, turnstile-demo-workers, minfraud-api-node
- \`backend-engineering-integration\` — node, nest, fastify, bullmq, temporal, kafka, prisma, redis
- \`data-ml-engineering\` — airflow, dbt-core, python-bigquery, posthog, scikit-learn, dowhy, EconML, pandas
- \`frontend-product-engineering\` — react, next.js, TypeScript, tailwindcss, TanStack/query, shadcn-ui/ui, web-branch-deep-linking-attribution
- \`devops-cloud-infra\` — moby, docker/compose, terraform, actions/runner, opentelemetry-collector, prometheus, grafana, kubernetes
- \`software-quality-testing\` — playwright, vitest, jest, k6, newman, eslint, osv-scanner, mermaid
- \`cross-domain-engineering\` — OpenSpec, adr-tools, chaos-mesh, infracost, legacy2mcp

## Muse Agent Architecture — V3.1.1

A default passive architecture framework for Muse Code, containing one core skill and three contextual specialists:

- \`muse-agent-architecture-core\` — lightweight baseline applied on every prompt through a reviewed \`UserPromptSubmit\` hook.
- \`agentic-rag-routing\` — retrieval decisions, permissions, freshness, retry/idempotency and evidence provenance.
- \`self-improving-agent-evaluation\` — independent evaluation, statistical testing, change governance and rollback.
- \`multi-agent-routing-and-human-escalation\` — agent messages, delegation, ownership, shared state, recovery and approvals.

The plugin package and installation guide are in [muse-agent-architecture](./muse-agent-architecture/INSTALL.md). The always-on hook injects only a compact fixed policy; specialist skill bodies remain contextual to avoid wasting conversation context. Hooks require explicit review and approval in Muse Code.

## Install individual engineering skills

\`\`\`bash
muse skills install ./core-architecture-engineering --scope user
\`\`\`

Or copy skill folders to \`~/.config/muse/skills/\` (global) or \`.agents/skills/\` (per-project).
