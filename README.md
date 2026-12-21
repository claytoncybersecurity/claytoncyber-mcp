# Clayton Cybersecurity — Public Security & Compliance MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-claytoncybersecurity-claytoncyber-mcp-ea32c191/badge.svg)](https://www.tensorblock.co/mcp/servers/github-claytoncybersecurity-claytoncyber-mcp-ea32c191)

[![Glama Grade A](https://glama.ai/mcp/connectors/io.github.claytoncybersecurity/claytoncyber-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.claytoncybersecurity/claytoncyber-mcp)
[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clayton%20Cybersecurity&connectorUrl=https%3A%2F%2Fclaytoncyber.com%2Fmcp)
[![Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-13294B)](https://claytoncyber.com/mcp)
[![Auth](https://img.shields.io/badge/Auth-None%20Required-2E7D32)](https://claytoncyber.com/agents.md)
[![Protocol](https://img.shields.io/badge/MCP-2025--11--25-C59B27)](https://claytoncyber.com/.well-known/mcp/server-card.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Zero-auth, zero-install **Streamable HTTP** [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server hosted by [Clayton Cybersecurity](https://claytoncyber.com/) (Aventura / Greater Miami, FL) giving AI agents, security engineers, and CISOs instant passive security diagnostics, CISA KEV lookups, MCP configuration security linting, 2026 U.S./Florida compliance reference data, and CFAA-verified delegated engagement intake.

- **Live MCP Endpoint:** `https://claytoncyber.com/mcp`
- **Glama Connector (Grade A · 15/15 Tools):** [Inspect tools & test online with Glama MCP Inspector](https://glama.ai/mcp/connectors/io.github.claytoncybersecurity/claytoncyber-mcp)
- **Official MCP Registry:** `io.github.claytoncybersecurity/claytoncyber-mcp`
- **MCP Server Card:** `https://claytoncyber.com/.well-known/mcp/server-card.json`
- **AI Agent Connection Guide:** `https://claytoncyber.com/agents.md`
- **Public Entity Knowledge Graph (JSON-LD 1.1):** `https://claytoncyber.com/.well-known/knowledge-graph.jsonld`
- **Free Web Email & DMARC Checker:** `https://claytoncyber.com/tools/email-check/`
- **Free 2-Min IT & Security Readiness Check:** `https://claytoncyber.com/tools/readiness-check/`

---

## Quick Connect (Zero Install, Zero API Key)

### Claude Code, Cursor (`.cursor/mcp.json`), Codex, Cline, Antigravity
```json
{
  "mcpServers": {
    "claytoncyber": {
      "type": "streamable-http",
      "url": "https://claytoncyber.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "claytoncyber": {
      "type": "http",
      "url": "https://claytoncyber.com/mcp"
    }
  }
}
```

### Instant `curl` Smoke Test
```bash
curl -sS -X POST https://claytoncyber.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

---

## 15 Public Tools (Zero SSRF · Strictly Passive Diagnostics)

### Passive Security, DNS, Vulnerability & Compliance Utilities
| Tool | Purpose | Network Behavior |
|---|---|---|
| `check_email_security` | Passive SPF, DMARC, MX, MTA-STS, and BIMI BEC spoofing scorecard (`A`–`F`) | Strictly passive Cloudflare `1.1.1.1` DoH (no SMTP packets) |
| `audit_domain_dns_security` | Passive DNSSEC (`DS`/`AD`), `CAA`, `TLS-RPT`, `HTTPS`/`SVCB`, recursive SPF lookup depth (RFC 7208 10-lookup limit), NS redundancy & common DKIM selectors | Strictly passive Cloudflare `1.1.1.1` DoH |
| `lookup_cisa_kev` | Search live cached official CISA Known Exploited Vulnerabilities catalog by CVE ID, vendor, product, ransomware campaign use, or recent days added (with CISA BOD 26-04 context) | Cached official CISA KEV feed |
| `audit_mcp_config_security` | Static linter for `server.json`, `server-card.json`, `tools/list`, or `mcpServers` configs: detects invisible Unicode tool poisoning, prompt-injection directives, hardcoded secrets, plaintext HTTP, deprecated SSE, and missing annotations | 100% offline static compute |
| `lookup_compliance_requirements` | Curated 2026 primary-source reference for Florida FIPA, SEC Reg S-P, FINRA 4511, HIPAA, CMMC 2.0, FTC Safeguards, NYDFS 500, PCI DSS v4.0.1, SOC 2, and CISA BOD 26-04 breach clocks & technical controls | 100% offline static reference |
| `get_threat_wire` | Curated live Threat Wire advisories from CISA, Krebs, BleepingComputer, SANS ISC, and The Record | Read-only cached feed |
| `analyze_http_security_headers` | Deterministically grades pasted HTTP response headers (HSTS, CSP, `X-Content-Type-Options`, `frame-ancestors`, `Referrer-Policy`, `Permissions-Policy`, COOP, cookies) and outputs hardened replacement headers | 100% offline static compute |
| `assess_security_readiness` | Deterministic 0–100 ransomware, BEC, backup, and owned-software readiness scorer | 100% offline static compute |

### Public Site Knowledge & Delegated Client Hiring
| Tool | Purpose |
|---|---|
| `search_site` | Search Clayton Cybersecurity's services, 107 case studies, 106 technology domains, and 164 engineering guides |
| `get_page` | Read any public `claytoncyber.com` page as clean Markdown |
| `list_services` | Return structured cybersecurity, managed IT, Enterprise OS, cloud, and private AI practices & SLAs |
| `get_engagement_protocol` | Return the 4-step delegated agent hiring protocol, CFAA DNS TXT proof rules, and payment rails |
| `submit_agent_engagement` | Submit a scoped engagement request on behalf of your org or a client you manage; returns `task_id`, `status_token`, and `_claytoncyber-auth.<domain>` DNS TXT challenge |
| `verify_target_authorization` | Trigger passive DoH verification of `_claytoncyber-auth.<domain>` for CFAA Proof-of-Authorization |
| `get_engagement_status` | Check delegated engagement and authorization status |

---

## 6 MCP Resources + Dynamic Page Template
- `claytoncyber://services/catalog` (`application/json`)
- `claytoncyber://engagement/protocol` (`application/json`)
- `claytoncyber://threat-wire/latest` (`application/json`)
- `claytoncyber://compliance/matrix` (`application/json`)
- `claytoncyber://guides/agents` (`text/markdown`)
- `claytoncyber://guides/llms` (`text/markdown`)
- `claytoncyber://page/{path}` (`text/markdown`, e.g. `claytoncyber://page/trust/`)

## 5 Reusable MCP Prompts
- `audit-domain-posture` — Full passive email + DNS security scorecard with copy-paste DNS remediation
- `triage-cve-kev` — CISA KEV ransomware triage and 72-hour patch plan
- `audit-my-mcp-server` — Tool-poisoning, secret hygiene, and registry-readiness audit
- `breach-clock-checklist` — Statutory breach-notification clock and technical containment checklist
- `hire-clayton-for-client` — Step-by-step delegated hiring & CFAA verification workflow

---

## Security & Privacy Guarantees
- **Public-only scope:** Connects exclusively to `https://claytoncyber.com/mcp`. No internal systems or private client data are exposed.
- **Zero SSRF:** Passive DNS queries target Cloudflare `1.1.1.1` DoH exclusively; static header, MCP, compliance, and readiness tools make zero outbound requests.
- **CFAA compliance:** All active testing or remediation requires explicit written authorization and DNS TXT Proof-of-Authorization.
- **Vulnerability disclosure:** [https://claytoncyber.com/trust/#vdp](https://claytoncyber.com/trust/#vdp) · `https://claytoncyber.com/.well-known/security.txt`
