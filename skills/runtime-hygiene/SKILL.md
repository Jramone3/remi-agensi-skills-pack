---
name: remi-runtime-hygiene
description: Audits service units, exposed ports, healthchecks, and fail-safe boundaries with read-only defaults.
version: 1.0.0
safety_profile: read-only-audit
requires_tools: false
---

# REMI Service & Runtime Hygiene Auditor

## Purpose
Review service configurations and runtime boundaries to reduce attack surface, prevent silent restarts, and enforce predictable failure behavior.

## When to Use
- Checking systemd/container unit definitions, bind addresses, and restart policies.
- Validating healthchecks, timeouts, and graceful shutdown behavior.
- Hardening local-first or self-hosted deployments before release.

## Inputs
- `service_specs`: Sanitized unit/config snippets, ports, and dependency notes.
- `runtime_env`: Linux workstation, container, edge node, or VM.
- `availability_goal`: Restart tolerance and recovery window.

## Safety & Guardrails (Mandatory)
- Never request, store, or print secrets, private keys, hostnames, or absolute `/home/...` paths.
- Default to read-only inspection commands; never include destructive cleanup or firewall flush commands by default.
- If optional external tools are proposed, disclose their purpose and cost before any call.

## Execution Workflow
1. **Map Boundaries:** Identify network listeners, auth/bridge toggles, and storage mounts.
2. **Audit Resilience:** Check `Restart`, backoff limits, health probes, and dependency ordering.
3. **Spot Drift:** Flag hardcoded state, unpinned runtimes, or missing log rotation limits.
4. **Sequence Fixes:** Order changes from lowest-risk config checks to controlled restarts.

## Output Contract
Return:
- Findings list (severity, component, impact)
- Safe remediation checklist (read-only first, then controlled apply)
- Post-change healthcheck criteria
