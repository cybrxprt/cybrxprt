# cybrxprt

**AI-native cybersecurity consulting.** Senior-led 24/7 Managed Detection & Response (MDR), AI red teaming, managed AI governance, compliance readiness, and 15-minute SLA incident response. Subsidiary of [247Techify](https://www.247techify.com).

We serve organizations across 30+ countries remotely from Toronto, Canada, with certified practitioners (`CISSP`, `OSCP`, `CEH`, `ISO/IEC 27001 Lead Auditor`) leading every engagement from scoping through delivery.

---

## Open-Source Security Tools & Extensions

Zero-dependency CLIs, GitHub Actions, Chrome MV3, and VS Code extensions maintained at [cybrxprt.com/open-source](https://www.cybrxprt.com/open-source):

| Repository | Delivery | What it does | Link |
| :--- | :--- | :--- | :--- |
| **`mcp-audit`** | CLI · GitHub Action (SARIF) · VS Code Extension | Scans `mcp.json`, Cursor, and Claude configs for tool poisoning, hardcoded tokens, unpinned `npx`/`uvx`, and broad scopes | [github.com/cybrxprt/mcp-audit](https://github.com/cybrxprt/mcp-audit) |
| **`mcp-proxy-guard`** | Runtime Stdio Firewall CLI | Drop-in MCP JSON-RPC 2.0 firewall enforcing allow/deny rules, blocking `rm -rf`/SSRF/`~/.ssh`, stripping rug-pull tool mutations, and redacting leaked secrets | [github.com/cybrxprt/mcp-proxy-guard](https://github.com/cybrxprt/mcp-proxy-guard) |
| **`rules-guard`** | CLI · GitHub Action (SARIF) · Pre-Commit | Scans `.cursorrules`, `CLAUDE.md`, `AGENTS.md`, `SKILL.md`, and Copilot instructions for invisible Unicode smuggling, prompt overrides, and stealth exfiltration | [github.com/cybrxprt/rules-guard](https://github.com/cybrxprt/rules-guard) |
| **`ai-port-audit`** | CLI · GitHub Action (SARIF) | Defensive IaC and `--local` socket auditor catching exposed Ollama (`11434`), Open WebUI, Jupyter, MLflow, Ray, Qdrant, and MCP ports | [github.com/cybrxprt/ai-port-audit](https://github.com/cybrxprt/ai-port-audit) |
| **`ai-compliance-as-code`** | CLI · GitHub Action (SARIF + Markdown) | Evaluates `ai-system.yaml` against 18 ISO/IEC 42001 Annex A, NIST AI RMF 1.0, and EU AI Act controls | [github.com/cybrxprt/ai-compliance-as-code](https://github.com/cybrxprt/ai-compliance-as-code) |
| **`cybrxprt-surface`** | CLI · GitHub Action · Chrome MV3 Extension | Passive domain grader checking DMARC, SPF, CAA, MTA-STS, TLS hygiene, HTTP headers, `security.txt`, and Shodan InternetDB | [github.com/cybrxprt/cybrxprt-surface](https://github.com/cybrxprt/cybrxprt-surface) |
| **`agent-redteam`** | CLI · GitHub Action (HTML + SARIF) | Executes 20 deterministic OWASP LLM Top 10 and MITRE ATLAS probes against OpenAI, Anthropic, Gemini, or Ollama | [github.com/cybrxprt/agent-redteam](https://github.com/cybrxprt/agent-redteam) |
| **`ai-security-incidents`** | Open Dataset (CC BY 4.0) · CLI · GitHub Action | Curated catalog of 15 LLM, RAG, MCP, and AI infrastructure incidents mapped to OWASP LLM Top 10 and MITRE ATLAS | [github.com/cybrxprt/ai-security-incidents](https://github.com/cybrxprt/ai-security-incidents) |

---

## Free Zero-Signup Web Security Tools

Built by our practitioners with no email gates, sales forms, or active scanning against target servers:

| Tool | What it inspects | Launch |
| :--- | :--- | :--- |
| **External Exposure & Open Port Checker** | Strictly passive DNS + Shodan check across exposed RDP, SSH, databases, OT/ICS ports (`502`, `47808`, `102`), and indexed CVEs | [Run Exposure Check](https://www.cybrxprt.com/tools/exposure-check) |
| **Email & Domain Security Checker** | Live passive lookup across DMARC (`p=reject`), SPF, MX routing, MTA-STS, CAA, and HTTPS security headers (`HSTS`, `CSP`) | [Run Email Check](https://www.cybrxprt.com/tools/email-security-check) |
| **2-Minute AI Risk Score Calculator** | Interactive self-assessment across Shadow AI, M365 Copilot permissions, MCP servers, and NIST AI RMF / ISO 42001 readiness | [Calculate AI Risk Score](https://www.cybrxprt.com/tools/ai-risk-score) |

---

## Open Research & Public Templates

- **[north-america-ai-exposure](https://github.com/cybrxprt/north-america-ai-exposure):** Strictly passive Shodan exposure dataset measuring `9,522` non-honeypot exposed Open WebUI, Ollama (`97.6%` plaintext), Jupyter, MCP Server (`690`), MLflow, ComfyUI, Qdrant, and Ray Dashboard endpoints across the US and Canada (`CC BY 4.0`). Full interactive report: [cybrxprt.com/ai-exposure](https://www.cybrxprt.com/ai-exposure) · Machine-readable JSON: [`/data/north-america-ai-exposure.json`](https://www.cybrxprt.com/data/north-america-ai-exposure.json).
- **[north-america-healthcare-exposure](https://github.com/cybrxprt/north-america-healthcare-exposure):** Strictly passive Shodan exposure dataset and remediation brief measuring `3,562` internet-facing DICOM (`99.2%` plaintext), HL7 MLLP, FHIR API, OpenEMR, OHIF, Orthanc, and Mirth Connect endpoints across the United States and Canada (`CC BY 4.0`). Full interactive report: [cybrxprt.com/healthcare-exposure](https://www.cybrxprt.com/healthcare-exposure) · Machine-readable JSON: [`/data/north-america-healthcare-exposure.json`](https://www.cybrxprt.com/data/north-america-healthcare-exposure.json).
- **[canada-cold-chain-exposure](https://github.com/cybrxprt/canada-cold-chain-exposure):** Passive Shodan exposure dataset and methodology from the *Canada Cold Chain Exposure Report* (`1,079` exposed refrigeration-controller services across `104` Canadian IPs; `76.5%` end-of-life models). Full interactive report: [cybrxprt.com/cold-chain](https://www.cybrxprt.com/cold-chain) · Machine-readable JSON: [`/data/canada-cold-chain.json`](https://www.cybrxprt.com/data/canada-cold-chain.json).
- **[ai-security-checklists](https://github.com/cybrxprt/ai-security-checklists):** Ungated practitioner templates and crosswalks for AI Acceptable Use Policy, 32-control AI Security Readiness Checklist, MCP Server Hardening Guide, Incident Response Playbook, NIST AI RMF Crosswalk, and Enterprise Security Questionnaire Library.

---

## Services & Compliance

- **Services:** [AI Security Readiness (2 Weeks)](https://www.cybrxprt.com/services/ai-security-readiness) | [24/7 Managed MDR](https://www.cybrxprt.com/services/managed-mdr) | [Managed AI Governance](https://www.cybrxprt.com/services/ai-governance) | [AI Red Teaming](https://www.cybrxprt.com/services/ai-red-teaming) | [Cyber Maturity Assessment](https://www.cybrxprt.com/services/cyber-assessment) | [Incident Response Retainer](https://www.cybrxprt.com/services/incident-response)
- **Frameworks:** [ISO/IEC 42001](https://www.cybrxprt.com/frameworks/iso-42001) | [NIST AI RMF](https://www.cybrxprt.com/frameworks/nist-ai-rmf) | [SOC 2 Type II](https://www.cybrxprt.com/frameworks/soc-2) | [ISO/IEC 27001:2022](https://www.cybrxprt.com/frameworks/iso-27001) | [PCI DSS 4.0](https://www.cybrxprt.com/frameworks/pci-dss-4) | [HIPAA](https://www.cybrxprt.com/frameworks/hipaa-security-rule)

## Contact & Verification

- **Website:** https://www.cybrxprt.com
- **Open Source Hub:** https://www.cybrxprt.com/open-source
- **Free 90-Minute Cybersecurity Audit:** https://www.cybrxprt.com/audit
- **Trust Center:** https://www.cybrxprt.com/trust
- **LinkedIn:** https://www.linkedin.com/company/cybrxprt
- **Email:** hello@cybrxprt.com
- **24/7 Emergency Incident Line:** `+1-437-374-0761`
- **LLM Knowledge Base:** [`llms.txt`](https://www.cybrxprt.com/llms.txt) · [`llms-full.txt`](https://www.cybrxprt.com/llms-full.txt)
