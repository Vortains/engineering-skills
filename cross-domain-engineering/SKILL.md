---
name: cross-domain-engineering
description: Reference skill for OpenSpec spec-driven development, Architecture Decision Records (adr-tools), Chaos Mesh resilience testing, Infracost FinOps, and OWASP legacy2mcp migration. Use when writing specs/ADRs, running chaos experiments, estimating cloud costs, or wrapping legacy APIs into MCP servers.
---

# Cross-Domain Engineering

Reference guide synthesizing patterns from:
- `Fission-AI/OpenSpec`
- `npryce/adr-tools`
- `chaos-mesh/chaos-mesh`
- `infracost/infracost`
- `OWASP/legacy2mcp`

## 1. Spec-Driven Development (`Fission-AI/OpenSpec`)
- **Spec Before Code**: Capture intent, requirements, scenarios, and acceptance criteria in structured specs before implementation so humans and AI agents share a verifiable contract.
- **Delta Tracking**: Separate proposed changes from living system specs; archive completed change specs and reconcile deltas into the canonical spec tree.

## 2. Architecture Decision Records (`npryce/adr-tools`)
- **Immutable History**: Record significant architectural choices in `doc/adr/NNNN-title.md` with **Status** (Proposed/Accepted/Deprecated/Superseded), **Context**, **Decision**, and **Consequences**.
- **Superseding**: Never rewrite old accepted ADRs silently—create a new ADR that explicitly supersedes the previous one.

## 3. Chaos Engineering (`chaos-mesh/chaos-mesh`)
- **Controlled Blast Radius**: Define a steady-state hypothesis first (e.g., p99 latency < 500ms, error rate < 0.5%); scope `PodChaos`, `NetworkChaos`, or `IOChaos` to a single namespace/label selector with an explicit `duration` and abort condition.
- **Verify & Fix**: Run chaos experiments in staging/game-days to uncover missing timeouts, retry storms, or broken health probes.

## 4. Cloud FinOps (`infracost/infracost`)
- **Shift-Left Cost**: Run `infracost breakdown` and `infracost diff` on Terraform PRs so engineers see monthly cost deltas before `terraform apply`.
- **Cost Drivers**: Watch NAT gateways, cross-AZ data transfer, unattached EBS volumes, oversized RDS instances, and unbounded log ingestion.

## 5. Legacy-to-MCP Migration (`OWASP/legacy2mcp`)
- **Safe Exposure**: When wrapping legacy REST/SOAP/CLI systems as MCP tools, enforce strict input schemas, least-privilege credentials, output sanitization, and rate/scope limits.
- **Prompt Injection Defense**: Treat legacy data returned from MCP tools as untrusted; separate tool metadata from data payloads and require human-in-the-loop confirmation for state-mutating or destructive tool calls.
