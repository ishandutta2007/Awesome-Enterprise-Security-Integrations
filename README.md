<div align="center">
  <img src="./assets/banner.svg" alt="Awesome Enterprise Security Integrations Banner" width="100%" />
  <br /><br />
  <p>
    <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
    <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
    <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Security-Integrations/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
    <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
  </p>
</div>

# 🛡️ Awesome Enterprise Security Integrations

**A curated list of top SaaS/commercial platforms and open-source GitHub projects for Enterprise Security Integrations, SOAR (Security Orchestration, Automation, and Response), SIEM/XDR telemetry pipelines, Identity & SCIM/OIDC provisioning, and Policy-as-Code.**

*Last updated: December 2026*

This repository tracks notable **SaaS/commercial platforms** (with verified starting prices, free-tier/trial limits, and company revenue/valuation) and **open-source projects** (sorted by GitHub_Stars) for **Enterprise Security Integrations**. These integration hubs, SOAR engines, security data pipelines, and identity connectors unite disparate firewalls, EDRs, cloud accounts, identity providers, and SIEMs—automating alert enrichment, incident containment, SCIM user deprovisioning, Security-as-Code deployments, and cross-tool telemetry routing.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global Enterprise Security Integrations, SOAR, and SecOps Automation market is estimated at **$1.8B–$2.5B+ in 2026** (expanding at ~14–16% CAGR), driven by cloud-native SIEM/XDR adoption, AI-assisted alert triage, and automated identity/SCIM governance.
- **Market Structure:** The sector is **moderately fragmented** rather than winner-take-all—large platform incumbents (Cisco/Splunk, Datadog, Salesforce/MuleSoft, Cloudflare, Okta) dominate enterprise suites, while specialized iPaaS/automation vendors (Workato, Boomi, Tray.ai, Zapier) and fast-growing open-source engines (n8n, Wazuh, Shuffle, Tracecat) capture significant mindshare among platform and SecOps teams.

---

## 🏢 SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Splunk SOAR & Enterprise Security](https://splunk.com)** | Industry-benchmark enterprise SIEM and Security Orchestration, Automation, and Response (SOAR) platform integrating hundreds of security tools into automated playbook actions. | Commercial SOAR & ES tiers are quote-based (licensed by ingest GB/day or Splunk Virtual Compute units on top of base Splunk). | **Free Community Edition** (on-prem): capped at **100 licensed actions/day**, 1 tenant, and 5 open/new cases. **Free Trials:** 14-day Cloud trial; 60-day Enterprise download trial. | **~$63.33B** FY26 revenue / **~$430B** market cap (Parent: Cisco) |
| **[Cloudflare Enterprise Integrations (Logpush, SIEM & Zero Trust)](https://cloudflare.com)** | Edge security integration suite streaming real-time WAF, DDoS, DNS, and Zero Trust gateway telemetry into SIEM/SOAR tools alongside automated CrowdStrike, SentinelOne, and Okta posture checks. | Zero Trust Pay-as-you-go starts at **$7/user/month**; Logpush starts at **$0.03/GB** (internal) or **$0.10/GB** (external) after free allowance. | **Free Forever:** Zero Trust up to **50 users** (3 network locations, 24h log retention); Logpush includes **25 GB/month** free internal & external exports + **1 GB/month** transformations. | **~$2.7B+** TTM revenue / **~$143B** market cap |
| **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)** | Enterprise API-led connectivity and security gateway enforcing OAuth2/OIDC policies, mTLS, threat protection, and unified integration across legacy and cloud security systems. | Starts at **$2,000/month** ($24,000/year) for Mule Credits; annual pre-commitments start at **$50,000/year**. | **30-day free trial** with full Anypoint Platform portfolio access (no credit card required). | **~$45B–$46B** TTM revenue / **~$124B** market cap (Parent: Salesforce) |
| **[Datadog Cloud SIEM & Workflow Automation](https://datadoghq.com)** | Cloud-native observability and security platform correlating logs, traces, and cloud posture signals with automated incident-response playbooks and 800+ integrations. | Cloud SIEM starts at **$5.00/GB** (or per 1M security events analyzed, annual) + **$0.10/GB** log ingestion; Workflow Automation is billed per run (free when triggered by CSM Pro/Enterprise). | **14-day free trial** across paid security modules. **Free Forever Plan:** up to **5 hosts**, **1-day** metric retention, **no security features**. | **~$4.28B** TTM revenue / **~$65B–$72B** market cap |
| **[Okta Workflows & Identity Integration Network](https://okta.com)** | No-code identity-centric security automation platform triggering real-time account suspension, session revocation, and device quarantine from EDR and SIEM risk signals. | Workforce Identity Starter begins at **$6/user/month** (billed annually, **$1,500/year** minimum contract). | **30-day free trial** capped at **5 active flows** and **2M total step executions** (Starter tier caps at 5 flows / 50M steps/month). | **~$3.17B** TTM revenue / **~$35B** market cap |
| **[HashiCorp Terraform & HCP Terraform](https://terraform.io)** | Industry-standard Infrastructure-as-Code platform codifying and integrating AWS/Azure/GCP security groups, IAM roles, Cloudflare WAF rules, and Okta policies with Sentinel guardrails. | Essentials starts at **$0.10/managed resource/month**; Standard at **$0.47/resource/month**; Premium at **$0.99/resource/month** (new sign-ups get ~$500 trial credit). | **Free Forever:** up to **500 managed resources**, unlimited users, **1 concurrent run**, includes state management & Sentinel/OPA policy checks. | **$6.4B** acquisition valuation by IBM (~$583M pre-acquisition revenue) |
| **[Workato (Security & IT Automation)](https://workato.com)** | Enterprise iPaaS offering pre-built SecOps recipes uniting Okta, CrowdStrike, Splunk, Jira, and Slack for automated user deprovisioning, phishing triage, and compliance approvals. | Pro plan starts at **$75/month** (up to 3 users); Enterprise contracts typically start at **$10,000–$60,000+/year**. | **Free Forever:** $0 plan with a **one-time grant of 50,000 credits** to build and test recipes. | **~$150M** est. ARR / **$5.7B** valuation |
| **[Zapier Enterprise](https://zapier.com)** | No-code workflow automation platform connecting 7,000+ cloud apps with SOC 2 Type II compliance, SAML SSO, admin permissions, and automated security alert routing. | Professional starts at **$19.99/month** (750 tasks); Team at **$69/month** (2,000 tasks, 25 users); Enterprise is custom-quoted. | **Free Forever:** **100 tasks/month**, restricted to **2-step Zaps** (1 trigger + 1 action) and **15-minute** polling intervals. | **~$310M+** est. ARR / **$5B** valuation |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native iPaaS uniting low-code integration flows, API security gateways, master identity synchronization, and hybrid runtime Atoms for regulated enterprises. | Pay-As-You-Go starts at **$99/month** + **$0.05 per Boomi Message**; SMB/Enterprise annual subscriptions average **$50,000+/year**. | **30-day free trial** with test-mode payload caps (**100 documents / 10 MB per run**); production deployment/scheduling locked. | **~$1B** ARR / **$4B** acquisition valuation |
| **[Tray.ai (formerly Tray.io)](https://tray.ai)** | Composable AI and iPaaS automation platform empowering security teams to orchestrate complex multi-step API workflows across SIEM alerts, vulnerability scanners, and ticketing tools. | Self-serve entry starts at **$50/month**; Pro starts at **$500/month** (7-day log retention); Team starts at **$2,000/month** (30-day retention). | **Free Forever:** $0 plan with a **$100 one-time starter credit** and unlimited seats (metered by tasks). | **~$30M–$70M+** est. revenue / **~$600M** valuation |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars_Count (descending).*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** <a href="https://github.com/n8n-io/n8n/stargazers"><img src="https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white" alt="n8n stars"/></a>  
  Self-hostable workflow automation and iPaaS engine uniting 400+ SaaS/API connectors, webhook triggers, custom Python/JS steps, and AI agents—widely adopted for custom SecOps and IAM automations.

- **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** <a href="https://github.com/keycloak/keycloak/stargazers"><img src="https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white" alt="Keycloak stars"/></a>  
  Open-source Identity and Access Management (IAM) solution providing SSO, OIDC, SAML 2.0, LDAP/AD federation, and fine-grained authorization for modern enterprise applications.

- **[Infisical (`Infisical/infisical`)](https://github.com/Infisical/infisical/stargazers"><img src="https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white" alt="Infisical stars"/></a>  
  Open-source secrets management platform integrating dynamic credentials, PKI certificates, and `.env` synchronization across Kubernetes, CI/CD runners, and security automation tools.

- **[OpenTofu (`opentofu/opentofu`)](https://github.com/opentofu/opentofu/stargazers"><img src="https://img.shields.io/github/stars/opentofu/opentofu?style=social&color=white" alt="OpenTofu stars"/></a>  
  Linux Foundation open-source Infrastructure-as-Code engine managing Cloudflare WAF rules, AWS/GCP/Azure IAM policies, Keycloak realms, and zero-trust networks declaratively with state encryption.

- **[Authentik (`goauthentik/authentik`)](https://github.com/goauthentik/authentik/stargazers"><img src="https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white" alt="Authentik stars"/></a>  
  Flexible open-source Identity Provider (IdP) supporting OAuth2, SAML, LDAP, SCIM provisioning, and programmable authentication flows for self-hosted and hybrid enterprises.

- **[Activepieces (`activepieces/activepieces`)](https://github.com/activepieces/activepieces/stargazers"><img src="https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white" alt="Activepieces stars"/></a>  
  Modern, TypeScript-first open-source Workato and Zapier alternative offering extensible npm-based connectors, human-in-the-loop Slack/Teams approvals, and self-hosted Docker deployment.

- **[Vector (`vectordotdev/vector`)](https://github.com/vectordotdev/vector/stargazers"><img src="https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white" alt="Vector stars"/></a>  
  Ultra-fast open-source security telemetry pipeline written in Rust (Cribl Stream alternative) for collecting, parsing, PII-scrubbing, and routing SIEM/WAF logs across destinations.

- **[Wazuh (`wazuh/wazuh`)](https://github.com/wazuh/wazuh/stargazers"><img src="https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white" alt="Wazuh stars"/></a>  
  Comprehensive open-source XDR and SIEM platform integrating endpoint agents, cloud APIs (AWS, Azure, GCP, M365, GitHub), vulnerability feeds, and automated active-response scripts.

- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com/crowdsecurity/crowdsec/stargazers"><img src="https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white" alt="CrowdSec stars"/></a>  
  Collaborative open-source IPS/IDS and threat-intelligence engine analyzing logs and automatically enforcing firewall, Cloudflare, and reverse-proxy bouncers against malicious IPs.

- **[Open Policy Agent (`open-policy-agent/opa`)](https://github.com/open-policy-agent/opa/stargazers"><img src="https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white" alt="OPA stars"/></a>  
  CNCF graduated declarative policy-as-code engine unifying security authorization across API gateways, Kubernetes clusters, Terraform/OpenTofu plans, and microservices.

- **[OpenBao (`openbao/openbao`)](https://github.com/openbao/openbao/stargazers"><img src="https://img.shields.io/github/stars/openbao/openbao?style=social&color=white" alt="OpenBao stars"/></a>  
  Linux Foundation open-source secrets management and encryption engine (Vault fork) providing dynamic secrets, PKI, and identity-based access control.

- **[Falco (`falcosecurity/falco`)](https://github.com/falcosecurity/falco/stargazers"><img src="https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white" alt="Falco stars"/></a>  
  CNCF graduated cloud-native runtime security engine detecting anomalous syscalls, container escapes, and Kubernetes audit events for real-time SIEM/SOAR alerting.

- **[Kyverno (`kyverno/kyverno`)](https://github.com/kyverno/kyverno/stargazers"><img src="https://img.shields.io/github/stars/kyverno/kyverno?style=social&color=white" alt="Kyverno stars"/></a>  
  Kubernetes-native policy-as-code engine validating, mutating, and generating security configurations and image-signature checks without requiring a separate policy language.

- **[Fluent Bit (`fluent/fluent-bit`)](https://github.com/fluent/fluent-bit/stargazers"><img src="https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white" alt="Fluent Bit stars"/></a>  
  Lightweight, high-performance C-based log and metrics processor forwarding edge, container, and firewall telemetry to SIEMs and cloud data lakes.

- **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe/stargazers"><img src="https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white" alt="Steampipe stars"/></a>  
  Developer-friendly open-source SQL security posture engine unifying live asset inventory and configuration telemetry from 140+ cloud, SaaS, and identity APIs.

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com/cloudquery/cloudquery/stargazers"><img src="https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white" alt="CloudQuery stars"/></a>  
  High-performance open-source ELT framework syncing cloud, SaaS, and security posture data into PostgreSQL, Snowflake, BigQuery, and S3.

- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com/Velocidex/velociraptor/stargazers"><img src="https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white" alt="Velociraptor stars"/></a>  
  Advanced open-source DFIR and EDR platform exposing programmable VQL APIs for automated remote host quarantine, forensic artifact collection, and SOAR playbook execution.

- **[Tracecat (`TracecatHQ/tracecat`)](https://github.com/TracecatHQ/tracecat/stargazers"><img src="https://img.shields.io/github/stars/TracecatHQ/tracecat?style=social&color=white" alt="Tracecat stars"/></a>  
  Modern, developer-friendly open-source AI-assisted security automation and SOAR platform (Tines alternative) built with Python and React for alert enrichment, phishing triage, and case workflows.

- **[Shuffle (`Shuffle/Shuffle`)](https://github.com/Shuffle/Shuffle/stargazers"><img src="https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white" alt="Shuffle stars"/></a>  
  Flagship open-source Security Orchestration, Automation, and Response (SOAR) platform featuring an OpenAPI-driven app ecosystem that connects SIEMs, EDRs, firewalls, threat intel, and Slack/Jira into visual playbooks.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update SaaS platforms or open-source security integration projects. Keep descriptions factual, include official links, and verify pricing/star metrics.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Security-Integrations&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Security-Integrations&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Security Integrations**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your SecOps, DevSecOps, and platform engineering teams

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

Pricing, free-tier limits, and company revenue/valuation figures are compiled from publicly available sources as of December 2026 and are subject to change. Always verify current terms directly with the respective vendor.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Enterprise-Security-Integrations&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Enterprise-Security-Integrations_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Enterprise-Security-Integrations_growth.svg">
  </picture>
</a>
