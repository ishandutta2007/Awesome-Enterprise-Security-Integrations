# Awesome-Enterprise-Security-Integrations

# Top Enterprise Security Integrations Ecosystem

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

- **[Cloudflare Enterprise Integrations (Logpush, SIEM & Zero Trust)](https://cloudflare.com)**  
  Edge security integration suite streaming real-time WAF, DDoS, DNS, and Zero Trust gateway telemetry into SIEM/SOAR tools alongside automated CrowdStrike, SentinelOne, and Okta posture checks.

- **[Workato (Security & IT Automation)](https://workato.com)**  
  Enterprise iPaaS offering pre-built SecOps recipes uniting Okta, CrowdStrike, Splunk, Jira, and Slack for automated user deprovisioning, phishing triage, and compliance approvals.

- **[Tray.ai (formerly Tray.io)](https://tray.ai)**  
  Composable AI and iPaaS automation platform empowering security teams to orchestrate complex multi-step API workflows across SIEM alerts, vulnerability scanners, and ticketing tools.

- **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)**  
  Enterprise API-led connectivity and security gateway enforcing OAuth2/OIDC policies, mTLS, threat protection, and unified integration across legacy and cloud security systems.

- **[Boomi Enterprise Platform](https://boomi.com)**  
  Cloud-native iPaaS uniting low-code integration flows, API security gateways, master identity synchronization, and hybrid runtime Atoms for regulated enterprises.

- **[Zapier Enterprise](https://zapier.com)**  
  No-code workflow automation platform connecting 7,000+ cloud apps with SOC 2 Type II compliance, SAML SSO, admin permissions, and automated security alert routing.

- **[HashiCorp Terraform & HCP Terraform](https://terraform.io)**  
  Industry-standard Infrastructure-as-Code platform codifying and integrating AWS/Azure/GCP security groups, IAM roles, Cloudflare WAF rules, and Okta policies with Sentinel guardrails.

- **[Datadog Cloud SIEM & Workflow Automation](https://datadoghq.com)**  
  Cloud-native observability and security platform correlating logs, traces, and cloud posture signals with automated incident-response playbooks and 800+ integrations.

- **[Splunk SOAR & Enterprise Security](https://splunk.com)**  
  Industry-benchmark enterprise SIEM and Security Orchestration, Automation, and Response (SOAR) platform integrating hundreds of security tools into automated playbook actions.

- **[Okta Workflows & Identity Integration Network](https://okta.com)**  
  No-code identity-centric security automation platform triggering real-time account suspension, session revocation, and device quarantine from EDR and SIEM risk signals.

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
