# Security Policy

## Scope & Defaults
All skills in `remi-agensi-skills-pack` operate under a **read-only, local-first default**:
- **Zero mandatory paid tools:** No external APIs or paid integrations are required to run any skill in this pack.
- **No secret handling:** Skills must never request, store, log, or print API keys, tokens, credentials, private keys, or absolute local filesystem paths.
- **No destructive defaults:** Skills must not emit destructive system commands, uninstall core packages, or mutate production services without explicit user approval.
- **Explicit external cost disclosure:** Optional external lookups (such as `web_search_or_advisory_lookup` in `remi-sbom-enricher`) require clear prior disclosure of purpose and cost before execution.

## Reporting a Vulnerability
If you identify a security issue, unsafe prompt pattern, or unintended data exposure in any `SKILL.md` or `manifest.json`:
1. Do not open a public issue with sensitive details or exploit payloads.
2. Report it privately through GitHub Security Advisories on this repository (`Security` tab -> `Report a vulnerability`).
3. Include the affected skill ID, file path, and reproduction steps so a patched release can be issued.
EO
cat <<'EOF' > LICENSE
MIT License

Copyright (c) 2026 Jramone3

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
