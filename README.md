# Awesome-Data-Residency-Localization

# Top Data Residency & Localization Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Geo-Fenced Data Storage, Regional Edge Routing, Sovereign Data Privacy Vaults, Cross-Border Transfer Controls & Multi-Region Compliance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Residency & Localization**. These tools enforce geographic boundaries on where personal, financial, and healthcare data is stored, processed, and encrypted—helping organizations comply with strict data localization mandates (such as GDPR, India's DPDP Act & RBI storage directives, HIPAA, Schrems II, and regional cloud sovereignty laws) without fracturing global application architectures.

**Examples** include Cloudflare Data Localization Suite, InCountry, Skyflow, Privacera, Immuta, OneTrust, Vanta, AWS Regions & Outposts, Google Cloud Assured Workloads / Data Residency, and Microsoft EU Data Boundary (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for geo-distributed, region-pinned databases (`CockroachDB`, `YugabyteDB`, `TiDB`, `Citus`), sovereign data spaces & federated governance (`Eclipse Dataspace Components`, `Open Policy Agent (OPA)`, `Apache Ranger`), geo-routing edge proxies & sovereign storage (`Envoy Proxy`, `Traefik`, `MinIO`, `Ceph`), and privacy vaults & compliance automation (`Fides`, `OpenBao`, `Keycloak`) — ideal for platform architects, security engineers, and DPOs building sovereign multi-region infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Data Localization Suite](https://cloudflare.com)**  
  Edge security and traffic control suite enabling enterprises to restrict TLS key storage, metadata inspection, and HTTP/worker processing strictly within designated regional boundaries.

- **[InCountry](https://incountry.com)**  
  Data Residency-as-a-Service platform providing localized data storage, tokenization, and regulatory compliance across 100+ countries so global SaaS apps meet strict local storage laws.

- **[Skyflow](https://skyflow.com)**  
  Zero-trust Data Privacy Vault API featuring multi-region vault deployment, polymorphic encryption, and fine-grained residency isolation for sensitive PII, PCI, and PHI records.

- **[Microsoft EU Data Boundary](https://microsoft.com)**  
  Comprehensive cloud residency commitment ensuring customer data and pseudonymized telemetry across Azure, Microsoft 365, Dynamics 365, and Power Platform stay inside the EU/EFTA.

- **[Google Cloud Data Residency & Assured Workloads](https://google.com)**  
  Cloud compliance control plane enforcing cryptographic key residency, personnel access boundaries, and strict regional resource location constraints across GCP services.

- **[AWS Regions, Local Zones & AWS Outposts](https://amazon.com)**  
  Global cloud infrastructure with IAM Region-Deny Service Control Policies (SCPs), KMS regional keys, and on-premises Outposts racks for strict national data sovereignty.

- **[Privacera](https://privacera.com)**  
  Enterprise data governance and privacy platform enforcing unified attribute-based access control, encryption, and region-aware data masking across multi-cloud data lakes.

- **[Immuta](https://immuta.com)**  
  Cloud data security platform automating geo-fenced attribute-based access policies (ABAC), dynamic masking, and cross-border query auditing across Snowflake, Databricks, and BigQuery.

- **[OneTrust](https://onetrust.com)**  
  Enterprise Trust Intelligence platform automating cross-border data transfer impact assessments (TIAs), regional consent routing, and regulatory residency mapping.

- **[Vanta](https://vanta.com)**  
  Automated trust management and compliance monitoring platform continuously verifying regional cloud configurations, encryption, and access controls for GDPR, ISO 27001, and SOC 2.

## Open-Source GitHub Projects

- **[CockroachDB](https://github.com)**  
  Cloud-native distributed SQL database featuring declarative multi-region survival goals and row-level `REGIONAL BY ROW` geo-partitioning to pin user records to specific geographic jurisdictions.

- **[YugabyteDB](https://github.com)**  
  High-performance PostgreSQL-compatible distributed SQL database supporting tablespace-based geo-partitioning and zone/region-pinned replicas for strict data residency compliance.

- **[Eclipse Dataspace Components (EDC)](https://github.com)**  
  Modular open-source framework implementing International Data Spaces (IDS) and Gaia-X standards for sovereign, policy-enforced cross-organizational and regional data exchange.

- **[Open Policy Agent (OPA)](https://github.com)**  
  CNCF-graduated policy-as-code engine (`Rego`) used across API gateways, Kubernetes, and data platforms to block unauthorized cross-border data routing based on user/tenant jurisdiction.

- **[Citus (PostgreSQL Extension)](https://github.com)**  
  Open-source distributed PostgreSQL extension enabling tenant- and region-sharded architectures where customer data stays isolated on country-specific PostgreSQL worker nodes.

- **[TiDB (PingCAP)](https://github.com)**  
  Open-source distributed HTAP SQL database offering declarative SQL Placement Rules (`PLACEMENT POLICY`) to physically bind tables and partitions to specific cloud regions or data centers.

- **[MinIO](https://github.com)**  
  High-performance, Kubernetes-native S3-compatible object storage engine enabling enterprises to deploy sovereign, air-gapped, or country-pinned object storage buckets with bucket-level replication rules.

- **[Fides (Ethyca)](https://github.com)**  
  Open-source privacy engineering platform enabling developers to declare data residency taxonomies as code and automate GDPR/CCPA/DPDP DSARs and deletion workflows.

- **[OpenBao](https://github.com)** & **[HashiCorp Vault](https://github.com)**  
  Open-source secrets management and encryption-as-a-service engines supporting regional Bring-Your-Own-Key (BYOK) KMS integration, local tokenization, and geo-isolated key rings.

- **[Envoy Proxy](https://github.com)** & **[Traefik](https://github.com)**  
  Cloud-native edge and service proxies capable of inspecting GeoIP headers, JWT region claims, and tenant routing tables to direct traffic strictly to regional compute pods.

- **[Apache Ranger](https://github.com)**  
  Enterprise open-source data security framework enforcing tag-based access control and row-level geo-filtering so regional analysts only query data residing within their jurisdiction.

- **[Ceph](https://github.com)**  
  Unified distributed storage system providing CRUSH placement maps to physically constrain block, file, and S3 object storage pools to specific racks, rooms, or geographic regions.

- **[Keycloak](https://github.com)**  
  Open-source Identity and Access Management (IAM) platform supporting multi-realm regional user federation, custom locale/jurisdiction claims, and sovereign SSO authentication.

- **[Apache APISIX](https://github.com)** & **[Kong Gateway (OSS)](https://github.com)**  
  High-throughput open-source API gateways featuring GeoIP plugins and dynamic upstream routing to enforce regional API termination and local payload residency.

- **[NATS](https://github.com)** & **[Apache Kafka (MirrorMaker 2)](https://github.com)**  
  Distributed messaging and streaming engines supporting region-pinned JetStream domains and selective cross-border topic filtering (replicating only anonymized aggregates globally).

- **[OpenTofu](https://github.com)**  
  Open-source Infrastructure-as-Code engine enabling platform teams to codify identical, repeatable sovereign infrastructure stacks across multiple national cloud regions.

- **[Prowler](https://github.com)**  
  Leading open-source Cloud Security Posture Management (CSPM) scanner continuously auditing AWS, Azure, GCP, and Kubernetes deployments for unapproved regions and compliance drift.

### Additional Strong Open-Source Options

- **[Microsoft Presidio](https://github.com)** for redacting or tokenizing PII locally within a country border before exporting anonymized telemetry to global analytics warehouses.
- **[MaxMind GeoIP2 / IP2Location Open Libraries](https://github.com)** for edge IP geolocation lookup feeding regional routing and compliance rules.
- **[Unity Catalog (Open Source)](https://github.com)** and **[Apache Gravitino](https://github.com)** for managing federated, geo-distributed lakehouse catalogs across regional object stores.
- **[Cilium](https://github.com)** for eBPF-based Kubernetes network policies enforcing strict egress rules that block unauthorized cross-region data transfers.
- Many community **Terraform / OpenTofu Regional Guardrail Modules** enforcing strict region allowlists across multi-cloud accounts.
