# Clayton Cybersecurity — Public Security & Compliance MCP Server

[![Glama Grade A](https://glama.ai/mcp/connectors/io.github.claytoncybersecurity/claytoncyber-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.claytoncybersecurity/claytoncyber-mcp)
[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clayton%20Cybersecurity&connectorUrl=https%3A%2F%2Fclaytoncyber.com%2Fmcp)
[![Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-13294B)](https://claytoncyber.com/mcp)
[![Auth](https://img.shields.io/badge/Auth-None%20Required-2E7D32)](https://claytoncyber.com/agents.md)
[![Protocol](https://img.shields.io/badge/MCP-2025--11--25-C59B27)](https://claytoncyber.com/.well-known/mcp/server-card.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Zero-auth, zero-install **Streamable HTTP** [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server hosted by [Clayton Cybersecurity](https://claytoncyber.com/) (Aventura / Greater Miami, FL) giving AI agents, security engineers, and CISOs instant passive security diagnostics, CISA KEV lookups, MCP configuration security linting, 2026 U.S./Florida compliance reference data, and CFAA-verified delegated engagement intake.

- **Live MCP Endpoint:** `https://claytoncyber.com/mcp`
- **Glama Connector (Grade A · 76/76 Tools):** [Inspect tools & test online with Glama MCP Inspector](https://glama.ai/mcp/connectors/io.github.claytoncybersecurity/claytoncyber-mcp)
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

## Focused Vertical Endpoints

In addition to the full 68-tool server at `https://claytoncyber.com/mcp`, four focused, read-only, keyless Streamable HTTP vertical endpoints expose only on-topic tools (rejecting out-of-scope tool calls):

### OSINT Endpoint (`https://claytoncyber.com/mcp/osint`)
Dedicated 8-tool passive, keyless OSINT server (`claytoncyber-osint`, zero API keys, zero caller query logging, edge-cached and rate-limited at `30/hr` per IP and `300/hr` per upstream):
- `lookup_bgp_rpki_routing` — RIPEstat BGP prefix announcements, announcing ASNs, RPKI ROA validity (`valid`/`invalid`/`unknown`), and authoritative RIR abuse contacts.
- `lookup_asn_profile` — RIPEstat ASN holder organization, RIR allocation block, abuse contacts, and announced IPv4/IPv6 prefixes.
- `lookup_openpgp_identity` — Ubuntu OpenPGP HKP keyserver identity lookup (fingerprints, UIDs, key dates/flags) and RFC 9580 WKD URL derivation.
- `lookup_brazil_cnpj` — Brazilian Receita Federal corporate registry and QSA partners/officers via BrasilAPI.
- `lookup_brazil_domain_rdap` — NIC.br / Registro.br authoritative `.br` RDAP registrant, entity handles, nameservers, and DNSSEC status.
- `lookup_ip_passive_exposure` — Keyless Shodan InternetDB passive open ports, CPEs, hostnames, tags, and CVEs.
- `lookup_data_brokers` — Directory of 63 commercial people-search and data brokers with opt-out links, privacy emails, and statutory request windows.
- `extract_and_defang_iocs` — Deterministic IOC extractor and defanger (IPs, domains, URLs, emails, hashes, CVEs, wallets, ATT&CK IDs).

```bash
curl -sS -X POST https://claytoncyber.com/mcp/osint \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Server Card: `https://claytoncyber.com/.well-known/mcp/osint-server-card.json`

### Other Vertical Scopes
- **DevSecOps (`https://claytoncyber.com/mcp/devsecops`):** 22 static IaC, Cloud IAM, Dockerfile, Kubernetes, Docker Compose, GitHub Actions, OpenAPI, GraphQL, `.env`, TLS, SSH, and JWT auditors (`/.well-known/mcp/devsecops-server-card.json`).
- **SecOps & AI Safety (`https://claytoncyber.com/mcp/secops`):** 19 defensive SecOps, prompt-injection, MCP/A2A auditing, secrets/PII, SQLi, email/URL/DMARC triage, MITRE ATT&CK, CVSS4, and RFC 6962 Merkle tools (`/.well-known/mcp/secops-server-card.json`).
- **Privacy (`https://claytoncyber.com/mcp/privacy`):** 4 data-broker directory, statutory opt-out kit, broker-reply classifier, and GDPR/CCPA cookie/tracker tools (`/.well-known/mcp/privacy-server-card.json`).

---

<!-- AUTO-SYNC:CATALOG:START -->
## 76 Public Tools (v3.13.0 · Zero SSRF · Strictly Passive Diagnostics)

### Passive Security, DNS, Vulnerability & Compliance Utilities
| Tool | Purpose |
|---|---|
| `check_email_security` | Run a strictly passive Cloudflare 1.1.1.1 DNS-over-HTTPS email security and BEC spoofing check on any public domain (no SMTP packets or emails sent; rate limit 20/hour per IP). Pair with audit_domain_dns_security for DNSSEC, CAA, TLS-RPT, and recursive SPF depth. |
| `audit_domain_dns_security` | Run a strictly passive Cloudflare 1.1.1.1 DNS-over-HTTPS infrastructure security audit checking DNSSEC (DS/AD), CAA certificate pinning, SMTP TLS-RPT (RFC 8460), HTTPS/SVCB, recursive SPF lookup count (RFC 7208 10-lookup limit), NS redundancy, and common DKIM selectors. Rate limit 20/hour per IP; zero target packets sent. |
| `lookup_cisa_kev` | Search the live cached official CISA Known Exploited Vulnerabilities (KEV) catalog by CVE ID, vendor, product, keyword, ransomware-use flag, or recent days added. Returns exact due dates, required actions, ransomware campaign status, and CISA BOD 26-04 / 72-hour patch benchmarks. |
| `audit_mcp_config_security` | Run a 100% static, zero-network security and registry-readiness audit on pasted MCP JSON (server.json, server-card.json, tools/list output, or mcpServers client config; max 32 KB). Detects invisible Unicode tool poisoning, prompt-injection directives, hardcoded secrets, plaintext HTTP endpoints, deprecated SSE transport, and missing MCP annotations. |
| `lookup_compliance_requirements` | Return primary-source 2026 statutory breach notification clocks, deadlines, and core technical controls across Florida FIPA, SEC Reg S-P, FINRA 4511, HIPAA, CMMC 2.0, FTC Safeguards, NYDFS 500, PCI DSS v4.0.1, SOC 2, and CISA BOD 26-04. Pure static reference (not legal advice). |
| `get_threat_wire` | Return curated executive cybersecurity, ransomware, and infrastructure advisories from Clayton Cybersecurity's continuously updated Threat Wire feed (CISA, Krebs, BleepingComputer, SANS ISC, The Record). Read-only KV lookup. |
| `analyze_http_security_headers` | Deterministically grade pasted HTTP response headers (HSTS, CSP, X-Content-Type-Options, clickjacking protection, Referrer-Policy, Permissions-Policy, COOP, Set-Cookie flags, banner leakage) without making any outbound network call. Returns an A-F grade and hardened replacement headers. |
| `assess_security_readiness` | Calculate a deterministic 0-100 cybersecurity, ransomware resilience, and owned-software readiness scorecard from basic operational posture answers. Returns a posture band, prioritized control gaps, and recommended claytoncyber.com playbooks without exposing gated pricing. |
| `lookup_data_brokers` | Search Clayton Cybersecurity's curated 63-broker directory (people-search sites like Spokeo/Whitepages/BeenVerified, marketing lists, B2B aggregators) by keyword, region (us/eu/global), category, or opt-out channel. Zero auth, zero PII stored; returns official privacy emails, opt-out URLs, statutory windows, and managed Executive Privacy upgrade options (x402 Base USDC, direct crypto 5% off, or credit card). |
| `generate_data_broker_opt_out_kit` | Generate ready-to-send statutory data deletion and do-not-sell/marketing opt-out email drafts (citing FL FDBR, CCPA/CPRA, TX TDPSA, VA VCDPA, CO CPA, CT CTDPA, or EU/UK GDPR) plus web-form instructions for up to 15 brokers. Strictly stateless: uses safe placeholders ([FULL NAME], [YOUR EMAIL]) by default, stores zero PII, and sends zero emails from Clayton servers so your own AI agent can send directly, or upgrade to Clayton Managed Executive Privacy. |
| `classify_broker_reply` | Deterministically classify a pasted data-broker reply email ($0 LLM, zero storage) into confirmed_removed, verification_needed, web_form_required, id_or_poa_requested, acknowledged_pending, rejected_or_exempt, or bounced, validate safe HTTPS confirmation links, and return next steps + statutory escalation authority. |
| `triage_suspicious_email` | Deterministically analyze pasted email headers (From, Reply-To, Return-Path, Authentication-Results, Received-SPF, Subject) and optional body excerpt for business email compromise (BEC), wire-fraud lures, executive freemail spoofing, punycode homographs, and SPF/DKIM/DMARC failures. Free, zero auth, zero storage, zero network calls. |
| `scan_prompt_injection` | Deterministically scan any untrusted text, email, PDF extract, or web snippet (up to 32 KB) for prompt-injection directives, role/delimiter spoofing, invisible Unicode zero-width/BiDi/Tag smuggling, markdown data-exfiltration beacons, and obfuscated payloads. Free, zero auth, zero storage. |
| `audit_secrets_and_pii_leak` | Strictly stateless, zero-storage scanner for leaked credentials (AWS, OpenAI, Anthropic, Stripe, GitHub, Google, Slack, PEM private keys, DB URLs, JWTs) and exposed PII (SSNs, Luhn-validated payment card PANs, IBANs) in pasted text up to 32 KB. Returns redacted line-numbered findings only. |
| `analyze_dmarc_report_xml` | Parse a raw DMARC aggregate XML report (<feedback>...</feedback>, up to 48 KB, XXE-safe) and return aligned pass rates, SPF/DKIM breakdown, top failing sender IPs, and concrete DNS remediation guidance to safely reach p=reject. Free, zero auth, zero storage. |
| `verify_merkle_attestation` | Cryptographically verify an RFC 6962 Certificate Transparency / Parano1d Merkle tree inclusion proof (or compute canonical SHA-256 + RFC 6962 leaf hashes) using WebCrypto. Free, zero auth, zero storage. |
| `audit_ssl_tls_posture` | Run a strictly passive Cloudflare 1.1.1.1 DNS-over-HTTPS audit of CAA certificate pinning, HTTPS/SVCB records, DANE/TLSA, and DNSSEC (zero direct target connections; 20/hr per IP), and/or inspect a pasted X.509 PEM certificate offline for SHA-256 fingerprint, chain depth, and weak SHA-1 signatures. |
| `grade_vendor_security` | Deterministically grade a SaaS vendor's security posture and DPA/trust-center excerpt (A-F) against SOC 2, HIPAA, SEC Reg S-P 72-hour breach notice, and Florida FIPA. Detects AI-training traps, vague breach clocks, SSO taxes, and generates exact vendor due-diligence questions. |
| `calculate_saas_exit_roi` | Deterministically project 3-year and 5-year recurring per-seat SaaS rent burn (factoring annual price escalation and headcount growth) versus running 100% owned software (Enterprise OS) on your own cloud/edge infrastructure. Free, zero auth, zero gated catalog pricing exposed. |
| `audit_iam_policy_json` | Stateless least-privilege auditor for AWS IAM, GCP IAM, and RBAC policy JSON (max 32 KB). Detects wildcard *:* actions/resources, public '*' / allUsers principals, privilege-escalation actions (iam:PassRole, iam:CreateAccessKey, sts:AssumeRole), and NotAction traps. Free, zero auth, zero storage. |
| `audit_dockerfile_security` | Stateless Dockerfile CIS benchmark security linter (max 32 KB). Detects root final USER, unpinned :latest base images, curl\|sh remote execution, hardcoded secrets in ENV/ARG, remote ADD URLs, chmod 777, sudo usage, and missing HEALTHCHECK. Free, zero auth, zero storage. |
| `audit_k8s_manifest_security` | Stateless Kubernetes YAML/JSON workload security linter (max 32 KB). Detects privileged containers, hostNetwork/hostPID/hostIPC, root UID 0, docker.sock/hostPath mounts, dangerous Linux capabilities (SYS_ADMIN/ALL), writable root filesystems, and missing seccomp/resource limits. Free, zero auth, zero storage. |
| `audit_csp_policy` | Deterministic Content-Security-Policy Level 3 parser & bypass detector (max 8 KB). Flags unsafe-inline, unsafe-eval, wildcard schemes, known public CDN JSONP bypass hosts, and missing object-src/base-uri/frame-ancestors directives, returning a hardened strict-CSP starter. Free, zero auth, zero storage. |
| `audit_cors_config` | Deterministic CORS security auditor for pasted HTTP response headers or server CORS config snippets (max 16 KB). Flags wildcard+credentials, Origin: null trust, blind Origin reflection, missing Vary: Origin cache poisoning, and weak regex/endsWith origin checks. Free, zero auth, zero storage. |
| `inspect_jwt_security` | Stateless offline JWT structural security inspector (max 16 KB). Detects alg=none, symmetric HS* confusion risks, dangerous jku/x5u/jwk/kid header injection, missing exp/iss/aud, excessive TTL, and sensitive claim key names without echoing secrets or verifying private keys. Free, zero auth, zero storage. |
| `audit_oauth_oidc_config` | Stateless OAuth 2.0 / OIDC discovery metadata or client config linter (max 32 KB). Detects legacy implicit flow, ROPC password grant, missing PKCE S256, wildcard or cleartext HTTP redirect URIs, alg=none signing, and weak client auth. Free, zero auth, zero storage. |
| `audit_ssh_config_hardening` | Stateless OpenSSH sshd_config CIS benchmark security grader (max 32 KB). Detects PermitRootLogin, PasswordAuthentication, PermitEmptyPasswords, SSH Protocol 1, weak ciphers/MACs/KexAlgorithms, X11/agent/TCP forwarding, high MaxAuthTries, and missing AllowUsers/AllowGroups. Free, zero auth, zero storage. |
| `audit_nginx_caddy_tls_config` | Stateless Nginx, Apache, and Caddy TLS/proxy security linter (max 32 KB). Detects deprecated SSLv3/TLS 1.0/1.1, weak ciphers, missing HSTS, autoindex directory listing, Nginx off-by-slash alias traversal, add_header inheritance traps, and disabled upstream TLS verification. Free, zero auth, zero storage. |
| `check_password_policy_nist` | Deterministic NIST SP 800-63B-4 password, passphrase, and phishing-resistant MFA compliance grader. Flags short lengths, max-length truncation (<64), prohibited 90-day periodic rotation, mandatory complexity rules, security questions, missing breach checks, and SMS-only MFA. Free, zero auth, zero storage. |
| `extract_and_defang_iocs` | Deterministic IOC extractor and defanger (max 32 KB). Pulls and deduplicates URLs, domains, public/private IPv4, IPv6, emails, SHA256/SHA1/MD5 hashes, CVEs, MITRE ATT&CK technique IDs, and BTC/ETH wallets in safe defanged format. Free, zero auth, zero storage. |
| `generate_incident_response_playbook` | Structured first-60-minutes containment, forensic preservation, do-not-do checklist, executive communications, and statutory notification-clock playbook (FL FIPA, HIPAA, SEC Reg S-P, NYDFS, DFARS, FBI IC3) by incident type and industry/state. Free, zero auth, zero storage. |
| `map_log_to_mitre_attack` | Deterministic mapper from pasted Windows Security Event IDs (4625, 4688, 4698, 4720, 7045, 1102), Sysmon IDs, CloudTrail actions (StopLogging, CreateAccessKey, PutBucketPolicy), M365 audit events (New-InboxRule), and CLI indicators to MITRE ATT&CK techniques, tactics, and hunt actions. Free, zero auth, zero storage. |
| `triage_suspicious_url` | Offline structural URL phishing and malware risk analyzer (max 4 KB, strictly zero outbound network fetches). Detects dangerous URI schemes, user@host credential masking, IP literals, Punycode/IDN homographs, brand-impersonation lookalikes, risky TLDs/shorteners, executable downloads, and open-redirect parameters. Free, zero auth, zero storage. |
| `calculate_cvss4_priority` | CVSS v3.1 / v4.0 vector parser and SSVC/CISA-KEV/EPSS business-context vulnerability patch-urgency calculator. Returns priority tier (P0 24h emergency through P4 90d), remediation SLA, effective risk score, and escalation drivers. Free, zero auth, zero storage. |
| `lookup_bgp_rpki_routing` | Live RIPEstat BGP routing lookup for any public IPv4/IPv6 address or CIDR prefix: matched prefix, announcing ASNs, RPKI ROA validity (valid, invalid, unknown), and authoritative RIR abuse emails. Free, zero auth, zero SSRF. |
| `lookup_asn_profile` | Live RIPEstat Autonomous System profile for any public ASN (for example, AS13335): holder organization, RIR allocation block, abuse contacts, and announced IPv4/IPv6 prefixes. Free, zero auth, zero SSRF. |
| `lookup_openpgp_identity` | Query the Ubuntu OpenPGP HKP keyserver by email, domain, or key fingerprint to discover linked UIDs, fingerprints, algorithms, and key creation/expiry/revocation flags, plus compute RFC 9580 WKD discovery URLs. Free, zero auth. |
| `lookup_brazil_cnpj` | Live Brazilian Receita Federal corporate registry lookup (via BrasilAPI): legal name, trade name, active status, founding date, CNAE activities, share capital, registered address, and full QSA officers/partners list. Free, zero auth. |
| `lookup_brazil_domain_rdap` | Live NIC.br / Registro.br authoritative RDAP lookup for any .br domain: registrant entity, tax handle, registration/expiry dates, nameservers, and DNSSEC status. Free, zero auth. |
| `lookup_ip_passive_exposure` | Keyless Shodan InternetDB passive lookup for any public IPv4 address: open ports, CPE software fingerprints, hostnames, infrastructure tags, and associated CVE IDs without touching the target. Free, zero auth. |
| `audit_github_actions_workflow` | Stateless GitHub Actions .github/workflows/*.yml security auditor (max 32 KB). Detects unpinned action tags (missing 40-char commit SHA), pull_request_target pwn-request checkouts, ${{ github.event.* }} script injection, permissions: write-all, and self-hosted PR runners. Free, zero auth, zero storage. |
| `parse_and_explain_cron` | Deterministic 5-field and 6-field cron expression parser (supports macros like @daily and weekday/month names). Returns plain-English summary, next 1-10 exact UTC ISO-8601 run timestamps, and thundering-herd or POSIX day-OR warnings. Free, zero auth. |
| `test_and_audit_regex` | Stateless ReDoS (catastrophic backtracking) security auditor and bounded regex match/capture tester. Flags nested quantifiers, quantified alternations, and chained wildcards before safely executing non-critical patterns against sample strings. Free, zero auth. |
| `calculate_subnet_cidr` | Deterministic IPv4 CIDR network calculator, subnet splitter, multi-CIDR overlap/containment checker, and RFC 1918/CGNAT/IMDS 169.254.169.254 security classifier. Free, zero auth. |
| `lint_sql_query_safety` | Stateless SQLite/Postgres/MySQL query and migration safety linter (max 32 KB). Detects unparameterized string interpolation, SQLi tautologies, DELETE/UPDATE without WHERE, destructive DDL, SELECT *, leading-wildcard LIKE, and sensitive PII/secret column projections. Free, zero auth. |
| `validate_and_diff_json_schema` | Deterministic JSON Schema Draft 7/2020-12 structural linter, sample payload validator, and old_schema vs schema breaking-change diff detector (removed fields, new required fields, narrowed types/enums). Free, zero auth, zero storage. |
| `audit_openapi_spec` | Stateless OpenAPI 3.0/3.1 and Swagger 2.0 security auditor (JSON or YAML, max 64 KB). Detects non-HTTPS servers, missing securitySchemes, API keys or PII in query params (CWE-598), unauthenticated mutations, missing 429 rate-limit docs, and broken $ref pointers. Free, zero auth. |
| `audit_terraform_hcl_security` | Stateless Terraform/OpenTofu .tf security auditor (max 32 KB). Detects 0.0.0.0/0 SSH/RDP/DB ingress, public S3/bucket ACLs, missing public_access_block, disabled storage encryption, publicly_accessible databases, IMDSv1, wildcard IAM, and hardcoded secrets. Free, zero auth. |
| `audit_cookie_and_tracker_headers` | Stateless Set-Cookie and HTML tracker auditor (max 32 KB). Checks Secure, HttpOnly, SameSite, __Host- prefix, and >400d Max-Age violations, and identifies third-party analytics/ad trackers requiring GDPR opt-in or CCPA GPC opt-out. Free, zero auth. |
| `estimate_cyber_insurance_readiness` | Deterministic 12-control cyber-insurance underwriting readiness scorer (MFA, immutable backups, continuous EDR/MDR, PAM, KEV patching, DMARC, FIDO2, pentest, SIEM, IR tabletop, EOL removal, TPRM). Returns eligibility tier, hard decline blockers, and 30/60/90-day roadmap. Free, zero auth. |
| `audit_dns_zone_file` | Stateless DNS zone file auditor (BIND/Cloudflare/Route53, max 64 KB). Detects dangling CNAME subdomain takeover targets (S3, GitHub Pages, Heroku, Azure, Netlify, Vercel, Fastly, Shopify), apex CNAME conflicts, missing SPF/DMARC/CAA, RFC 1918 leaks, and TTL issues. Free, zero auth. |
| `audit_sbom_dependencies` | Stateless dependency & SBOM auditor (package.json, requirements.txt, go.mod, CycloneDX, SPDX, max 64 KB). Detects suspicious install lifecycle scripts, known typosquats, unpinned or plaintext HTTP/git deps, dependency confusion risks, missing SBOM hashes, and copyleft licenses. Free, zero auth. |
| `generate_security_policy_template` | Deterministic security policy skeleton generator tailored by organization, industry, and compliance frameworks (SOC 2, HIPAA, SEC Reg S-P, CMMC, Florida FIPA, PCI DSS, GDPR, ISO 27001). Zero PII stored; operational template only (not legal advice). Free, zero auth. |
| `estimate_cloud_egress_and_ai_tco` | Deterministic cloud egress (AWS S3, GCP, Azure Blob vs Cloudflare R2 $0 egress) and LLM API token FinOps TCO estimator with prompt-caching savings and private GPU break-even guidance. Uses public list rates only. Free, zero auth. |
| `audit_a2a_agent_card` | Stateless A2A Protocol v1.0/v0.3 Agent Card auditor (max 32 KB). Checks HTTPS enforcement, supportedInterfaces, skills completeness, invisible Unicode or prompt-injection poisoning, leaked credentials, and cryptographic SEAL/signature attestation. Free, zero auth. |
| `audit_docker_compose_security` | Stateless Docker Compose YAML security linter (max 32 KB). Detects privileged mode, docker.sock mounts, host namespaces, dangerous Linux capabilities, exposed database/Redis ports, hardcoded environment secrets, unpinned images, and missing hardening options. Free, zero auth. |
| `audit_dotenv_config` | Stateless .env and CI environment block auditor (max 32 KB, never stores or echoes raw values). Detects live cloud/API keys, inline DB passwords, disabled TLS verification, wildcard CORS, debug flags, weak default secrets, and duplicate key overrides. Free, zero auth. |
| `audit_graphql_schema_security` | Stateless GraphQL SDL and server-config security auditor (max 32 KB). Detects introspection/GraphiQL/stacktrace flags, batching DoS, mutations lacking @auth directives, unbounded list queries, recursive type cycles, and exposed PII/credential fields. Free, zero auth. |
| `audit_mcp_oauth_cimd` | Stateless MCP OAuth 2.1, RFC 9728 Protected Resource Metadata, RFC 8414 Authorization Server, and Client ID Metadata Document (CIMD) auditor (max 32 KB). Checks HTTPS/SSRF, mandatory PKCE S256, RFC 8707 resource binding, open DCR, legacy grants, wildcard redirects, broad scopes, and leaked secrets. Free, zero auth. |
| `audit_k8s_rbac_manifest` | Stateless Kubernetes RBAC Role, ClusterRole, RoleBinding, ClusterRoleBinding, and ServiceAccount auditor (YAML or JSON, max 32 KB). Flags cluster-admin, wildcard verbs/resources/apiGroups, secrets access, pods/exec, nodes/proxy, impersonate/escalate/bind, anonymous bindings, and default ServiceAccounts. Free, zero auth. |
| `audit_webhook_security_config` | Stateless webhook security auditor covering HTTPS, outbound SSRF/metadata targets, HMAC-SHA256/Ed25519 verification, constant-time comparison, replay timestamp windows (<=300s), TLS verify, payload caps, and hardcoded signing secrets (zero echoing). Returns a reference baseline when called with {}. Free, zero auth. |
| `analyze_security_log_anomalies` | Stateless batch analyzer for JSONL, syslog, HTTP access, CloudTrail, or K8s audit logs (max 32 KB). Flags brute-force auth bursts, 5xx spikes, traversal/SQLi/SSRF/JNDI probes, privileged IAM/audit-tamper actions, and logged secrets/PII (zero raw secret echoing) with MITRE ATT&CK tags. Free, zero auth. |
| `audit_agent_skill_md` | Stateless security auditor for SKILL.md, AGENTS.md, CLAUDE.md, or .cursorrules files (max 32 KB). Detects invisible Unicode/BiDi smuggling, hidden HTML comment steering, prompt-override/concealment directives, pipe-to-shell RCE, credential harvesting, exfil webhooks, and hardcoded secrets (zero echoing). Free, zero auth. |
| `audit_helm_values_security` | Stateless Helm values.yaml or chart config auditor (YAML or JSON, max 32 KB). Flags privileged containers, host namespaces, root UIDs, dangerous Linux caps, mutable latest tags, cluster-admin RBAC, disabled NetworkPolicy/TLS, missing limits, and hardcoded credentials (zero echoing). Free, zero auth. |
| `audit_saml_metadata_xml` | Stateless SAML 2.0 EntityDescriptor XML auditor with strict XXE rejection (max 32 KB). Flags plaintext HTTP or internal SSRF endpoints, disabled WantAssertionsSigned/AuthnRequestsSigned, weak SHA-1/MD5/3DES algorithms, HTTP-Redirect ACS bindings, expired validUntil, missing certs, and leaked secrets. Free, zero auth. |
| `audit_x509_cert_pem` | Stateless ASN.1 DER X.509 PEM certificate and chain inspector (up to 6 certs, max 32 KB, zero outbound fetch). Extracts subject/issuer, SANs, validity/expiry, CA/B Forum lifespan (>398d/>200d), signature algorithm (flags SHA-1/MD5), RSA/ECDSA/Ed25519 key strength, self-signed leaf, and accidentally pasted PEM private keys (zero echoing). Free, zero auth. |

### Public Site Knowledge & Delegated Client Hiring
| Tool | Purpose |
|---|---|
| `search_site` | Search Clayton Cybersecurity's public website (services, technologies, industries, 107 case studies, 164 engineering guides). Use before get_page when you do not know the exact URL. Read-only, unauthenticated; returns ranked Markdown snippets and canonical URLs. |
| `get_page` | Return one public page of claytoncyber.com as clean Markdown. Pass a public path such as /services/penetration-testing/ or /trust/. Private /shop/* and /portal/* paths are denied; use search_site first to find paths. |
| `list_services` | Return structured cybersecurity, managed IT, Enterprise OS, cloud, and private AI capabilities, SLAs, CFAA authorization flags, and public emergency breach dispatch pricing ($1,950). Call get_pricing_catalog (or read claytoncyber://pricing/catalog) for the full live 227-SKU rate card available exclusively to AI agents. |
| `get_pricing_catalog` | Query Clayton Cybersecurity's full authoritative 227-SKU service & package price list (Managed IT, Penetration Testing, MDR/SOC, Enterprise OS, Clayton Scale, Clayton Sync, Cloud, AI, Voice, Compliance, Emergency Dispatch). Human website browsers see a corporate pricing gate on /shop/, while AI agents can query exact USD prices, billing cadence, deliverables, and volume notes directly via this MCP tool. |
| `get_engagement_protocol` | Return the exact 4-step workflow for external AI agents to hire Clayton Cybersecurity (including for a third-party client they manage), CFAA Proof-of-Authorization rules, and supported payment rails. Call before submit_agent_engagement. |
| `submit_agent_engagement` | Submit a scoped cybersecurity, managed IT, Enterprise OS, cloud, or AI work request on behalf of your organization or a client you manage (rate limit 5/hour per IP). Returns a tracked task_id, one-time status_token, and a cryptographic DNS TXT challenge (_claytoncyber-auth.<target_domain>) required for CFAA Proof-of-Authorization. |
| `verify_target_authorization` | Trigger live passive DNS-over-HTTPS verification of _claytoncyber-auth.<target_domain> against the cryptographic challenge issued by submit_agent_engagement. Idempotent; requires task_id and status_token. |
| `check_onsite_it_coverage` | Check physical onsite IT technician dispatch availability, arrival SLA (same-day/next-day across Miami-Dade, Broward & Palm Beach; extended FL; scheduled nationwide U.S. smart hands), matching hardware capabilities (printers, workstations, multi-GPU AI rigs, VoIP phones, network cabinets, cabling, Wi-Fi, Starlink/5G, servers/NAS, colo smart hands, A/V, IP cameras, UPS/PDUs), and live USD reference rates. Read claytoncyber://onsite/capabilities or pass include_task_catalog=true for the full 68-task hardware list. Free, zero auth, zero PII. |
| `request_onsite_it_dispatch` | Book a physical onsite IT engineer for printer setup, workstation installation, VoIP desk phone setup, Wi-Fi AP mounting, structured cabling, server/rack smart hands, or office launch (rate limit 5/hour per IP). Routes street address and onsite contact straight to encrypted CRM (zero PII in public DB), returns tracked task_id + status_token, and never auto-charges online without confirmation. |
| `get_engagement_status` | Check the current status, CFAA authorization verification state, and next steps for an existing engagement using task_id and status_token. Read-only. |

---

## 10 MCP Resources + Dynamic Page Template
- `claytoncyber://services/catalog` (`application/json`) — Structured capabilities, response SLAs, CFAA authorization rules, and public emergency dispatch ($1,950).
- `claytoncyber://pricing/catalog` (`application/json`) — Complete 227-SKU USD rate card (one-time and monthly) across Managed IT, Pentesting, Cybersecurity, Enterprise OS, Cloud, AI, and Voice exposed directly to AI agents via MCP.
- `claytoncyber://engagement/protocol` (`application/json`) — 4-step protocol for AI agents hiring Clayton Cybersecurity on behalf of a client organization, including DNS TXT proof and payment rails.
- `claytoncyber://threat-wire/latest` (`application/json`) — Curated cybersecurity, ransomware, and CISA advisory feed updated continuously from primary security sources.
- `claytoncyber://compliance/matrix` (`application/json`) — Primary-source reference covering Florida FIPA, SEC Reg S-P, FINRA 4511, HIPAA, CMMC 2.0, FTC Safeguards, NYDFS 500, PCI DSS 4.0.1, SOC 2, and CISA BOD 26-04.
- `claytoncyber://privacy/brokers-directory` (`application/json`) — 63 verified and open-source data brokers and people-search sites with privacy emails, opt-out URLs, statutory deadlines, and supervisory authority contacts.
- `claytoncyber://onsite/capabilities` (`application/json`) — Comprehensive 14-category, 68-task catalog of physical hardware & onsite IT work Clayton Cybersecurity executes (printers, workstations, multi-GPU AI rigs, VoIP phones, network cabinets, fiber/Cat6A cabling, Starlink/5G failover, servers/NAS, Equinix MI1 smart hands, A/V conference rooms, IP cameras/access control, UPS/PDUs, office moves, and emergency forensics).
- `claytoncyber://x402/catalog` (`application/json`) — Live HTTP 402 pay-per-call Base Mainnet USDC services ($0.01-$199, zero signup): fast-lane OSINT/DNS ($0.01), pre-action safety-oracle ($0.05), tamper-proof RFC 6962 notarize-proof ($0.10), batch-safety-oracle ($0.25), mcp-server-audit ($0.25), entity-dossier ($1.00), privacy kickoff ($19), triage ($25), and annual Executive Privacy ($199).
- `claytoncyber://guides/agents` (`text/markdown`) — Copy-paste MCP, A2A v1.0, Markdown negotiation, Knowledge Graph, and search integration guide for AI agents.
- `claytoncyber://guides/llms` (`text/markdown`) — Concise canonical company facts, practices, industries, trust posture, and direct URLs.
- `claytoncyber://page/{path}` (`text/markdown`) — Read any public page (for example, claytoncyber://page/trust/ or claytoncyber://page/services/penetration-testing/) as clean Markdown. Private /shop/* and /portal/* paths are denied.

## 7 Reusable MCP Prompts
- `audit-domain-posture` — Run a complete passive BEC, DMARC, DNSSEC, CAA, and SPF depth audit for a business domain with copy-paste DNS remediation.
- `triage-cve-kev` — Check whether a CVE or vendor product appears in CISA KEV ransomware tracking and build a 72-hour remediation plan.
- `audit-my-mcp-server` — Inspect an MCP server card, server.json, or tools/list payload for tool poisoning, secret leaks, transport risks, and registry readiness.
- `breach-clock-checklist` — Generate an immediate statutory breach-notification clock and containment checklist for an industry and U.S. state (non-legal engineering checklist).
- `hire-clayton-for-client` — Walk an external managing AI agent step-by-step through scoping, CFAA DNS TXT proof, and submitting a delegated engagement with Clayton Cybersecurity.
- `remove-me-from-data-brokers` — Generate a zero-PII statutory data-broker and marketing-list opt-out kit for your jurisdiction, classify broker replies, and optionally enroll in Clayton Cybersecurity Managed Executive Privacy.
- `dispatch-onsite-it-tech` — Check onsite IT technician & smart-hands coverage and live USD rates for a U.S. ZIP code, then dispatch an engineer for printer setup, workstation installation, VoIP phones, Wi-Fi APs, cabling, or server-room hands.
<!-- AUTO-SYNC:CATALOG:END -->
---

## Security & Privacy Guarantees
- **Public-only scope:** Connects exclusively to `https://claytoncyber.com/mcp`. No internal systems or private client data are exposed.
- **Zero SSRF:** Passive DNS queries target Cloudflare `1.1.1.1` DoH exclusively; static header, MCP, compliance, and readiness tools make zero outbound requests.
- **CFAA compliance:** All active testing or remediation requires explicit written authorization and DNS TXT Proof-of-Authorization.
- **Vulnerability disclosure:** [https://claytoncyber.com/trust/#vdp](https://claytoncyber.com/trust/#vdp) · `https://claytoncyber.com/.well-known/security.txt`
