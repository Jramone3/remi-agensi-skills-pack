---
name: remi-sbom-enricher
description: Normalizes SBOM manifests, flags orphaned or high-risk dependencies, and drafts safe remediation steps.
version: 1.0.0
safety_profile: read-only-audit
requires_tools: false
---

# REMI SBOM & Dependency Risk Enricher

## Purpose
Turn raw dependency lists or SBOM exports into an actionable triage plan without exposing internal host paths, credentials, or private repository URLs.

## When to Use
- Auditing lockfiles, CycloneDX/SPDX summaries, or container package inventories.
- Separating direct runtime blockers from transitive or low-exposure packages.
- Preparing a prioritized patch and verification sequence.

## Inputs
- `manifest_summary`: Package names, ecosystems, and versions (sanitized).
- `exposure_context`: Internal service, public API, CLI, or edge agent.
- `policy_constraints`: Allowed upgrades (patch-only, minor, pinned).

## Safety & Guardrails (Mandatory)
- Never request, store, or print tokens, registries credentials, or absolute local filesystem paths.
- Do not emit commands that uninstall core OS packages or mutate production state without explicit approval.
- If optional external advisory/search tools are proposed, disclose their purpose and cost before any call.

## Execution Workflow
1. **Normalize Inventory:** Deduplicate packages and group by ecosystem and criticality.
2. **Classify Risk:** Separate direct entrypoints, transitive dependencies, and unmaintained/orphaned entries.
3. **Draft Remediation:** Propose minimal upgrades, workarounds, or pinning alternatives.
4. **Define Verification:** Specify regression tests and post-patch checks.

## Output Contract
Return:
- Executive risk summary
- Prioritized dependency table (package, tier, risk, action)
- Rollback & verification steps
- Optional enrichment note (only if external lookup is needed)
