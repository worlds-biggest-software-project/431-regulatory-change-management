# Standards & API Reference

> Project: Regulatory Change Management · Generated: 2026-05-07

## Industry Standards & Specifications

### ISO Standards

**ISO 37301:2021 — Compliance Management Systems**
- URL: https://www.iso.org/standard/75080.html
- The primary international standard governing compliance management systems (CMS). Replaces ISO 19600:2014 and is certifiable. Defines requirements for establishing, implementing, evaluating, maintaining, and improving a CMS. Directly shapes the obligation-management, audit-trail, and governance structures expected in any RCM platform. An Amendment 1 (2024) added climate action changes.

**ISO 31000:2018 — Risk Management**
- URL: https://www.iso.org/standard/65694.html
- Provides principles and guidelines for risk management applicable to all organisations. Defines the risk assessment and treatment lifecycle that underpins the impact-assessment workflows within RCM tools. Commonly integrated with ISO 37301 and ISO/IEC 27001 in GRC implementations.

**ISO/IEC 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/27001
- Specifies requirements for an ISMS covering 93 controls across organisational, people, physical, and technological domains. RCM platforms that handle sensitive regulatory and policy data must demonstrate ISO 27001 alignment. Frequently referenced as a target compliance framework that RCM tools must track.

**ISO 22301:2019 — Business Continuity Management Systems**
- URL: https://www.iso.org/standard/75106.html
- Specifies requirements for a BCMS. Relevant to RCM platforms in financial services and critical infrastructure, where regulatory obligations include operational resilience requirements (e.g. DORA in the EU). Shares the high-level structure (Annex SL) with ISO 27001 and ISO 37301, facilitating integrated management.

**ISO 37001:2016 — Anti-Bribery Management Systems**
- URL: https://www.iso.org/standard/65034.html
- Specifies requirements and guidance for establishing and maintaining an anti-bribery management system. A common compliance framework tracked by RCM tools in financial services, public procurement, and multinational operations alongside broader ethics-and-compliance programmes.

### Regulatory Frameworks (Jurisdiction-Specific)

**GDPR — EU General Data Protection Regulation (Regulation 2016/679)**
- URL: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32016R0679
- The primary data-protection regulation in the EU, now the de facto global baseline for privacy compliance. RCM platforms must track GDPR amendments (the 2025 Digital Omnibus proposals) and map obligations to internal data-handling controls. EU AI Act Article 50 transparency obligations taking full effect in August 2026 add a further tranche of obligations to monitor.

**CCPA / CPRA — California Consumer Privacy Act & California Privacy Rights Act**
- URL: https://cppa.ca.gov/regulations/
- As of 2026, 20 US states have comprehensive privacy laws with California's CPRA framework (effective January 1, 2026) requiring privacy risk assessments before high-risk processing. RCM tools targeting US financial services or tech companies must monitor state-level privacy law churn across all 50 states.

**DORA — Digital Operational Resilience Act (EU Regulation 2022/2554)**
- URL: https://www.digital-operational-resilience-act.com/
- Entered application on 17 January 2025. Applies to 20 types of EU financial entities and their ICT third-party service providers. Mandates ICT risk management frameworks, incident reporting, third-party risk management, and operational resilience testing. One of the highest-priority regulatory change items for EU-regulated financial institutions and a strong test case for RCM platform horizon-scanning capability.

**NIST Cybersecurity Framework (CSF) 2.0**
- URL: https://www.nist.gov/cyberframework
- The US government's voluntary framework for managing cybersecurity risk, widely adopted as a de facto compliance standard in financial services, healthcare, and critical infrastructure. RCM tools often use NIST CSF as the underlying control framework for mapping regulatory obligations. NIST CSF 2.0 was released in 2024 adding a Govern function.

### W3C & IETF Standards

**OAuth 2.0 — RFC 6749**
- URL: https://www.rfc-editor.org/rfc/rfc6749
- The standard authorisation framework used by all leading RCM and GRC platform APIs (MetricStream, Compliance.ai, OneTrust, ServiceNow). RCM platforms must implement OAuth 2.0 for secure API access and for integrating with enterprise identity providers.

**OpenID Connect 1.0**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- An identity layer on top of OAuth 2.0 used for enterprise SSO integration. Required for RCM platforms targeting enterprise customers where users authenticate via Azure AD, Okta, or SAML/OIDC-compliant identity providers.

**RFC 4287 — Atom Syndication Format**
- URL: https://www.rfc-editor.org/rfc/rfc4287
- The Atom feed format is used by several regulatory intelligence platforms (notably Obsidian Regulatory Intelligence) to deliver enriched regulatory change feeds via their Enterprise API. Relevant for any RCM platform that provides or consumes regulatory content feeds.

**RFC 4685 — RSS / Atom Threading Extensions**
- URL: https://www.rfc-editor.org/rfc/rfc4685
- Threading extensions for syndication feeds, supporting structured regulatory change alerts with parent/child update chains (e.g. proposed rule → final rule → amendment).

### Data Model & API Specifications

**OpenAPI Specification (OAS) 3.1 / 3.2**
- URL: https://spec.openapis.org/oas/v3.2.0.html
- The industry-standard format for describing RESTful APIs. All modern GRC and RCM platforms publish their REST APIs using OpenAPI definitions (ServiceNow, Compliance.ai, OneTrust Developer Portal). An RCM platform should publish its own API surface as an OpenAPI 3.1 document to enable ecosystem integration.

**XBRL — eXtensible Business Reporting Language**
- URL: https://www.xbrl.org/the-standard/what/financial-statement-data/
- The global XML-based standard for financial regulatory reporting, mandated by the SEC for public company filings and by banking regulators (FDIC) for regulatory submissions. Relevant for RCM platforms serving financial institutions that must map regulatory obligations to XBRL-tagged reporting obligations. The SEC EDGAR API (data.sec.gov) exposes XBRL data freely via JSON.

**JSON Schema (Draft 2020-12)**
- URL: https://json-schema.org/specification
- The standard for describing JSON data structures. Used to validate API request/response payloads in regulatory content feeds, obligation records, and impact-assessment data exchanged between RCM tools and GRC platforms.

**NIST OSCAL — Open Security Controls Assessment Language**
- URL: https://pages.nist.gov/OSCAL/ · GitHub: https://github.com/usnistgov/OSCAL
- A set of XML/JSON/YAML formats developed by NIST for standardising the documentation, implementation, and assessment of security controls. OSCAL supports machine-readable representations of control catalogues, system security plans, and assessment results. Directly relevant for RCM platforms that map regulatory obligations to security controls, enabling automated compliance assessments and dramatically reducing audit durations.

### Security & Authentication Standards

**OAuth 2.0 / OpenID Connect** — see W3C & IETF Standards above.

**NIST SP 800-53 Rev 5 — Security and Privacy Controls**
- URL: https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
- The catalogue of security and privacy controls for US federal information systems, widely adopted in financial services as a compliance control framework. RCM platforms must be capable of mapping incoming regulatory changes to SP 800-53 controls and tracking their implementation status.

**ISO/IEC 27701:2019 — Privacy Information Management**
- URL: https://www.iso.org/standard/71670.html
- An extension to ISO 27001 and ISO 27002 for privacy information management, providing requirements for a PIMS. Relevant for RCM platforms handling personal data and for compliance teams tracking GDPR and CCPA obligations; widely referenced alongside GDPR and CCPA compliance programmes.

**OWASP API Security Top 10**
- URL: https://owasp.org/www-project-api-security/
- Defines the top security risks for APIs, including broken object-level authorisation, excessive data exposure, and security misconfiguration. Any RCM platform exposing a public or enterprise API must address these risks in its security architecture.

---

## Similar Products — Developer Documentation & APIs

### Compliance.ai

- **Description:** AI-powered regulatory change management platform for financial services enterprises, aggregating data from federal and state agencies, enforcement actions, regulatory publications, and industry white papers.
- **API Documentation:** https://www.compliance.ai/api/
- **API User Guide:** https://www.compliance.ai/api/docs/api-user-guide/
- **API Concepts:** https://www.compliance.ai/api/docs/concepts/
- **Interactive Docs (IO Docs / Swagger):** Available via the developer platform
- **Standards:** REST/JSON; OAuth 2.0 authentication
- **Authentication:** OAuth 2.0 for all endpoints
- **Notes:** Supports topic-based search and filters for real-time regulatory intelligence. Enables developers to build custom applications or feed data into existing GRC platforms and content management systems. SAI360 has a documented integration with Compliance.ai (https://training.compliance.ai/assurance-ai-courses/sai360-integration/).

### Thomson Reuters Regulatory Intelligence

- **Description:** Comprehensive regulatory intelligence platform covering over 1,200 supervisory bodies and 2,500 collections of regulatory and legislative materials. Enables organisations to integrate regulatory change monitoring into GRC workflows.
- **API Documentation:** https://developers.refinitiv.com/content/thomson-reuters-regulatory-intelligence
- **API Brochure:** https://www.thomsonreuters.com.sg/content/dam/ewp-m/documents/asia-region/en/pdf/brochures/ri-api.pdf
- **Developer Portal (100+ APIs):** https://developers.thomsonreuters.com/
- **ServiceNow GRC Integration:** https://www.servicenow.com/docs/bundle/xanadu-governance-risk-compliance/page/product/grc-rcm-trri-integration/concept/grc-trri-integration.html
- **Standards:** REST/JSON; customisable feeds and alerts
- **Authentication:** API key / OAuth (enterprise subscription required)
- **Notes:** API provides access to the full Regulatory Intelligence platform features including search, customisable feeds, and content analysis. IBM OpenPages also has a documented connector for Thomson Reuters import.

### MetricStream

- **Description:** Enterprise GRC platform with regulatory change management module. Provides 200+ built-in GRC APIs to populate and store data to respective entities.
- **API Documentation:** https://www.metricstream.com/platform/apis.htm
- **Product Page:** https://www.metricstream.com/products/regulatory-change-management.htm
- **Standards:** REST; Kafka-based connectors also available
- **Authentication:** Enterprise SSO / LDAP
- **Notes:** Supports standard REST connectors or Kafka-based connectors. Integrates with SAP, Oracle, and Salesforce GRC connectors. Regulatory changes automatically cascade to linked controls, policies, and risk assessments via the workflow engine.

### ServiceNow GRC (Policy and Compliance)

- **Description:** Enterprise GRC module within the ServiceNow Now Platform; manages policies, controls, risks, audit engagements, and regulatory change workflows. Includes integrations with Thomson Reuters Regulatory Intelligence and Regology.
- **API Documentation:** https://www.servicenow.com/docs/bundle/xanadu-governance-risk-compliance/page/product/grc-common/reference/grc-integrations.html
- **GRC Compliance Integrator API Endpoint:** `{{instance}}/api/sn_grc_cim/content/compliance/insert` (accepts JSON payloads for Authority Documents, Citations, and Control Objectives)
- **Supergood API Reference:** https://docs.supergood.ai/servicenow-grc-api/
- **Standards:** REST/JSON; ServiceNow Table API; Integration Hub
- **Authentication:** OAuth 2.0 / API key
- **Notes:** Policies can be directly linked to frameworks including ISO 27001, NIST, and SOC 2. Controls map to regulatory requirements. Pre-built connectors for Thomson Reuters Regulatory Intelligence and Regology are available in the ServiceNow Store.

### OneTrust

- **Description:** Trust management platform covering privacy, security, data governance, ethics, and ESG compliance. Provides one of the broadest integration ecosystems among GRC/compliance platforms.
- **Developer Portal:** https://developer.onetrust.com/
- **API Reference:** https://developer.onetrust.com/onetrust/reference/onetrust-api-reference
- **Quick Start Guide:** https://developer.onetrust.com/onetrust/reference/quick-start-guide
- **SDK Reference:** https://developer.onetrust.com/onetrust/docs/onetrust-sdk-reference
- **Standards:** REST/JSON; all endpoints over HTTPS supporting standard HTTP verbs; OpenAPI-described
- **Authentication:** OAuth 2.0 Client Credentials; API Keys (HTTP header); SCIM endpoints use OAuth 2.0 bearer tokens
- **Notes:** APIs are organised by Cloud within the Trust Management Platform. SDKs are available for mobile and OTT/CTV consent collection. Broad integrations catalogue for connecting regulatory obligations to existing enterprise systems.

### Regology

- **Description:** AI compliance agents platform for regulatory research, regulatory change management, and compliance workflows. Supports global compliance with API-first architecture and pre-built GRC connectors.
- **Platform:** https://www.regology.com/
- **Integrations:** https://www.regology.com/integrations
- **ServiceNow Store Listing:** https://store.servicenow.com/store/app/f8f9e7a21b246a50a85b16db234bcb61
- **Standards:** REST; JSON, XML, CSV, and Flat file/SFTP formats; custom DIY Connector for homegrown GRC systems
- **Authentication:** OAuth 2.0 (assumed; enterprise subscription)
- **Notes:** Supports bidirectional sync for regulatory content, alerts, citations, controls, and policies. A native ServiceNow app is available. AI agents handle regulatory research and change summarisation.

### Obsidian Regulatory Intelligence

- **Description:** Real-time regulatory intelligence platform monitoring official regulatory sources worldwide, delivering actionable intelligence through programmatic feeds and an Enterprise API with Model Context Protocol support.
- **Platform:** https://obsidianri.com/
- **Standards:** Enterprise API delivering enriched regulatory feeds in RSS/Atom format; MCP (Model Context Protocol) for AI-native integration
- **Authentication:** Enterprise subscription (API key assumed)
- **Notes:** One of the few platforms to expose regulatory intelligence via MCP, enabling direct integration with AI assistant toolchains. Monitors 200+ official government sources with global jurisdictional coverage.

### US Government Open Data APIs

**SEC EDGAR API**
- **Description:** Free, publicly available RESTful API from the US Securities and Exchange Commission providing submissions history and XBRL financial data for all public company filers. No API key required.
- **API Documentation:** https://www.sec.gov/search-filings/edgar-application-programming-interfaces
- **Developer Resources:** https://www.sec.gov/about/developer-resources
- **Standards:** REST/JSON; rate limit 10 requests/second; bulk ZIP archives updated nightly
- **Authentication:** None required (public)

**Federal Register API**
- **Description:** Free public API from the National Archives providing access to all Federal Register documents from 1994 to the present — the official journal of the US federal government's regulatory activities.
- **API Documentation:** https://www.federalregister.gov/developers/documentation/api/v1
- **Developer Resources:** https://www.federalregister.gov/reader-aids/developer-resources
- **Standards:** REST/JSON; bulk XML also available via GPO/FDsys
- **Authentication:** None required (public)
- **Notes:** Covers proposed rules, final rules, notices, and executive orders. Essential free source for US regulatory horizon scanning.

**Regulations.gov API**
- **Description:** GSA-managed API providing programmatic access to federal rulemaking dockets, documents, and public comments across 200+ US federal agencies.
- **API Documentation:** https://open.gsa.gov/api/regulationsgov/
- **Standards:** REST/JSON; OpenAPI definition available
- **Authentication:** API key (free registration)
- **Notes:** Supports full-text keyword search and filtering. Provides read and write endpoints (for submitting bulk comments). Critical source for US regulatory change monitoring and public-comment-period tracking.

---

## Notes

**Model Context Protocol (MCP)**
The emerging Model Context Protocol (Anthropic, 2024) is beginning to appear as an integration layer for regulatory intelligence platforms, as seen with Obsidian Regulatory Intelligence. An AI-native RCM platform should consider exposing its regulatory content and obligation data via an MCP server to enable direct integration with AI assistant toolchains and agentic compliance workflows.

**Financial Data Exchange (FDX)**
Cross-border standardisation efforts in financial services are progressing through industry bodies such as the Financial Data Exchange (FDX), which is developing common protocols for data sharing between financial institutions and RegTech platforms. This is relevant for RCM tools serving multi-bank or multi-institution deployments.

**Content Licensing**
Underlying regulatory texts published by government bodies (Federal Register, EUR-Lex, national legislation registers) are generally public domain or freely licensed and can be ingested directly. Curated, enriched content databases from commercial providers (Thomson Reuters, Wolters Kluwer, Compliance.ai) are proprietary and require commercial licensing. An open-source or mid-market RCM platform should rely primarily on government open data APIs and clearly document the distinction between free government sources and licensed third-party feeds.
