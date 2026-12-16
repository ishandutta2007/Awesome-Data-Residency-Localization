![Awesome Data Residency & Localization](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Residency-Localization/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Data-Residency-Localization?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Residency-Localization/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Data-Residency-Localization?style=flat-square&color=blue" alt="Last Commit"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Residency-Localization/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌍 Awesome Data Residency & Localization

## 🚀 Top Data Residency, Data Sovereignty & Localization Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Geo-Fenced Data Storage, Regional Edge Routing, Sovereign Data Privacy Vaults, Cross-Border Transfer Controls & Multi-Region Compliance*  

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Residency, Data Localization, and Data Sovereignty**. These tools enforce geographic boundaries on where personal, financial, and healthcare data is stored, processed, and encrypted—helping organizations comply with strict data localization mandates (such as **GDPR**, **India's DPDP Act & RBI storage directives**, **HIPAA**, **Schrems II**, and **regional cloud sovereignty laws**) without fracturing global application architectures.

**SaaS Leaders** include Microsoft EU Data Boundary, AWS Regions & Outposts, Google Cloud Assured Workloads / Data Residency, Cloudflare Data Localization Suite, OneTrust, Vanta, Immuta, Privacera, Skyflow, and InCountry.

**Open-Source Emphasis**: Expanded with major active projects for geo-distributed, region-pinned databases (`ClickHouse`, `TiDB`, `CockroachDB`, `Vitess`, `YugabyteDB`, `Citus`), sovereign data spaces & federated governance (`Eclipse Dataspace Components`, `Open Policy Agent (OPA)`, `Apache Ranger`, `Unity Catalog`, `Apache Gravitino`), geo-routing edge proxies & sovereign storage (`Traefik`, `MinIO`, `Kong`, `Envoy Proxy`, `Cilium`, `Ceph`), and privacy vaults & compliance automation (`HashiCorp Vault`, `OpenBao`, `Keycloak`, `Microsoft Presidio`, `Prowler`, `Fides`) — ideal for platform architects, security engineers, and DPOs building sovereign multi-region infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
  - [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## ☁️ SaaS / Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The global data residency, localization, and sovereignty market is estimated at **$17 billion to $27.35 billion** (2025–2026), growing at a **16%–18% CAGR** as regional privacy mandates (GDPR, India's DPDP Act, APAC/LATAM localization laws) tighten. The sector is **moderately fragmented**: specialized startups dominate niche privacy vaults, tokenization, and cross-border compliance automation, while cloud hyperscalers (Microsoft, AWS, Google Cloud) increasingly embed native sovereign-cloud and regional boundary controls into their core platforms.

| Product | Description | Company Size (Revenue / Valuation) | Pricing (Starting Tier) | Free Tier Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft EU Data Boundary](https://microsoft.com)** | Comprehensive cloud residency commitment ensuring customer data and pseudonymized telemetry across Azure, Microsoft 365, Dynamics 365, and Power Platform stay inside the EU/EFTA. | **$331.8B** FY26 revenue ($214.4B Microsoft Cloud) | Included with Azure/M365; EU Data Zone deployments carry percentage premiums over standard pay-as-you-go rates | Azure Free Tier: $200 credit for 30 days + 12 months of popular services + 55+ always-free services (EUDB requires paid enterprise workloads) |
| **[AWS Regions, Local Zones & AWS Outposts](https://amazon.com)** | Global cloud infrastructure with IAM Region-Deny Service Control Policies (SCPs), KMS regional keys, and on-premises Outposts racks for strict national data sovereignty. | **$128.7B** FY25 AWS revenue ($184B+ annualized run rate in Q3 2026) | AWS Regions/SCPs: pay-as-you-go; Outposts Racks: 3-year term commitment (tens of thousands to hundreds of thousands USD) | AWS Free Tier: up to $200 credits for 6 months + 12-month trials (750 hrs/mo EC2 `t2.micro`/`t3.micro`, 5 GB S3) + Always Free (Lambda, DynamoDB); Outposts has no free tier |
| **[Google Cloud Data Residency & Assured Workloads](https://google.com)** | Cloud compliance control plane enforcing cryptographic key residency, personnel access boundaries, and strict regional resource location constraints across GCP services. | **$58.7B** FY25 Google Cloud revenue ($30.7B Q3 2026) | Free for standard regional boundaries (pay underlying GCP usage); Premium tier adds 5%–20% surcharge on GCP usage in the folder | GCP Free Tier: $300 initial credit for 90 days + Always Free quotas (Compute Engine, BigQuery, Cloud Storage); Assured Workloads Premium has no free trial |
| **[Cloudflare Data Localization Suite](https://cloudflare.com)** | Edge security and traffic control suite enabling enterprises to restrict TLS key storage, metadata inspection, and HTTP/worker processing strictly within designated regional boundaries. | **$2.73B** TTM revenue (Q3 2026) / $2.17B FY25 | Enterprise contract only (thousands of USD/month; not available on Free, Pro, or Business plans) | No free tier or self-serve free trial for DLS (Cloudflare offers a separate general Free plan for basic DNS/CDN) |
| **[OneTrust](https://onetrust.com)** | Enterprise Trust Intelligence platform automating cross-border data transfer impact assessments (TIAs), regional consent routing, and regulatory residency mapping. | **$500M+ ARR** / **$4.5B** valuation | Starts at ~$10,000/year for basic entry packages; mid-market/enterprise $40,000–$500,000+/year | No self-serve free trial or free tier for the core platform (sales-guided PoC only; offers free standalone cookie banner/CCPA opt-out tools) |
| **[Vanta](https://vanta.com)** | Automated trust management and compliance monitoring platform continuously verifying regional cloud configurations, encryption, and access controls for GDPR, ISO 27001, and SOC 2. | **$400M+ ARR** / **$4.15B** valuation | Starts at ~$7,500–$14,000/year (Essentials, single framework); ~$5,000+/year per additional framework | No permanent free tier; 5–7 day guided production trial available via sales demo |
| **[Immuta](https://immuta.com)** | Cloud data security platform automating geo-fenced attribute-based access policies (ABAC), dynamic masking, and cross-border query auditing across Snowflake, Databricks, and BigQuery. | **$100M–$115M** est. ARR / **$1B** valuation | Custom per-user/data-volume enterprise quotes (public procurement lists several thousand USD/year per power/policy user) | No permanent free tier; sales-assisted free trial / PoC available upon request |
| **[Privacera](https://privacera.com)** | Enterprise data governance and privacy platform enforcing unified attribute-based access control, encryption, and region-aware data masking across multi-cloud data lakes. | **$22M–$38.5M** est. annual revenue ($63.5M–$68M total funding) | Custom enterprise quote (available via sales or AWS Marketplace) | No permanent free tier; guided free trial / test-drive available for PrivaceraCloud upon request |
| **[Skyflow](https://skyflow.com)** | Zero-trust Data Privacy Vault API featuring multi-region vault deployment, polymorphic encryption, and fine-grained residency isolation for sensitive PII, PCI, and PHI records. | **$24.5M** est. annual revenue ($100M–$400M+ est. valuation) | Starts at ~$194,500/year average contract value (ACV), priced by number of data subjects protected | No permanent free tier or self-serve free trial; custom evaluation sandbox available via sales demo |
| **[InCountry](https://incountry.com)** | Data Residency-as-a-Service platform providing localized data storage, tokenization, and regulatory compliance across 100+ countries so global SaaS apps meet strict local storage laws. | **$4M–$5M** est. annual revenue ($150M+ peak valuation) | Custom quote based on country, record volume, bandwidth, and SaaS integrations (Professional multi-tenant & Enterprise single-tenant tiers) | No permanent free tier; free trial available for prospective enterprise customers via sales |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Traefik](https://github.com/traefik/traefik)** [![GitHub_Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers)  
  Cloud-native edge router and reverse proxy capable of inspecting GeoIP headers, JWT region claims, and tenant routing tables to direct traffic strictly to regional compute pods.

- **[MinIO](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, Kubernetes-native S3-compatible object storage engine enabling enterprises to deploy sovereign, air-gapped, or country-pinned object storage buckets with bucket-level replication rules.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  High-performance columnar OLAP database supporting distributed shards and storage policies to pin analytical partitions and telemetry to specific geographic regions.

- **[Kong Gateway (OSS)](https://github.com/Kong/kong)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers)  
  Cloud-native API gateway with GeoIP and dynamic upstream routing plugins to enforce regional API termination and local payload residency.

- **[TiDB (PingCAP)](https://github.com/pingcap/tidb)** [![GitHub_Stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers)  
  Open-source distributed HTAP SQL database offering declarative SQL Placement Rules (`PLACEMENT POLICY`) to physically bind tables and partitions to specific cloud regions or data centers.

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Open-source Identity and Access Management (IAM) platform supporting multi-realm regional user federation, custom locale/jurisdiction claims, and sovereign SSO authentication.

- **[HashiCorp Vault](https://github.com/hashicorp/vault)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers)  
  Secrets management and encryption-as-a-service engine supporting regional Bring-Your-Own-Key (BYOK) KMS integration, local tokenization, and geo-isolated key rings.

- **[Apache Kafka](https://github.com/apache/kafka)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Distributed event streaming platform with MirrorMaker 2 supporting selective cross-border topic filtering (keeping raw PII regional while replicating only anonymized aggregates globally).

- **[CockroachDB](https://github.com/cockroachdb/cockroach)** [![GitHub_Stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers)  
  Cloud-native distributed SQL database featuring declarative multi-region survival goals and row-level `REGIONAL BY ROW` geo-partitioning to pin user records to specific geographic jurisdictions.

- **[OpenTofu](https://github.com/opentofu/opentofu)** [![GitHub_Stars](https://img.shields.io/github/stars/opentofu/opentofu?style=social&color=white)](https://github.com/opentofu/opentofu/stargazers)  
  Open-source Infrastructure-as-Code engine enabling platform teams to codify identical, repeatable sovereign infrastructure stacks across multiple national cloud regions.

- **[Envoy Proxy](https://github.com/envoyproxy/envoy)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers)  
  High-performance L7 edge and service proxy capable of inspecting GeoIP headers, JWT region claims, and locality-weighted routing to keep traffic inside regional boundaries.

- **[Cilium](https://github.com/cilium/cilium)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  eBPF-based Kubernetes networking and security platform enforcing strict egress policies that block unauthorized cross-region data transfers.

- **[Vitess](https://github.com/vitessio/vitess)** [![GitHub_Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  Database clustering system for horizontal scaling of MySQL supporting region-based sharding and cell-level keyspace placement for data residency.

- **[NATS](https://github.com/nats-io/nats-server)** [![GitHub_Stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white)](https://github.com/nats-io/nats-server/stargazers)  
  Lightweight distributed messaging system supporting region-pinned JetStream domains and leaf-node topologies for sovereign edge-to-cloud data routing.

- **[Apache APISIX](https://github.com/apache/apisix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers)  
  Dynamic, real-time API gateway featuring GeoIP plugins and programmable routing to enforce regional API termination and local payload residency.

- **[Ceph](https://github.com/ceph/ceph)** [![GitHub_Stars](https://img.shields.io/github/stars/ceph/ceph?style=social&color=white)](https://github.com/ceph/ceph/stargazers)  
  Unified distributed storage system providing CRUSH placement maps to physically constrain block, file, and S3 object storage pools to specific racks, rooms, or geographic regions.

- **[Prowler](https://github.com/prowler-cloud/prowler)** [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Open-source Cloud Security Posture Management (CSPM) scanner continuously auditing AWS, Azure, GCP, and Kubernetes deployments for unapproved regions and compliance drift.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed SQL query engine enabling federated analytics across regional data lakes without moving raw data across national borders.

- **[Citus (PostgreSQL Extension)](https://github.com/citusdata/citus)** [![GitHub_Stars](https://img.shields.io/github/stars/citusdata/citus?style=social&color=white)](https://github.com/citusdata/citus/stargazers)  
  Open-source distributed PostgreSQL extension enabling tenant- and region-sharded architectures where customer data stays isolated on country-specific PostgreSQL worker nodes.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF-graduated policy-as-code engine (`Rego`) used across API gateways, Kubernetes, and data platforms to block unauthorized cross-border data routing based on user/tenant jurisdiction.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Context-aware PII detection and anonymization SDK for redacting or tokenizing sensitive data locally within a country border before exporting telemetry globally.

- **[Crossplane](https://github.com/crossplane/crossplane)** [![GitHub_Stars](https://img.shields.io/github/stars/crossplane/crossplane?style=social&color=white)](https://github.com/crossplane/crossplane/stargazers)  
  Kubernetes-native control plane framework for building sovereign multi-cloud infrastructure compositions with enforced regional guardrails.

- **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)** [![GitHub_Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  High-performance PostgreSQL-compatible distributed SQL database supporting tablespace-based geo-partitioning and zone/region-pinned replicas for strict data residency compliance.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Community-driven open-source fork of Vault providing secrets management, regional BYOK KMS integration, and geo-isolated encryption keys.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open, multi-modal catalog for managing federated, geo-distributed lakehouse tables, volumes, and AI assets across regional object stores.

- **[Apache Gravitino](https://github.com/apache/gravitino)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/gravitino?style=social&color=white)](https://github.com/apache/gravitino/stargazers)  
  High-performance, geo-distributed, and federated metadata lakehouse catalog designed to manage data and AI assets across multiple regions and clouds.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Enterprise open-source data security framework enforcing tag-based access control and row-level geo-filtering so regional analysts only query data residing within their jurisdiction.

- **[Fides (Ethyca)](https://github.com/ethyca/fides)** [![GitHub_Stars](https://img.shields.io/github/stars/ethyca/fides?style=social&color=white)](https://github.com/ethyca/fides/stargazers)  
  Open-source privacy engineering platform enabling developers to declare data residency taxonomies as code and automate GDPR/CCPA/DPDP DSARs and deletion workflows.

- **[Eclipse Dataspace Components (EDC)](https://github.com/eclipse-edc/Connector)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-edc/Connector?style=social&color=white)](https://github.com/eclipse-edc/Connector/stargazers)  
  Modular open-source framework implementing International Data Spaces (IDS) and Gaia-X standards for sovereign, policy-enforced cross-organizational and regional data exchange.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Residency-Localization&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Residency-Localization&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Residency & Localization**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your team, architects, and privacy/compliance community

<a href="https://github.com/sponsors/ishandutta2007">
  <img src="https://img.shields.io/badge/Sponsor-%E2%9D%A4%EF%B8%8F%20Buy%20Me%20a%20Coffee-ff69b4?style=for-the-badge&logo=github-sponsors" alt="Sponsor on GitHub" />
</a>
