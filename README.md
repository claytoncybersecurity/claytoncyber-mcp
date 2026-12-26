# Clayton Cybersecurity — Public Security & Compliance MCP Server

[![Glama Grade A](https://glama.ai/mcp/connectors/io.github.claytoncybersecurity/claytoncyber-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.claytoncybersecurity/claytoncyber-mcp)
[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clayton%20Cybersecurity&connectorUrl=https%3A%2F%2Fclaytoncyber.com%2Fmcp)
[![Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-13294B)](https://claytoncyber.com/mcp)
[![Auth](https://img.shields.io/badge/Auth-None%20Required-2E7D32)](https://claytoncyber.com/agents.md)
[![Protocol](https://img.shields.io/badge/MCP-2025--11--25-C59B27)](https://claytoncyber.com/.well-known/mcp/server-card.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Zero-auth, zero-install **Streamable HTTP** [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server hosted by [Clayton Cybersecurity](https://claytoncyber.com/) (Aventura / Greater Miami, FL) giving AI agents, security engineers, and CISOs instant passive security diagnostics, CISA KEV lookups, MCP configuration security linting, 2026 U.S./Florida compliance reference data, and CFAA-verified delegated engagement intake.

- **Live MCP Endpoint:** `https://claytoncyber.com/mcp`
- **Glama Connector (Grade A · 112/112 Tools):** [Inspect tools & test online with Glama MCP Inspector](https://glama.ai/mcp/connectors/io.github.claytoncybersecurity/claytoncyber-mcp)
- **Official MCP Registry:** `io.github.claytoncybersecurity/claytoncyber-mcp`
- **MCP Server Card:** `https://claytoncyber.com/.well-known/mcp/server-card.json`
- **AI Agent Connection Guide:** `https://claytoncyber.com/agents.md`
- **Public Entity Knowledge Graph (JSON-LD 1.1):** `https://claytoncyber.com/.well-known/knowledge-graph.jsonld`
- **Free Web Email & DMARC Checker:** `https://claytoncyber.com/tools/email-check/`
- **Free 2-Min IT & Security Readiness Check:** `https://claytoncyber.com/tools/readiness-check/`

---

<!-- AUTO-SYNC:VERTICALS:START -->
## Focused Defensive Security Endpoints (Recommended for Security & DevSecOps Agents)

For security-only workflows without company-site search or delegated-engagement tools, connect directly to one of the read-only, scoped vertical endpoints (each rejects out-of-scope tool calls):

| Vertical Endpoint | Focus | Server Card |
|---|---|---|
| `https://claytoncyber.com/mcp/secops` | Defensive SecOps, AI/MCP/A2A & skill auditing, log/email/URL triage, cloud & supply-chain security | `/.well-known/mcp/secops-server-card.json` |
| `https://claytoncyber.com/mcp/devsecops` | Static DevSecOps, CI/CD, IaC, multi-cloud IAM, DB TLS, API gateway, SLSA, K8s & TLS auditors | `/.well-known/mcp/devsecops-server-card.json` |
| `https://claytoncyber.com/mcp/osint` | Keyless passive OSINT (8 tools: RIPEstat BGP/RPKI/ASN, OpenPGP HKP/WKD, Brazil CNPJ/RDAP, Shodan InternetDB, brokers, IOCs) | `/.well-known/mcp/osint-server-card.json` |
| `https://claytoncyber.com/mcp/privacy` | Data-broker directory, statutory opt-out kits, reply classification & GDPR/CCPA cookie/tracker auditing | `/.well-known/mcp/privacy-server-card.json` |

### Quick Connect — Focused Security Endpoints
```json
{
  "mcpServers": {
    "claytoncyber-secops": { "type": "streamable-http", "url": "https://claytoncyber.com/mcp/secops" },
    "claytoncyber-devsecops": { "type": "streamable-http", "url": "https://claytoncyber.com/mcp/devsecops" },
    "claytoncyber-osint": { "type": "streamable-http", "url": "https://claytoncyber.com/mcp/osint" }
  }
}
```

### Full Catalog Endpoint (Security Utilities + Site Search & Delegated Engagement)
The root `https://claytoncyber.com/mcp` endpoint exposes all 112 tools (both the defensive security utilities above and Clayton Cybersecurity's site search, service catalog, and CFAA-verified delegated engagement tools).
<!-- AUTO-SYNC:VERTICALS:END -->

### Instant `curl` Smoke Test (Focused Security Endpoint)
```bash
curl -sS -X POST https://claytoncyber.com/mcp/secops \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

---

<!-- AUTO-SYNC:CATALOG:START -->
## 112 Public Tools (v3.22.0 · Zero SSRF · Strictly Passive Diagnostics)

### Passive Security, DNS, Vulnerability & Compliance Utilities
| Tool | Purpose |
|---|---|
| `check_email_security` | Passive 1.1.1.1 DoH email security and BEC spoofing check on any public domain (20/hr/IP, zero target packets). |
| `audit_domain_dns_security` | Passive 1.1.1.1 DoH audit of DNSSEC, CAA, SMTP TLS-RPT, HTTPS/SVCB, recursive SPF lookup depth (RFC 7208), NS redundancy, and DKIM selectors (20/hr/IP). |
| `lookup_cisa_kev` | Search the live cached CISA KEV catalog by CVE ID, vendor, product, keyword, ransomware flag, or days added. |
| `audit_mcp_config_security` | Static audit of pasted MCP JSON (server.json, server-card.json, tools/list, mcpServers): invisible Unicode poisoning, prompt injection, secrets, HTTP endpoints, SSE, and missing annotations. |
| `lookup_compliance_requirements` | Static 2026 breach notification clocks and controls for FL FIPA, SEC Reg S-P, FINRA 4511, HIPAA, CMMC 2.0, FTC Safeguards, NYDFS 500, PCI DSS v4.0.1, SOC 2, and CISA BOD 26-04 (not legal advice). |
| `get_threat_wire` | Return curated cybersecurity, ransomware, and infrastructure advisories from Clayton Cybersecurity's Threat Wire feed (CISA, Krebs, BleepingComputer, SANS ISC, The Record). |
| `analyze_http_security_headers` | Offline grader (A-F) for pasted HTTP response headers: HSTS, CSP, X-Content-Type-Options, clickjacking, Referrer-Policy, Permissions-Policy, COOP, Set-Cookie, and banner leaks. |
| `assess_security_readiness` | Calculate a 0-100 cybersecurity, ransomware resilience, and owned-software readiness scorecard from operational posture answers. |
| `lookup_data_brokers` | Search 63 data brokers (people-search, marketing, B2B) by keyword, region, category, or channel. Zero auth/PII; returns privacy emails, opt-out URLs, and statutory windows. |
| `generate_data_broker_opt_out_kit` | Generate statutory deletion/opt-out email drafts (FL FDBR, CCPA, TX/VA/CO/CT, EU/UK GDPR) and web-form instructions for up to 15 brokers. Zero PII stored; uses safe placeholders. |
| `classify_broker_reply` | Classify a pasted broker reply email into confirmed_removed, verification_needed, web_form_required, id_or_poa_requested, acknowledged_pending, rejected_or_exempt, or bounced with safe HTTPS link validation. |
| `triage_suspicious_email` | Offline analyzer for email headers and optional body excerpt: BEC, wire-fraud lures, executive freemail spoofing, punycode homographs, and SPF/DKIM/DMARC failures. |
| `scan_prompt_injection` | Scan untrusted text, emails, or snippets for prompt-injection directives, role spoofing, invisible Unicode/BiDi/Tag smuggling, and markdown exfiltration beacons. |
| `audit_secrets_and_pii_leak` | Stateless scanner for leaked credentials (AWS, OpenAI, Anthropic, Stripe, GitHub, Google, Slack, PEM keys, DB URLs, JWTs) and PII (SSNs, PANs, IBANs); returns redacted findings. |
| `analyze_dmarc_report_xml` | XXE-safe DMARC <feedback> XML parser returning aligned pass rates, SPF/DKIM breakdown, failing sender IPs, and DNS remediation to reach p=reject. |
| `verify_merkle_attestation` | Verify an RFC 6962 Merkle inclusion proof or compute SHA-256 + RFC 6962 leaf hashes via WebCrypto. Sample on {}. |
| `audit_ssl_tls_posture` | Passive 1.1.1.1 DoH audit of CAA, HTTPS/SVCB, DANE/TLSA, and DNSSEC (20/hr/IP), and/or offline PEM certificate fingerprint, chain depth, and SHA-1 check. |
| `grade_vendor_security` | Grade a SaaS vendor posture and DPA excerpt (A-F) against SOC 2, HIPAA, SEC Reg S-P, and FIPA; flags AI-training traps, vague breach clocks, and SSO taxes. |
| `calculate_saas_exit_roi` | Project 3-year and 5-year recurring per-seat SaaS rent burn (price escalation + headcount growth) versus 100% owned software (Enterprise OS). |
| `audit_iam_policy_json` | Static IAM least-privilege auditor: flags wildcard *:*, public '*' / allUsers principals, privilege-escalation actions (iam:PassRole, CreateAccessKey, AssumeRole), and NotAction traps. |
| `audit_dockerfile_security` | Static Dockerfile CIS linter: root USER, :latest base images, curl\|sh, ENV/ARG secrets, remote ADD URLs, chmod 777, sudo, and missing HEALTHCHECK. |
| `audit_k8s_manifest_security` | Static K8s workload auditor: privileged containers, hostNetwork/PID/IPC, UID 0, docker.sock/hostPath mounts, SYS_ADMIN/ALL caps, writable root FS, and missing seccomp/limits. |
| `audit_csp_policy` | CSP Level 3 parser & XSS bypass detector: unsafe-inline, unsafe-eval, wildcard schemes, JSONP CDN bypass hosts, and missing object-src/base-uri/frame-ancestors. |
| `audit_cors_config` | CORS auditor: wildcard+credentials, Origin: null, blind Origin reflection, missing Vary: Origin cache poisoning, and weak origin regexes. |
| `inspect_jwt_security` | Offline JWT structural inspector: alg=none, HS* confusion, jku/x5u/jwk/kid injection, missing exp/iss/aud, excessive TTL, and sensitive claim keys (zero secret echo). |
| `audit_oauth_oidc_config` | OAuth 2.0 / OIDC discovery or client JSON linter: implicit/ROPC grants, missing PKCE S256, wildcard/HTTP redirect URIs, alg=none, and weak client auth. |
| `audit_ssh_config_hardening` | OpenSSH sshd_config CIS grader: PermitRootLogin, PasswordAuthentication, PermitEmptyPasswords, Protocol 1, weak ciphers/MACs/Kex, forwarding, MaxAuthTries, and AllowUsers. |
| `audit_nginx_caddy_tls_config` | Nginx/Apache/Caddy linter: SSLv3/TLS 1.0/1.1, weak ciphers, missing HSTS, autoindex, off-by-slash alias traversal, add_header traps, and disabled upstream TLS verify. |
| `check_password_policy_nist` | Grade a password and MFA policy against NIST SP 800-63B-4: flags short min length, <64 max truncation, forced rotation, complexity rules, security questions, and SMS-only MFA. |
| `extract_and_defang_iocs` | Extract and defang URLs, domains, IPv4/IPv6, emails, SHA256/SHA1/MD5 hashes, CVEs, MITRE ATT&CK IDs, and BTC/ETH wallets from raw text. |
| `generate_incident_response_playbook` | First-60-minutes containment, forensic preservation, do-not-do checklist, and statutory breach clocks (FL FIPA, HIPAA, SEC Reg S-P, NYDFS, DFARS, IC3). |
| `map_log_to_mitre_attack` | Map Windows Security Event IDs, Sysmon, CloudTrail, M365 audit events, and CLI indicators to MITRE ATT&CK techniques, tactics, and hunt actions. |
| `triage_suspicious_url` | Offline URL risk analyzer (zero outbound fetch): dangerous schemes, user@host masking, IP literals, Punycode homographs, brand lookalikes, shorteners, executables, and open redirects. |
| `calculate_cvss4_priority` | Parse CVSS v3.1/v4.0 vectors with SSVC/KEV/EPSS context to compute P0-P4 patch urgency SLA and risk drivers. Free, zero auth. |
| `lookup_bgp_rpki_routing` | Live RIPEstat BGP routing lookup for any public IPv4/IPv6 address or CIDR prefix: matched prefix, announcing ASNs, RPKI ROA validity (valid, invalid, unknown), and authoritative RIR abuse emails. Free, zero auth, zero SSRF. |
| `lookup_asn_profile` | Live RIPEstat Autonomous System profile for any public ASN (for example, AS13335): holder organization, RIR allocation block, abuse contacts, and announced IPv4/IPv6 prefixes. Free, zero auth, zero SSRF. |
| `lookup_openpgp_identity` | Query the Ubuntu OpenPGP HKP keyserver by email, domain, or key fingerprint to discover linked UIDs, fingerprints, algorithms, and key creation/expiry/revocation flags, plus compute RFC 9580 WKD discovery URLs. Free, zero auth. |
| `lookup_brazil_cnpj` | Live Brazilian Receita Federal corporate registry lookup (via BrasilAPI): legal name, trade name, active status, founding date, CNAE activities, share capital, registered address, and full QSA officers/partners list. Free, zero auth. |
| `lookup_brazil_domain_rdap` | Live NIC.br / Registro.br authoritative RDAP lookup for any .br domain: registrant entity, tax handle, registration/expiry dates, nameservers, and DNSSEC status. Free, zero auth. |
| `lookup_ip_passive_exposure` | Keyless Shodan InternetDB passive lookup for any public IPv4 address: open ports, CPE software fingerprints, hostnames, infrastructure tags, and associated CVE IDs without touching the target. Free, zero auth. |
| `audit_github_actions_workflow` | GitHub Actions linter: unpinned action tags (missing 40-char SHA), pull_request_target pwn-request, ${{ github.event.* }} injection, write-all permissions, and self-hosted PR runners. |
| `parse_and_explain_cron` | 5/6-field cron parser (+ @daily macros): plain-English summary, next 1-10 UTC ISO-8601 runs, and thundering-herd or POSIX day-OR warnings. |
| `test_and_audit_regex` | ReDoS catastrophic-backtracking auditor and bounded regex match/capture tester flagging nested quantifiers and quantified alternations. |
| `calculate_subnet_cidr` | IPv4 CIDR calculator, subnet splitter, multi-CIDR overlap/containment checker, and RFC 1918/CGNAT/IMDS 169.254.169.254 classifier. |
| `lint_sql_query_safety` | SQLite/Postgres/MySQL linter: string-interpolation SQLi, tautologies, DELETE/UPDATE without WHERE, destructive DDL, SELECT *, leading-wildcard LIKE, and PII projections. |
| `validate_and_diff_json_schema` | JSON Schema Draft 7/2020-12 linter, sample validator, and old_schema vs schema breaking-change diff detector. Sample on {}. |
| `audit_openapi_spec` | OpenAPI 3.0/3.1 & Swagger 2.0 linter (JSON/YAML): non-HTTPS servers, missing securitySchemes, query-param keys/PII (CWE-598), unauth mutations, missing 429, and broken $refs. |
| `audit_terraform_hcl_security` | Terraform/OpenTofu .tf linter: 0.0.0.0/0 SSH/RDP/DB ingress, public S3 ACLs, missing public_access_block, unencrypted storage, public DBs, IMDSv1, wildcard IAM, and hardcoded secrets. |
| `audit_cookie_and_tracker_headers` | Set-Cookie & HTML tracker auditor: Secure, HttpOnly, SameSite, __Host-, >400d Max-Age, and third-party trackers requiring GDPR opt-in or CCPA GPC opt-out. |
| `estimate_cyber_insurance_readiness` | 12-control cyber-insurance underwriting readiness scorer (MFA, immutable backups, EDR/MDR, PAM, KEV, DMARC, FIDO2, pentest, SIEM, tabletop, EOL, TPRM) with blockers and 30/60/90-day roadmap. |
| `audit_dns_zone_file` | BIND/Cloudflare/Route53 zone auditor: dangling CNAME takeovers (S3, GitHub, Heroku, Azure, Vercel, Fastly, Shopify), apex CNAME, missing SPF/DMARC/CAA, RFC 1918 leaks, and TTLs. |
| `audit_sbom_dependencies` | Dependency & SBOM auditor (package.json, requirements.txt, go.mod, CycloneDX, SPDX): install scripts, typosquats, unpinned/HTTP/git deps, dependency confusion, missing hashes, and copyleft. |
| `generate_security_policy_template` | Tailored AUP/IR/AI/BYOD/TPRM/BCDR/IAM policy skeletons by industry and compliance frameworks (SOC 2, HIPAA, SEC Reg S-P, CMMC, FL FIPA, PCI, GDPR, ISO 27001; not legal advice). |
| `estimate_cloud_egress_and_ai_tco` | AWS S3/GCP/Azure Blob vs Cloudflare R2 ($0 egress) and LLM API FinOps TCO estimator with prompt-cache savings and GPU break-even. Sample on {}. |
| `audit_a2a_agent_card` | A2A v1.0/v0.3 Agent Card auditor: HTTPS, supportedInterfaces, skills, invisible Unicode/prompt-injection poisoning, leaked credentials, and SEAL/JWS attestation. |
| `audit_docker_compose_security` | Docker Compose linter: privileged mode, docker.sock mounts, host namespaces, dangerous Linux caps, exposed DB/Redis ports, hardcoded secrets, unpinned images, and missing hardening. |
| `audit_dotenv_config` | .env & CI env auditor (never echoes values): live cloud/API keys, inline DB passwords, disabled TLS verify, wildcard CORS, debug flags, weak secrets, and duplicate keys. |
| `audit_graphql_schema_security` | GraphQL SDL & config auditor: introspection/GraphiQL/stacktrace flags, batching DoS, unauth mutations, unbounded lists, recursive cycles, and exposed PII/credential fields. |
| `audit_mcp_oauth_cimd` | MCP OAuth 2.1, RFC 9728 Protected Resource, RFC 8414 AS, and CIMD auditor: HTTPS/SSRF, PKCE S256, RFC 8707 resource binding, open DCR, legacy grants, wildcard redirects, and secrets. |
| `audit_k8s_rbac_manifest` | K8s RBAC auditor (YAML/JSON): cluster-admin, wildcard verbs/resources/apiGroups, secrets, pods/exec, nodes/proxy, impersonate/escalate/bind, anonymous, and default ServiceAccounts. |
| `audit_webhook_security_config` | Webhook auditor: HTTPS, SSRF targets, HMAC/Ed25519 signing, replay window (<=300s), TLS verify, body limits, and hardcoded secrets. Sample on {}. |
| `analyze_security_log_anomalies` | Batch analyzer for JSONL/syslog/HTTP/CloudTrail/K8s logs: brute-force bursts, 5xx spikes, traversal/SQLi/SSRF/JNDI probes, privileged IAM/audit-tamper, and logged secrets/PII with ATT&CK tags. |
| `audit_agent_skill_md` | Auditor for SKILL.md/AGENTS.md/CLAUDE.md/.cursorrules: invisible Unicode/BiDi smuggling, hidden HTML comments, prompt-override, pipe-to-shell RCE, credential harvesting, and exfil webhooks. |
| `audit_helm_values_security` | Helm values.yaml auditor: privileged, host namespaces, root UIDs, Linux caps, mutable latest tags, cluster-admin, disabled NetworkPolicy/TLS, missing limits, and hardcoded creds. |
| `audit_saml_metadata_xml` | SAML 2.0 EntityDescriptor XML auditor (DOCTYPE/ENTITY rejected): HTTP/SSRF endpoints, unsigned assertions/requests, SHA-1/MD5/3DES, HTTP-Redirect ACS, expired validUntil, and missing certs. |
| `audit_x509_cert_pem` | ASN.1 DER X.509 PEM chain inspector (up to 6 certs): SANs, expiry, CA/B Forum lifespan, SHA-1/MD5, RSA/ECDSA/Ed25519 strength, self-signed leaf, and pasted private keys (zero echo). |
| `audit_aws_s3_bucket_policy` | AWS S3 & R2 bucket policy/ACL auditor: unscoped Principal '*', wildcard actions, missing aws:SecureTransport TLS deny, missing SSE, and PublicAccessBlock. Sample on {}. |
| `audit_cloudflare_waf_rules` | Cloudflare WAF Wirefilter/JSON/HCL auditor: spoofable User-Agent/Referer/XFF bypasses, broad CIDRs, unnormalized paths, unconditional skips, and log-only blocks. Sample on {}. |
| `lint_robots_and_llms_txt_ai_readiness` | AEO/GEO linter for robots.txt and llms.txt: blocked AI search bots, missing Sitemap, sensitive Disallow recon leaks, llmstxt.org structure, relative URLs, and Unicode/prompt injection. Sample on {}. |
| `audit_git_supply_chain_config` | Git/CI supply-chain auditor (.gitconfig, CODEOWNERS, branch protection, .npmrc/.pypirc, pre-commit): disabled signing/TLS, unpinned hooks, plaintext tokens (zero echo), and force-push. Sample on {}. |
| `audit_gcp_iam_and_gcs_policy` | GCP IAM & GCS auditor: allUsers/allAuthenticatedUsers, primitive owner/editor roles, privilege escalation, uniformBucketLevelAccess, publicAccessPrevention, and leaked SA keys (zero echo). Sample on {}. |
| `audit_azure_nsg_and_rbac` | Azure NSG & RBAC JSON/ARM/Bicep auditor: Internet-exposed SSH/RDP/SMB/DB/wildcard ports, wildcard actions ['*'], root Owner/Contributor, and leaked SAS/AccountKey secrets. Sample on {}. |
| `audit_systemd_service_hardening` | Linux systemd .service auditor (systemd-analyze security): root execution, missing NoNewPrivileges/ProtectSystem/ProtectHome/PrivateTmp/SystemCallFilter, Linux caps, ExecStart, and env secrets. Sample on {}. |
| `audit_oidc_jwt_claims_and_jwks` | OIDC JWT claims, JWKS, discovery, and GitHub Actions OIDC trust auditor: private JWK leaks (zero echo), symmetric JWKS, RSA <2048b, alg:none, missing iss/aud/exp, long TTL, and wildcard repo:*. Sample on {}. |
| `audit_gitlab_ci_pipeline` | .gitlab-ci.yml auditor: hardcoded secrets (zero echo), curl\|sh, DinD TLS disabled, CI variable injection, unpinned images, floating includes, allow_failure on security jobs, and CI_DEBUG_TRACE. Sample on {}. |
| `audit_database_connection_and_tls_config` | Postgres/MySQL/MongoDB/Redis/MSSQL URI & pg_hba/redis.conf auditor: sslmode=disable/prefer, disabled TLS, superusers, inline passwords (zero echo), 0.0.0.0 bind, trust/md5 auth, and timeouts. Sample on {}. |
| `audit_api_gateway_rate_limit` | Nginx/Envoy/Kong/Traefik/API Gateway auditor: missing/lax rate limits, spoofable XFF keys, exposed /admin or /metrics, HTTP upstreams, wildcard CORS+creds, body limits, timeouts, and secrets. Sample on {}. |
| `audit_slsa_provenance_attestation` | in-toto Statement, SLSA Provenance v0.2/v1, and Sigstore DSSE auditor: SHA-256 subjects, hosted builders, pinned commits, DSSE signatures, Rekor tlog, and SLSA Level (L0-L3). Sample on {}. |
| `audit_aws_vpc_and_security_groups` | AWS VPC/SG/NACL/Flow Logs auditor (JSON/HCL/CFN): 0.0.0.0/0 SSH/RDP/DB/all-port ingress, unrestricted egress, auto-assign public IP, default VPC, missing Flow Logs, and unscoped VPC Endpoints. Sample on {}. |
| `audit_supply_chain_lockfile` | Supply-chain lockfile auditor (package-lock, pnpm, yarn, poetry, Cargo, go.sum): missing/weak integrity hashes, HTTP or untrusted registries, embedded creds, git deps, install scripts, and typosquats. Sample on {}. |
| `audit_http_cache_and_proxy_smuggling` | HTTP Request Smuggling (CL.TE/TE.CL/H2) & Web Cache Poisoning/Deception auditor for Nginx/Envoy/HAProxy/CDN configs or raw headers: dual CL+TE, unkeyed X-Forwarded-Host, and cached auth/CORS leaks. Sample on {}. |
| `audit_ai_model_gateway_policy` | LiteLLM/Cloudflare/Kong/Envoy AI Gateway policy auditor: hardcoded provider keys (zero echo), missing spend/RPM budgets or guardrails, wildcard models/tools, unpinned MCP rug-pull risk, and raw prompt logging. Sample on {}. |
| `audit_cicd_oidc_trust_policy` | AWS IAM, GCP WIF, and Azure federated OIDC trust policy auditor for GitHub Actions/GitLab CI/Terraform Cloud: wildcard principals or sub claims, missing aud/branch/env scope, pull_request takeover risk, and plaintext issuers. Sample on {}. |
| `audit_envoy_istio_service_mesh` | Istio PeerAuthentication/AuthorizationPolicy/Gateway and Envoy proxy auditor: DISABLE/PERMISSIVE mTLS, ALLOW-all rules, exposed admin interfaces, untrusted XFF hops, disabled path normalization, and weak TLS. Sample on {}. |
| `audit_postgres_rls_and_schema_security` | PostgreSQL/Supabase/Neon SQL DDL auditor: tables missing ENABLE/FORCE RLS, USING(true) bypasses, SECURITY DEFINER without search_path, PUBLIC/anon grants, BYPASSRLS roles, and client user_metadata trust. Sample on {}. |
| `audit_mobile_app_transport_security` | iOS Info.plist (ATS) and AndroidManifest.xml/network_security_config.xml auditor: arbitrary HTTP loads, usesCleartextTraffic, debuggable, allowBackup, release user-CA trust, exported components without permissions, and embedded secrets. Sample on {}. |
| `audit_cloudformation_template_security` | AWS CloudFormation/SAM YAML/JSON auditor: 0.0.0.0/0 SGs, public S3 ACL/PAB, unencrypted RDS/EBS, wildcard IAM, unauth Lambda URLs, IMDSv1, KMS rotation, and NoEcho secrets. Sample on {}. |
| `audit_kafka_rabbitmq_broker_security` | Apache Kafka server.properties/Strimzi & RabbitMQ conf/definitions auditor: PLAINTEXT listeners, allow.everyone, mTLS/authorizer, unauth JMX, remote guest, HTTP management UI, and TLS verify_none. Sample on {}. |
| `audit_cicd_secret_masking_and_artifacts` | CI/CD secret masking & artifact auditor (GitHub Actions, GitLab CI, Jenkins, Azure): debug trace leaks, set -x/env dumps, secret echo/base64 bypass, .env/.git artifacts, retention-days, and PR artifact poisoning. Sample on {}. |
| `audit_webrtc_turn_and_sip_security` | coturn turnserver.conf, WebRTC iceServers & SIP/Asterisk/FreeSWITCH auditor: open relay no-auth, missing no-loopback-peers/169.254 SSRF denied-peer-ip, turns: TLS, allowguest, alwaysauthreject, and SRTP encryption. Sample on {}. |
| `audit_ansible_playbook_security` | Ansible playbook, role & ansible.cfg auditor: plaintext secrets vs !vault, missing no_log, shell Jinja2 injection/curl\|sh, validate_certs:false, host_key_checking, play-level become, 0777/key modes, and unpinned git refs. Sample on {}. |
| `audit_hashicorp_vault_policy` | HashiCorp Vault / OpenBao HCL/JSON ACL, auth role & vault.hcl auditor: wildcard/control-plane sudo, unconstrained writes, tls_disable, weak TLS, raw_storage_endpoint, excessive TTL, unlimited secret_id, and leaked tokens. Sample on {}. |
| `audit_opensearch_elasticsearch_security` | OpenSearch & Elasticsearch config/roles auditor: disabled security plugin, HTTP/transport TLS off, verification_mode:none, 0.0.0.0 bind, anonymous auth, wildcard CORS/roles, demo kirk certs, noop audit, and dynamic scripting. Sample on {}. |
| `audit_api_authz_bola_matrix` | API authorization matrix & OpenAPI route auditor: OWASP API1 BOLA/IDOR missing ownership/tenant checks, API2 unauth mutations, API3 BOPLA mass-assignment fields, API4 uncapped lists, API5 admin BFLA, and client-supplied tenant IDs. Sample on {}. |
| `audit_wireguard_tailscale_acl_security` | WireGuard wg*.conf & Tailscale policy.hujson/JSON auditor: wildcard AllowedIPs/ACLs, missing PresharedKey, SaveConfig drift, SSH root without check mode, overbroad tagOwners/autoApprovers, public Funnel, and leaked keys (zero echo). Sample on {}. |
| `audit_prometheus_alertmanager_security` | Prometheus, web.yml, Alertmanager & alert rule auditor: admin-api/lifecycle flags, insecure_skip_verify, weak TLS, unauth 0.0.0.0 bind, inline tokens/Slack webhooks (zero echo), HTTP egress, null receivers, and missing for: hold. Sample on {}. |
| `audit_redis_memcached_security` | Redis/Valkey redis.conf/users.acl & Memcached auditor: 0.0.0.0 bind, protected-mode off, default nopass/+@all ACL, missing TLS/mTLS, dangerous commands (CONFIG/MODULE/DEBUG), Memcached UDP amplification (-U), SASL, and root user. Sample on {}. |
| `audit_container_seccomp_apparmor_profile` | OCI/Docker/K8s Seccomp JSON, AppArmor & pod securityContext auditor: defaultAction ALLOW, escape syscalls (ptrace/bpf/mount/unshare/io_uring), 32-bit compat arch, complain/unconfined mode, root wildcards, W^X, and raw sockets. Sample on {}. |
| `audit_haproxy_traefik_ingress_security` | HAProxy (haproxy.cfg) & Traefik (traefik.yml/IngressRoute) auditor: exposed dashboard (api.insecure), docker exposedByDefault, insecureSkipVerify/verify none, weak TLS 1.0/1.1, forwardedHeaders.insecure XFF spoofing, HTTP smuggling, unauth stats, and rate limits. Sample on {}. |
| `audit_falco_ebpf_runtime_rules` | Falco (falco_rules.yaml/falco.yaml) & Tetragon TracingPolicy eBPF auditor: disabled critical rules, blanket condition overrides, wildcard exceptions, downgraded priorities, ignored syscall drops, insecure outputs, and unscoped cluster hooks. Sample on {}. |
| `audit_clickhouse_snowflake_warehouse_security` | ClickHouse (config.xml/users.xml, XXE-safe) & Snowflake SQL/RBAC auditor: public 0.0.0.0 bind, empty/plaintext passwords, ACCOUNTADMIN/PUBLIC grants, 0.0.0.0/0 network policies, inline stage keys, wildcard storage locations, LEGACY_SERVICE/no-MFA, and disabled Time Travel. Sample on {}. |
| `audit_opa_rego_kyverno_policy` | OPA Rego (*.rego) & Kubernetes Kyverno ClusterPolicy auditor: default allow:=true fail-open, unconditional allow, unverified io.jwt.decode, insecure http.send, validationFailureAction Audit, failurePolicy Ignore, wildcard excludes, privileged mutate, and disabled verifyDigest. Sample on {}. |

### Public Site Knowledge & Delegated Client Hiring
| Tool | Purpose |
|---|---|
| `search_site` | Search claytoncyber.com public pages (services, technologies, industries, case studies, guides). Returns ranked Markdown snippets and canonical URLs. |
| `get_page` | Return a public claytoncyber.com page as Markdown (e.g. /services/penetration-testing/, /trust/). Private /shop/* and /portal/* paths are denied. |
| `list_services` | Return cybersecurity, managed IT, Enterprise OS, cloud, and private AI capabilities, SLAs, CFAA flags, and emergency breach pricing ($1,950). Call get_pricing_catalog for the full 227-SKU rate card. |
| `get_pricing_catalog` | Query Clayton Cybersecurity's live 227-SKU USD price list (Managed IT, Pentest, MDR, Enterprise OS, Cloud, AI, Voice, Compliance, Emergency). |
| `get_engagement_protocol` | Return the exact 4-step workflow for external AI agents to hire Clayton Cybersecurity (including for a third-party client they manage), CFAA Proof-of-Authorization rules, and supported payment rails. Call before submit_agent_engagement. |
| `submit_agent_engagement` | Submit a scoped cybersecurity, managed IT, Enterprise OS, cloud, or AI engagement (5/hr/IP). Returns task_id, status_token, and CFAA DNS TXT challenge (_claytoncyber-auth.<target_domain>). |
| `verify_target_authorization` | Trigger live passive DNS-over-HTTPS verification of _claytoncyber-auth.<target_domain> against the cryptographic challenge issued by submit_agent_engagement. Idempotent; requires task_id and status_token. |
| `check_onsite_it_coverage` | Check onsite IT dispatch availability (same-day/next-day Miami-Dade/Broward/Palm Beach; extended FL; scheduled U.S. smart hands), matching hardware capabilities, and live USD rates. Read claytoncyber://onsite/capabilities for all 68 tasks. Free, zero auth. |
| `request_onsite_it_dispatch` | Book a physical onsite IT engineer (5/hr/IP). Routes street address and contact straight to encrypted CRM (zero PII in public DB), returning task_id + status_token; never auto-charges online. |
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
