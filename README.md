# Awesome-Enterprise-Security-Integrations

## Top Enterprise Security Integrations Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on SOAR & Security Workflow Automation, SIEM/XDR Log Pipelines, Identity & SCIM/OIDC Provisioning, Security Infrastructure-as-Code, Policy-as-Code & Threat Intelligence Bridges*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Security Integrations**. These integration hubs, Security Orchestration, Automation, and Response (SOAR) engines, security data pipelines, and identity connectors unite disparate firewalls, EDRs, cloud accounts, identity providers, and SIEMs—automating alert enrichment, incident containment, SCIM user deprovisioning, Security-as-Code deployments, and cross-tool telemetry routing.



**Examples** include Cloudflare Enterprise Integrations (Logpush, SIEM & Zero Trust), Workato, Tray.ai (Tray.io), MuleSoft Anypoint Platform, Boomi, Zapier Enterprise, HashiCorp Terraform, Datadog Cloud SIEM & Workflow Automation, Splunk SOAR & SIEM, and Okta Workflows (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, SOAR & security workflow automation engines (Shuffle, n8n, Activepieces, Tracecat, Tines-style playbooks), SIEM/XDR & security telemetry pipelines (Wazuh, Vector, Fluent Bit, Cribl-style routers), identity & SCIM/SSO bridges (Keycloak, Authentik, Evolveum midPoint), and Security-as-Code / Policy-as-Code engines (OpenTofu, Open Policy Agent, Kyverno, CrowdSec) — ideal for SecOps engineers, security architects, SOAR developers, and platform teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[Shuffle (`Shuffle/Shuffle`)](https://github.com)**  

  Flagship open-source Security Orchestration, Automation, and Response (SOAR) platform featuring an OpenAPI-driven app ecosystem that connects SIEMs, EDRs, firewalls, threat intel, and Slack/Jira into visual playbooks.



- **[Tracecat (`TracecatHQ/tracecat`)](https://github.com)**  

  Modern, developer-friendly open-source AI-assisted security automation and SOAR platform (Tines alternative) built with Python and React for alert enrichment, phishing triage, and case workflows.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Self-hostable workflow automation and iPaaS engine uniting 400+ SaaS/API connectors, webhook triggers, custom Python/JS steps, and AI agents—widely adopted for custom SecOps and IAM automations.



- **[Activepieces (`activepieces/activepieces`)](https://github.com)**  

  Modern, TypeScript-first open-source Workato and Zapier alternative offering extensible npm-based connectors, human-in-the-loop Slack/Teams approvals, and self-hosted Docker deployment.



- **[Wazuh (`wazuh/wazuh`)](https://github.com)**  

  Comprehensive open-source XDR and SIEM platform integrating endpoint agents, cloud APIs (AWS, Azure, GCP, M365, GitHub), vulnerability feeds, and automated active-response scripts.



- **[Vector (`vectordotdev/vector`) & Fluent Bit (`fluent/fluent-bit`)](https://github.com)**  

  Ultra-fast open-source security telemetry pipelines written in Rust and C (Cribl Stream alternatives) for collecting, parsing, PII-scrubbing, and routing SIEM/WAF logs across destinations.



- **[OpenTofu (`opentofu/opentofu`)](https://github.com)**  

  Linux Foundation open-source Infrastructure-as-Code engine managing Cloudflare WAF rules, AWS/GCP/Azure IAM policies, Keycloak realms, and zero-trust networks declaratively with state encryption.



- **[Open Policy Agent (`open-policy-agent/opa`) & Kyverno (`kyverno/kyverno`)](https://github.com)**  

  CNCF graduated declarative policy-as-code engines unifying security authorization across API gateways, Kubernetes clusters, Terraform/OpenTofu plans, and microservices.



- **[Keycloak (`keycloak/keycloak`) & Authentik (`goauthentik/authentik`)](https://github.com)**  

  Leading open-source Identity Providers (IdPs) integrating OIDC, SAML 2.0, LDAP/AD federation, WebAuthn MFA, and automated SCIM user provisioning/deprovisioning across enterprise apps.



- **[Evolveum midPoint (`Evolveum/midpoint`)](https://github.com)**  

  Enterprise-grade open-source Identity Governance and Administration (IGA) platform synchronizing HRIS authoritative records with downstream Active Directory, LDAP, and SaaS entitlements.



- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com)**  

  Collaborative open-source Intrusion Prevention System (IPS) and threat-intelligence network integrating log parsers with remediation bouncers across Cloudflare, AWS WAF, NGINX, Caddy, and Linux firewalls.



- **[TheHive (`TheHive-Project/TheHive`) & Cortex (`TheHive-Project/Cortex`)](https://github.com)**  

  Scalable open-source Security Incident Response Platform (SIRP) and observable analysis engine integrating 150+ threat-intelligence analyzers and active responders.



- **[MISP (`MISP/MISP`) & OpenCTI (`OpenCTI-Platform/opencti`)](https://github.com)**  

  Industry-standard open-source Threat Intelligence Platforms (TIP) structuring, correlating, and streaming STIX/TAXII Indicators of Compromise (IoCs) directly into SIEMs, EDRs, and firewalls.



- **[DefectDojo (`DefectDojo/django-DefectDojo`)](https://github.com)**  

  Leading open-source Application Security Posture Management (ASPM) hub ingesting, deduplicating, and normalizing vulnerability findings from 150+ SAST, DAST, container, and cloud scanners.



- **[Keep (`keephq/keep`)](https://github.com)**  

  Modern open-source AIOps and alert correlation platform deduplicating, enriching, and routing alerts across Datadog, Splunk, Prometheus, Sentry, Wazuh, and PagerDuty/Slack.



- **[Apache APISIX (`apache/apisix`) & Kong Gateway (`Kong/kong`)](https://github.com)**  

  High-performance open-source API gateways enforcing OIDC/JWT authentication, mTLS, rate limiting, WAF plugins, and audit logging across enterprise service integrations.



- **[OpenBao (`openbao/openbao`) & Infisical (`Infisical/infisical`)](https://github.com)**  

  Open-source secrets management platforms integrating dynamic credentials, PKI certificates, and `.env` synchronization across Kubernetes, CI/CD runners, and security automation tools.



- **[Steampipe (`turbot/steampipe`) & CloudQuery (`cloudquery/cloudquery`)](https://github.com)**  

  Developer-friendly open-source SQL and ELT security posture engines unifying asset inventory and configuration telemetry from 140+ cloud, SaaS, and identity APIs.



- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com)**  

  Advanced open-source DFIR and EDR platform exposing programmable VQL APIs for automated remote host quarantine, forensic artifact collection, and SOAR playbook execution.
