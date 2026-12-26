# remi-agensi-skills-pack

Modular, local-first skill pack designed for Agensi.io with read-only defaults and zero mandatory paid tools.

## Included Skills
- `skills/rag-local-first/SKILL.md` — Low-memory RAG architecture and retrieval budgets.
- `skills/sbom-enricher/SKILL.md` — Dependency risk triage and remediation planning.
- `skills/runtime-hygiene/SKILL.md` — Service boundary, resilience, and healthcheck audits.

## Tooling Policy
- Default: 0 mandatory paid tools.
- Optional external lookups (e.g., `web_search_or_advisory_lookup` in `sbom-enricher`) require explicit prior disclosure and approval.

## Quick Usage Examples
- **rag-local-first:** "Design a low-memory local RAG retrieval budget for a 4 GB RAM node with zero paid APIs."
- **sbom-enricher:** "Triage this CycloneDX/SPDX dependency list and propose remediation steps in read-only mode."
- **runtime-hygiene:** "Audit these service boundaries and healthcheck definitions without modifying running services."

## Changelog
### v0.1.0 (2026-12-26)
- Initial public release with `manifest.json`, `LICENSE` (MIT), `SECURITY.md`, `.gitignore`, and three read-only, local-first skills.
- Confirmed zero mandatory paid tools by default; optional external lookups require explicit prior disclosure and approval.
