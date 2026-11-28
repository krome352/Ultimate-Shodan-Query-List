[shodan_github_readme_full_reference.md](https://github.com/user-attachments/files/35558235/shodan_github_readme_full_reference.md)
# 🔎 Shodan Filter & Exposure Discovery Reference

> A GitHub-friendly reference to Shodan filters, query syntax, network metadata, HTTP, SSL/TLS, SSH, asset classes, and defensive exposure research.

![Shodan](https://img.shields.io/badge/Shodan-Reference-1f6feb?style=for-the-badge)
![Markdown](https://img.shields.io/badge/Format-GitHub%20Markdown-181717?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Asset%20Discovery-238636?style=for-the-badge)

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Query Syntax](#-query-syntax)
- [General Filters](#-general-filters)
- [Network and Location Filters](#-network-and-location-filters)
- [Common Ports](#-common-ports)
- [Software and Vulnerability Filters](#-software-and-vulnerability-filters)
- [HTTP Filters](#-http-filters)
- [SSL/TLS Filters](#-ssltls-filters)
- [SSH Filters](#-ssh-filters)
- [Screenshot Filters](#-screenshot-filters)
- [Exposure Research Categories](#-exposure-research-categories)
- [Noise Reduction and Scoping](#-noise-reduction-and-scoping)
- [Favicon Hash Workflow](#-favicon-hash-workflow)
- [Filter Discovery Through the API](#-filter-discovery-through-the-api)
- [Triage Workflow](#-triage-workflow)
- [Important Notes](#-important-notes)
- [Further Reading](#-further-reading)

---

## 📖 Overview

Shodan indexes information collected from internet-connected services. Its search engine lets users query service banners and associated metadata using filters.

A filter follows this general format:

```text
filter:value
```

Example:

```text
port:443 country:US
```

This combines conditions for port `443` and country code `US`.

> Shodan has multiple products and datasets. A filter available in Shodan Search may not be available in Shodan Trends. The reference below distinguishes filter concepts and product-specific availability.

## 🧠 Query Syntax

| Syntax | Example | Purpose |
|:---|:---|:---|
| `filter:value` | `port:443` | Filter by a property |
| `"..."` | `org:"Example Corporation"` | Quote values containing spaces |
| `,` | `product:Apache,nginx` | Alternative values for a filter, where supported |
| `>` | `port:>1024` | Numeric greater-than comparison |
| `<` | `port:<1024` | Numeric less-than comparison |
| `>=` | `port:>=1024` | Greater-than or equal, where supported |
| `<=` | `port:<=1024` | Less-than or equal, where supported |

Multiple filters can be combined to narrow results:

```text
country:US port:443 product:nginx
```

Consult Shodan's official query guide for additional syntax and product-specific behavior.

## 🌐 General Filters

| Filter | Example | Description |
|:---|:---|:---|
| `all` | `all:"example"` | Search across supported indexed fields |
| `asn` | `asn:AS15169` | Autonomous system number |
| `city` | `city:"Atlanta"` | City |
| `country` | `country:US` | Two-letter country code |
| `cpe` | `cpe:"cpe:/a:vendor:product"` | Common Platform Enumeration identifier |
| `has_ipv6` | `has_ipv6:true` | IPv6-related metadata |
| `hash` | `hash:123456789` | Service banner hash |
| `hostname` | `hostname:example.com` | Hostname |
| `ip` | `ip:203.0.113.10` | IP address |
| `isp` | `isp:"Example ISP"` | Internet service provider |
| `net` | `net:203.0.113.0/24` | CIDR network range |
| `org` | `org:"Example Organization"` | Organization |
| `os` | `os:Linux` | Identified operating system |
| `port` | `port:443` | Service port |
| `product` | `product:nginx` | Detected product |
| `region` | `region:"California"` | Region metadata, where supported |
| `state` | `state:CA` | State metadata, where supported |
| `tag` | `tag:cloud` | Shodan tag |
| `version` | `version:1.2.3` | Detected software version |
| `has_ssl` | `has_ssl:true` | SSL-related metadata |
| `has_screenshot` | `has_screenshot:true` | Results with screenshot data |
| `vuln` | CVE identifier | Vulnerability-related match, where supported |
| `has_vuln` | `has_vuln:true` | Vulnerability-related metadata |

## 📍 Network and Location Filters

| Filter | Example | Description |
|:---|:---|:---|
| `ip` | IP address | Match an address |
| `net` | CIDR range | Match a network range |
| `asn` | ASN identifier | Match an autonomous system |
| `org` | Organization name | Match an organization |
| `isp` | ISP name | Match an ISP |
| `hostname` | Hostname | Match a hostname |
| `country` | Country code | Match a country |
| `city` | City name | Match a city |
| `state` | State metadata | Match a state |
| `region` | Region metadata | Match a region |

## 🔌 Common Ports

| Port | Common service |
|---:|:---|
| `21` | FTP |
| `22` | SSH |
| `25` | SMTP |
| `53` | DNS |
| `80` | HTTP |
| `110` | POP3 |
| `143` | IMAP |
| `443` | HTTPS |
| `445` | SMB |
| `587` | SMTP submission |
| `993` | IMAPS |
| `995` | POP3S |
| `1433` | Microsoft SQL Server |
| `3306` | MySQL |
| `3389` | RDP |
| `5432` | PostgreSQL |
| `5900` | VNC |
| `6379` | Redis |
| `8080` | Alternate HTTP |
| `8443` | Alternate HTTPS |
| `9200` | Elasticsearch, commonly |

> A port number alone does not identify a service with certainty. Validate the protocol and banner using authorized methods.

## 🧩 Software and Vulnerability Filters

| Filter | Example | Description |
|:---|:---|:---|
| `product` | `product:OpenSSH` | Detected software product |
| `version` | Version value | Reported version |
| `os` | `os:Linux` | OS metadata |
| `cpe` | CPE identifier | Product/platform identifier |
| `vuln` | CVE identifier | Vulnerability-related data |
| `has_vuln` | `has_vuln:true` | Vulnerability-related metadata |

A reported version or vulnerability match is not proof of exploitability. Confirm applicability, configuration, and patch status through authorized sources.

## 🌍 HTTP Filters

| Filter | Example | Description |
|:---|:---|:---|
| `http.component` | `http.component:WordPress` | Detected web component |
| `http.component_category` | `http.component_category:CMS` | Component category |
| `http.favicon.hash` | Hash value | Favicon hash |
| `http.html_hash` | Hash value | Indexed HTML hash |
| `http.robots_hash` | Hash value | `robots.txt` hash |
| `http.securitytxt` | `http.securitytxt:true` | Security.txt-related metadata |
| `http.status` | `http.status:200` | HTTP status |
| `http.title` | `http.title:"Login"` | Page title |
| `http.waf` | `http.waf:Cloudflare` | WAF detection |

## 🔐 SSL/TLS Filters

| Filter | Example | Description |
|:---|:---|:---|
| `ssl` | SSL-related text | Search supported SSL/TLS fields |
| `ssl.alpn` | `ssl.alpn:h2` | Application-Layer Protocol Negotiation |
| `ssl.version` | TLS version | Reported TLS version |
| `ssl.cert.fingerprint` | Fingerprint | Certificate fingerprint |
| `ssl.cert.issuer.cn` | Issuer name | Issuer common name |
| `ssl.cert.subject.cn` | Subject name | Subject common name |
| `ssl.cert.serial` | Serial number | Certificate serial |
| `ssl.jarm` | JARM fingerprint | JARM fingerprint |
| `ssl.ja3s` | JA3S fingerprint | JA3S fingerprint |

Certificate and fingerprint matching depends on indexed metadata and filter support. Certificate-related filters may be membership-dependent.

## 🔑 SSH Filters

| Filter | Example | Description |
|:---|:---|:---|
| `ssh.fingerprint` | SSH fingerprint | Match an SSH host-key fingerprint |

Fingerprints can support authorized asset correlation and inventory work; they are not proof of identity or trustworthiness.

## 🖼️ Screenshot Filters

| Filter | Example | Description |
|:---|:---|:---|
| `has_screenshot` | `has_screenshot:true` | Records with screenshot data |
| `screenshot.label` | Label value | Screenshot classification, where supported |

Screenshot availability and labels depend on the Shodan product and dataset.

---

## 🗂️ Exposure Research Categories

The following catalog preserves the original technology and asset categories as a research index. The individual discovery strings are intentionally not reproduced as a bulk, copy-paste targeting list. Use these categories for asset inventory within systems and ranges you are authorized to assess.

### 01 — Admin Panels and Dashboards

- Grafana
- Kibana
- Jenkins
- Jupyter Notebook
- Portainer
- Rancher
- SonarQube
- Nexus Repository Manager
- JFrog Artifactory
- Tomcat Manager
- Webmin
- Zabbix
- Netdata
- Prometheus
- Consul
- RabbitMQ Management
- Apache Airflow
- Metabase
- Apache Superset
- MinIO
- Open WebUI
- n8n
- Uptime Kuma
- Home Assistant
- Node-RED
- Rundeck
- Traefik
- Kubernetes Dashboard

### 02 — Databases and Data Stores

- MongoDB
- Elasticsearch
- Redis
- Memcached
- CouchDB
- InfluxDB
- Neo4j
- ArangoDB
- RethinkDB
- Cassandra
- etcd
- PostgreSQL
- MySQL
- MSSQL
- Oracle
- Kibana
- MinIO
- WebLogic

### 03 — DevOps, CI/CD, and Containers

- GitLab
- Gitea
- Bitbucket
- Drone CI
- TeamCity
- Argo CD
- Concourse CI
- Woodpecker CI
- Docker API and daemon
- Docker Registry
- Kubernetes API server and kubelet
- Consul
- HashiCorp Vault
- Zipkin
- Grafana
- Jenkins
- Apache Mesos
- Hadoop
- HDFS NameNode
- SeaweedFS

### 04 — File Exposure, NAS, and Directory Listings

- Directory listings
- `.git` exposure
- `.env` exposure
- Backup directories
- Anonymous FTP
- vsftpd
- rsync
- NFS
- Samba
- Synology DSM
- QNAP QTS
- TrueNAS
- OpenMediaVault
- Nextcloud
- Seafile
- Paperless

### 05 — Cameras, IoT, and Media

- Generic network cameras
- Hikvision
- DVR and NVR panels
- Blue Iris
- mjpg-streamer
- GoAhead embedded server
- Axis cameras
- Dahua
- webcamXP
- IPCam
- Frigate
- ZoneMinder
- Shinobi
- RTSP
- Reolink
- Amcrest
- TP-Link cameras
- Prusa 3D printer control

### 06 — Routers, Firewalls, and VPN Concentrators

- MikroTik RouterOS
- Ubiquiti EdgeRouter / EdgeOS
- UniFi
- pfSense
- OPNsense
- Fortinet FortiGate
- Sophos XG
- Cisco IOS
- ASUS routers
- Zyxel
- DrayTek
- Aruba
- Ruckus
- NETGEAR
- D-Link
- F5 BIG-IP
- Citrix Gateway / NetScaler
- Palo Alto GlobalProtect
- Pulse Secure
- Ivanti-related path fingerprints
- SonicWall
- VMware vSphere / vCenter

### 07 — Remote Access

- Remote Desktop Protocol (RDP)
- VNC / RFB
- noVNC
- Apache Guacamole
- guacd
- MeshCentral
- OpenSSH
- Telnet
- Tailscale admin surfaces
- Shell In A Box

### 08 — Printers and Telephony

- PJL / raw print services
- CUPS
- HP LaserJet / embedded web server
- HP EWS
- Xerox CentreWare
- Ricoh Web Image Monitor
- Brother printers
- SIP
- FreePBX
- 3CX
- Asterisk

### 09 — Industrial, SCADA, and Building Systems

- Modbus
- Siemens S7
- Siemens HMI
- SCADA panels
- Ignition Gateway
- Tridium Niagara / TAC
- BACnet
- DNP3
- Human-machine interfaces (HMI)

> These systems can have safety-critical consequences. Restrict research and verification to explicitly authorized environments; avoid interacting with exposed operational systems.

### 10 — Web Server Leftovers and Stack Fingerprints

- phpinfo pages
- nginx default pages
- Apache default pages
- Ubuntu Apache default pages
- IIS default pages
- Spring Boot error pages
- XAMPP welcome pages
- Swagger UI
- swagger-ui.html
- GraphiQL
- Default virtual hosts
- WordPress
- WordPress plugin paths
- Drupal
- Joomla
- Outlook Web Access
- Exchange
- PHP response headers

### 11 — Vulnerability-Tagged Research (Membership-Dependent)

The original catalog referenced these CVEs and vulnerability families. Treat Shodan tags as leads, not verdicts; consult vendor advisories and confirm affected versions and configurations in an authorized environment.

| Vulnerability / identifier | Associated product or issue |
|:---|:---|
| CVE-2021-44228 | Log4Shell |
| CVE-2022-22965 | Spring4Shell |
| CVE-2021-34473 | ProxyShell (Exchange) |
| CVE-2021-26855 | ProxyLogon (Exchange) |
| CVE-2022-26134 | Confluence OGNL injection |
| CVE-2022-1388 | F5 iControl REST authentication bypass |
| CVE-2023-4966 | CitrixBleed |
| CVE-2023-34362 | MOVEit Transfer |
| CVE-2024-3400 | PAN-OS command injection |
| CVE-2021-21972 | vCenter file-upload vulnerability |
| CVE-2023-46604 | ActiveMQ OpenWire vulnerability |
| CVE-2024-1709 | ScreenConnect authentication bypass |
| CVE-2019-0708 | BlueKeep (RDP) |
| CVE-2020-1472 | Zerologon |
| CVE-2021-43798 | Grafana path traversal |
| CVE-2024-23897 | Jenkins CLI file-read vulnerability |
| CVE-2023-22515 | Confluence privilege escalation |
| CVE-2022-0185 | Linux kernel vulnerability |

### 12 — TLS and Header Oddities

- Expired certificates
- Expired certificates on responding services
- Self-signed certificates
- Legacy TLS 1.0
- Legacy TLS 1.1
- Certificates with `localhost` subject names
- Certificates with `.local` subject names
- Certificates with `admin` subject names
- Admin pages associated with Let's Encrypt certificates
- Certificate text mentioning Jenkins

Certificate metadata is a clue about configuration, not proof of vulnerability or internal status.

---

## 🔇 Noise Reduction and Scoping

Exclusion filters can reduce irrelevant results. Scope criteria such as country, organization, ASN, network, and port can also narrow a query.

Examples of scope fields:

- `country:` — country code
- `org:` — organization
- `asn:` — autonomous system
- `net:` — CIDR range
- `port:` — service port
- `-port:` — exclude a port

Use these only to constrain searches to assets you own or are authorized to inventory. Broad searches for exposed services can return sensitive third-party infrastructure.

## 🧬 Favicon Hash Workflow

Favicon hashes can help correlate instances of the same web application when page titles or branding differ. Hashes may drift between product versions and builds.

The Shodan CLI includes favicon hashing functionality. Check the current CLI documentation for usage and options; recompute hashes for your own assets when a match is missing or changes.

## 🧰 Filter Discovery Through the API

Shodan documents filter-list endpoints for different products. The live list for your account and selected API product is the authoritative source for filter availability.

### Search API filter list

```text
GET https://api.shodan.io/shodan/host/search/filters?key=YOUR_API_KEY
```

### Trends API filter list

```text
GET https://trends.shodan.io/api/v1/search/filters?key=YOUR_API_KEY
```

These endpoints return filter names, not complete tutorials. Refer to the relevant product documentation for values and behavior.

> Do not commit API keys to GitHub. Store them in environment variables or another appropriate secret-management mechanism.

## 🧪 Triage Workflow

For an authorized asset inventory, a useful high-level triage order is:

1. Review unexpected file exposure and default-page indicators.
2. Review service and administration surfaces.
3. Inventory data stores and infrastructure services.
4. Review vulnerability metadata as a lead.
5. Verify findings using approved, low-impact methods and vendor documentation.

Before interacting with a result, confirm that the asset is in scope and belongs to the organization or environment you are authorized to assess. A passive search result is not permission for active testing.

## ⚠️ Important Notes

- Shodan indexes observations; results can be stale.
- Filter availability differs by product, dataset, and account tier.
- `vuln:` and `has_vuln:` are detection data, not confirmations.
- Version and banner matches do not prove exploitability; configuration, patch level, and applicability matter.
- Favicon hashes can drift between builds.
- Keep API keys, tokens, and sensitive organizational information out of public repositories.
- Passive discovery and active verification are different activities; only verify systems within your authorization.

## 📚 Further Reading

| Resource | Purpose |
|:---|:---|
| [Shodan Search Filters](https://www.shodan.io/search/filters) | Main filter reference |
| [Search Query Fundamentals](https://help.shodan.io/the-basics/search-query-fundamentals) | Syntax and filter behavior |
| [Shodan Book: Query Syntax](https://book.shodan.io/getting-started/query-syntax/) | Query syntax guide |
| [Shodan REST API](https://developer.shodan.io/api) | API documentation and filter discovery |
| [Shodan Trends Filters](https://trends.shodan.io/search/filters) | Trends-specific filters |
| [Shodan Datapedia](https://datapedia.shodan.io/) | Banner fields and metadata |

---

<p align="center">
  <sub>For learning, OSINT, defensive security, and authorized attack-surface inventory.</sub>
</p>
