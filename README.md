# 🔎 Shodan Exposure Query Masterlist

> 220+ copy-paste queries for surfacing exposed admin panels, databases, CI/CD, storage, cameras, edge devices and known-CVE hosts. Built for OSINT and authorized attack-surface discovery.

![Shodan](https://img.shields.io/badge/Shodan-Query%20Cookbook-1f6feb?style=for-the-badge)
![Markdown](https://img.shields.io/badge/Format-GitHub%20Markdown-181717?style=for-the-badge)
![Purpose](https://img.shields.io/badge/Focus-Exposure%20Discovery-238636?style=for-the-badge)
![Scope](https://img.shields.io/badge/Use-Passive%20Only-bf8700?style=for-the-badge)

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Rules of Engagement](#-rules-of-engagement)
- [Noise Reduction & Scoping](#-noise-reduction--scoping)
- [Favicon Hash Workflow](#-favicon-hash-workflow)
- [Admin Panels & Dashboards](#-admin-panels--dashboards)
- [Databases & Data Stores](#-databases--data-stores)
- [DevOps, CI/CD & Containers](#-devops-cicd--containers)
- [File Exposure, NAS & Directory Listing](#-file-exposure-nas--directory-listing)
- [Cameras, IoT & Media](#-cameras-iot--media)
- [Routers, Firewalls & VPN](#-routers-firewalls--vpn)
- [Remote Access](#-remote-access)
- [Printers & Telephony](#-printers--telephony)
- [Industrial, SCADA & Building Systems](#-industrial-scada--building-systems)
- [Web Server Leftovers & Stack Fingerprints](#-web-server-leftovers--stack-fingerprints)
- [Vulnerability-Tagged Queries](#-vulnerability-tagged-queries)
- [TLS & Header Oddities](#-tls--header-oddities)
- [Triage Workflow](#-triage-workflow)
- [Important Notes](#-important-notes)
- [Further Reading](#-further-reading)

---

## 📖 Overview

Shodan indexes banners from internet-facing services — HTTP titles, TLS certificates, protocol fingerprints, product strings. Every query below targets **configuration exposure**: a box answering with something it probably shouldn't.

Each table gives a query and what a hit tells you. Queries are unnumbered so they grep and pipe cleanly.

**What these are:** leads. **What they are not:** proof. Banners are stale by design — a hit means *this was exposed when Shodan last crawled it*, which may be months ago.

> Shodan's free web UI shows small page counts per query; API result sets are larger. Every query here works on a free account.

---

## ⚖️ Rules of Engagement

| Step | What you do | Footprint |
|:---|:---|:---|
| 1. Query | Run filters in the web UI or API | None — passive |
| 2. Verify | `curl -skI https://target/` | One request, light |
| 3. Probe | `curl -sk https://target/robots.txt` | One request, light |
| 4. Scan | `nuclei -u https://target/` | Active, thousands of requests |
| 5. Test | Login attempts, payloads | Minimal, but now you're touching |

> Discovery is passive and free of consequence. Anything from step 4 onward is a request into someone else's machine — check their `security.txt` first, or stay boring and shallow.

---

## 🔇 Noise Reduction & Scoping

Sections 1, 2 and 14 alone return hundreds of thousands of raw hits. Scope before you page.

**Append to cut junk:**

```text
-http.title:"Login" -http.title:"404" -http.html:"Domain Default page" -http.title:"Welcome to nginx!"
```

**Prepend or append to scope:**

```text
country:DE
org:"Deutsche Telekom"
asn:AS3320
net:203.0.113.0/24
port:443
-port:80
```

Combined example:

```text
http.title:"Grafana" org:"Example Corp" -http.title:"Login"
```

---

## 🧬 Favicon Hash Workflow

A title match breaks the moment someone rebrands a panel. The favicon hash survives it — the most reliable way to pin one specific product.

```bash
# Recompute a hash if a listed one returns zero hits
shodan-hash file --favicon favicon.ico
```

Or manually: `mmh3.hash(base64.b64encode(<first 128 bytes of favicon>))`. Hashes drift between builds and majors, so treat a zero-hit hash as version drift, not a dead product.

---

## 🛠️ Admin Panels & Dashboards

Highest-value section. Unauthenticated or default-credential admin surfaces. Probe `/api/`, `/metrics`, `/debug` and the login page's default creds before moving on.

| Query | What the hit gives you |
|:---|:---|
| `http.title:"Grafana"` | Dashboards; `/api/` and `/metrics` often open |
| `http.favicon.hash:2123863676` | Grafana, branding-proof |
| `http.title:"Kibana"` | Elastic front end; `/_cat/indices` lists everything |
| `http.title:"Dashboard [Jenkins]"` | Script console — RCE when unauthenticated |
| `http.favicon.hash:81586312` | Jenkins, branding-proof |
| `http.title:"Jenkins" "Manage Jenkins"` | Manage page visible without a login |
| `http.headers:"X-Jenkins"` | Version leak in the response header |
| `http.title:"Jupyter Notebook"` | Tokenless instance = code execution |
| `http.title:"Portainer"` | Docker UI, full container control |
| `http.title:"Rancher"` | Cluster manager |
| `http.title:"SonarQube"` | Public projects = source code |
| `http.title:"Nexus Repository Manager"` | Artifact repository |
| `http.title:"Artifactory"` | Same class |
| `http.title:"Tomcat Manager"` | WAR deployment |
| `http.title:"Webmin"` | Root-level admin, long CVE history |
| `http.title:"Zabbix"` | Monitoring; DB creds in the config |
| `http.title:"Netdata"` | Host metrics, routinely wide open |
| `http.favicon.hash:-1399433489` | Prometheus; `/api/v1/targets` |
| `http.title:"Consul by HashiCorp"` | Service registry, readable K/V store |
| `http.title:"RabbitMQ Management"` | Queue contents, message bodies |
| `http.title:"RabbitMQ Management" ssl:"RabbitMQ"` | Same over TLS |
| `http.title:"Apache Airflow"` | DAG source and stored connections |
| `http.title:"Metabase"` | BI tool wired into databases |
| `http.title:"Apache Superset"` | Same class |
| `http.title:"MinIO"` | Object storage console |
| `http.title:"Open WebUI"` | LLM front end, chat history |
| `http.title:"n8n"` | Workflow automation, third-party creds stored |
| `http.title:"Uptime Kuma"` | Status pages |
| `http.title:"Home Assistant"` | Home automation, device control |
| `http.title:"Node-RED"` | Flow editor; function nodes execute code |
| `http.title:"Rundeck"` | Job runner, scheduled commands |
| `http.title:"Traefik"` | Reverse proxy dashboard, routing map |
| `http.title:"Kubernetes Dashboard"` | Cluster control when tokenless |

---

## 🗄️ Databases & Data Stores

Many predate auth defaults or ship with auth off. Read the banner for `unauthorized`, `auth`, `readonly` before assuming anything.

| Query | What the hit gives you |
|:---|:---|
| `port:27017 "MongoDB over HTTP on the native driver port"` | Unauthenticated MongoDB |
| `product:MongoDB -"unauthorized"` | Mongo without auth |
| `port:9200 "You Know, for Search"` | Open Elasticsearch |
| `port:9200 "cluster_name"` | Elasticsearch with cluster fingerprint |
| `port:6379 product:Redis` | Redis — `INFO`, `KEYS *`, `CONFIG GET` |
| `port:11211 product:Memcached` | Cache dump via `stats items` |
| `port:5984 "Welcome"` | CouchDB admin party, `/_all_dbs` |
| `port:8086 "InfluxDB"` | Time-series database |
| `port:7474 "Neo4j"` | Graph database browser |
| `port:8529 "ArangoDB"` | Multi-model database |
| `port:28015 "RethinkDB"` | Admin console |
| `port:9042 "Cassandra"` | No auth by default |
| `port:2379 "etcd"` | Cluster state, frequently holds secrets |
| `port:5432 "PostgreSQL"` | Direct DB port |
| `port:3306 "MySQL"` | Direct DB port |
| `port:1433 "MSSQL"` | Direct DB port |
| `port:1521 "Oracle"` | Oracle listener |
| `port:5601 http.title:"Kibana"` | Index listing on the default port |
| `port:9000 "MinIO"` | S3-compatible API |
| `port:7001 "WebLogic"` | Java app server, historic RCE chains |

---

## 🚀 DevOps, CI/CD & Containers

Source control leaks code, CI leaks secrets, container APIs are straight RCE. Assume code execution and go verify.

| Query | What the hit gives you |
|:---|:---|
| `http.title:"GitLab"` | `/explore` lists projects, `/api/v4` more |
| `http.favicon.hash:1265477436` | GitLab, branding-proof |
| `http.title:"Gitea"` | Same class |
| `http.title:"Bitbucket"` | Repositories |
| `http.title:"Drone"` | Pipeline configuration |
| `http.title:"TeamCity"` | Build server |
| `http.favicon.hash:-1944119648` | TeamCity, branding-proof |
| `http.title:"Argo CD"` | GitOps; repo creds often plaintext |
| `http.title:"Concourse"` | CI server |
| `http.title:"Woodpecker"` | CI server |
| `port:2375 "Docker"` | Unauthenticated Docker API — `/containers`, `/images` |
| `port:2375 "+/version"` | API version endpoint |
| `port:2376 http.title:"Docker"` | Daemon over TLS |
| `http.title:"Docker Registry"` | Pull every image, then look inside |
| `port:6443 "kube-apiserver"` | Anonymous auth frequently enabled |
| `port:10250 "kubelet"` | `/pods` and `/exec` |
| `port:10255 "kubelet"` | Read-only kubelet port |
| `product:Kubernetes` | Broad cluster fingerprint |
| `port:8500 "Consul"` | Consul HTTP API |
| `port:8200 "Vault"` | Seal state at `/v1/sys/health` |
| `port:9411 "Zipkin"` | Trace data, internal service map |
| `port:3000 "Grafana"` | Grafana on its default port |
| `http.html:"Jenkins-Crumb"` | CSRF crumb page exposed |
| `http.title:"Apache Mesos"` | Scheduler UI |
| `port:8080 http.title:"Hadoop"` | Cluster UI |
| `port:9870 "NameNode"` | HDFS — browse the whole filesystem |
| `http.title:"SeaweedFS"` | Object store |

---

## 📂 File Exposure, NAS & Directory Listing

Point these at a target first. Directory listings and `.git` recover source without touching an app.

| Query | What the hit gives you |
|:---|:---|
| `http.title:"Index of /"` | Apache directory listing |
| `http.title:"Directory listing for"` | Same on other servers |
| `http.html:"Index of /.git"` | Full source recovery |
| `http.html:"Index of /.env"` | DB creds, API keys |
| `http.title:"Index of /backup"` | Backups |
| `port:21 "230 Login successful"` | Anonymous FTP accepted |
| `port:21 "anonymous"` | FTP advertising anonymous access |
| `product:vsftpd` | Version fingerprint for CVE correlation |
| `port:873 "@RSYNCD"` | rsync module listing, no auth |
| `port:2049 "NFS"` | World-readable exports |
| `product:Samba` | SMB shares |
| `http.title:"DiskStation"` | Synology DSM |
| `http.title:"QNAP"` | QNAP QTS, long CVE history |
| `http.title:"TrueNAS"` | NAS admin |
| `http.title:"OpenMediaVault"` | NAS admin |
| `http.title:"Nextcloud"` | Cloud storage |
| `http.title:"Seafile"` | File sync |
| `http.title:"Paperless"` | Scanned documents |

---

## 📹 Cameras, IoT & Media

Default creds are the norm. Web UI first, then the stream.

| Query | What the hit gives you |
|:---|:---|
| `http.title:"Network Camera"` | Generic IP camera |
| `product:"Hikvision IP Camera"` | Hikvision ISAPI |
| `http.html:"Netsurveillance"` | Hikvision web UI |
| `http.title:"DVR"` | DVR panel |
| `http.title:"NVR"` | NVR panel |
| `http.title:"Blue Iris"` | Windows NVR software |
| `http.html:"mjpg-streamer"` | Raw MJPEG, unauthenticated stream |
| `product:"GoAhead WebServer"` | Embedded server, huge IoT share |
| `http.title:"AXIS"` | Axis cameras |
| `port:37777 "Dahua"` | Dahua SDK port |
| `http.title:"webcamXP"` | Camera server |
| `http.title:"IPCam"` | Generic |
| `http.title:"Frigate"` | NVR web UI |
| `http.title:"ZoneMinder"` | Linux NVR |
| `http.title:"Shinobi"` | NVR UI |
| `port:554 "RTSP"` | RTSP banner |
| `http.title:"Reolink"` | Reolink cameras |
| `http.title:"Amcrest"` | Amcrest cameras |
| `http.title:"TP-LINK" "Camera"` | TP-Link cameras |
| `http.title:"Prusa"` | 3D printer control |

---

## 🛡️ Routers, Firewalls & VPN

Edge devices — admin panel plus firmware version for known CVEs.

| Query | What the hit gives you |
|:---|:---|
| `http.title:"RouterOS"` | MikroTik |
| `http.title:"MikroTik"` | MikroTik, alternate title |
| `http.title:"EdgeOS"` | Ubiquiti EdgeRouter |
| `http.title:"UniFi"` | Ubiquiti controller |
| `http.favicon.hash:-1199763420` | pfSense |
| `http.title:"OPNsense"` | OPNsense |
| `http.title:"FortiGate"` | Fortinet admin |
| `http.favicon.hash:-1028703694` | Fortinet |
| `http.title:"Sophos"` | Sophos XG |
| `http.title:"Cisco IOS"` | IOS web UI |
| `http.title:"ASUS" http.html:"router"` | ASUS home router |
| `http.title:"Zyxel"` | Zyxel gear |
| `http.title:"DrayTek"` | DrayTek |
| `http.title:"Aruba"` | Aruba access points |
| `http.title:"Ruckus"` | Ruckus access points |
| `http.title:"NETGEAR"` | Netgear |
| `http.title:"D-Link"` | D-Link |
| `http.title:"F5 BIG-IP"` | BIG-IP admin |
| `http.title:"Citrix Gateway"` | NetScaler VPN |
| `http.title:"GlobalProtect"` | Palo Alto VPN portal |
| `http.title:"Pulse Secure"` | Pulse VPN |
| `http.html:"/dana-na/"` | Pulse / Ivanti path fingerprint |
| `http.title:"SonicWall"` | SonicWall |
| `http.title:"VMware"` | vSphere / vCenter |
| `http.favicon.hash:1621371862` | vSphere |

---

## 🖥️ Remote Access

A direct path to a shell or desktop when creds are weak or absent.

| Query | What the hit gives you |
|:---|:---|
| `port:3389 product:"Remote Desktop"` | RDP |
| `port:5900 "RFB"` | VNC — no password is alarmingly common |
| `http.title:"noVNC"` | Browser VNC gateway |
| `http.title:"Guacamole"` | Apache Guacamole gateway |
| `port:4711 "Apache Guacamole"` | guacd backend |
| `http.title:"MeshCentral"` | Remote management panel |
| `port:22 product:"OpenSSH"` | SSH version fingerprint |
| `port:23 "Telnet"` | Telnet, plaintext |
| `http.title:"Tailscale"` | Tailscale admin console |
| `http.title:"Shell In A Box"` | Web shell |

---

## 🖨️ Printers & Telephony

Printers leak job history via PJL. PBX panels allow extension enumeration and often expose call recordings.

| Query | What the hit gives you |
|:---|:---|
| `port:9100 "PJL"` | Raw print port, `@PJL INFO STATUS` |
| `http.title:"CUPS"` | CUPS admin |
| `product:CUPS` | CUPS banner |
| `http.html:"HP LaserJet"` | HP embedded web server |
| `http.favicon.hash:905744673` | HP EWS |
| `http.title:"Xerox"` | Xerox CentreWare |
| `http.title:"RICOH"` | Ricoh WIM |
| `http.title:"Brother"` | Brother printer |
| `port:5060 "SIP"` | Extension and user enumeration |
| `http.title:"FreePBX"` | Call recordings often unauthenticated |
| `http.title:"3CX"` | 3CX PBX |
| `http.title:"Asterisk"` | Asterisk |

---

## 🏭 Industrial, SCADA & Building Systems

Mostly no authentication at all — the protocols never had any.

| Query | What the hit gives you |
|:---|:---|
| `port:502 "Modbus"` | Read/write PLC registers |
| `product:Modbus` | Broad fingerprint |
| `port:102 "S7"` | Siemens S7 |
| `http.title:"Siemens"` | Siemens HMI |
| `http.title:"SCADA"` | Generic SCADA panel |
| `http.title:"Ignition Gateway"` | Inductive Automation |
| `http.title:"Niagara"` | Tridium / TAC |
| `port:47808 "BACnet"` | Building automation |
| `port:20000 "DNP3"` | Utility protocol |
| `http.title:"HMI"` | Generic HMI panel |

---

## 🧱 Web Server Leftovers & Stack Fingerprints

Stock pages and debug endpoints — proof nobody configured the box.

| Query | What the hit gives you |
|:---|:---|
| `http.title:"phpinfo()"` | Full config, absolute paths, modules |
| `http.html:"phpinfo()"` | Same, body match |
| `http.title:"Welcome to nginx!"` | Untouched nginx default page |
| `http.html:"Test Page for the Apache HTTP Server"` | Untouched Apache default page |
| `http.title:"Apache2 Ubuntu Default Page"` | Untouched Ubuntu host |
| `http.title:"IIS Windows Server"` | Stock IIS page |
| `http.html:"Whitelabel Error Page"` | Spring Boot — probe `/actuator` |
| `http.title:"XAMPP"` | XAMPP welcome page |
| `http.title:"Swagger UI"` | API docs, then call endpoints live |
| `http.html:"swagger-ui.html"` | Same, path match |
| `http.html:"graphiql"` | GraphQL introspection |
| `server:"nginx" http.title:"Default"` | Default vhost on a real hostname |
| `http.component:"WordPress"` | CMS fingerprint |
| `http.html:"wp-content/plugins"` | Plugin paths, version comparison |
| `http.component:"Drupal"` | Drupal fingerprint |
| `http.html:"Joomla"` | Joomla fingerprint |
| `http.html:"/owa/"` | Outlook Web Access |
| `http.title:"Exchange"` | Exchange — ProxyShell / ProxyLogon surface |
| `http.headers:"X-Powered-By: PHP"` | PHP header leak |

---

## 🐞 Vulnerability-Tagged Queries

> **Paid or API membership required.** These read Shodan's own detection data, which is wrong in *both* directions. Cross-check every hit against the real advisory. A lead, never a verdict.

| Query | CVE |
|:---|:---|
| `vuln:CVE-2021-44228` | Log4Shell |
| `vuln:CVE-2021-44228 -http.title:"Login"` | Log4Shell, less login noise |
| `vuln:CVE-2022-22965` | Spring4Shell |
| `vuln:CVE-2021-34473` | ProxyShell |
| `vuln:CVE-2021-26855` | ProxyLogon |
| `vuln:CVE-2022-26134` | Confluence OGNL injection |
| `vuln:CVE-2022-1388` | F5 iControl REST auth bypass |
| `vuln:CVE-2023-4966` | CitrixBleed |
| `vuln:CVE-2023-34362` | MOVEit |
| `vuln:CVE-2024-3400` | PAN-OS command injection |
| `vuln:CVE-2021-21972` | vCenter arbitrary file upload |
| `vuln:CVE-2023-46604` | ActiveMQ OpenWire RCE |
| `vuln:CVE-2024-1709` | ScreenConnect auth bypass |
| `vuln:CVE-2019-0708` | BlueKeep |
| `vuln:CVE-2020-1472` | Zerologon |
| `vuln:CVE-2021-43798` | Grafana path traversal |
| `has_vuln:true http.title:"Grafana"` | Grafana with any known CVE |
| `vuln:CVE-2024-23897` | Jenkins CLI file read |
| `vuln:CVE-2023-22515` | Confluence privilege escalation |
| `vuln:CVE-2022-0185` | Linux kernel container escape |

---

## 🔐 TLS & Header Oddities

> `ssl.cert.*` filters need a paid membership.

Expired and self-signed certs mean a box that answers but isn't maintained.

| Query | What the hit gives you |
|:---|:---|
| `ssl.cert.expired:true` | Expired certificate |
| `ssl.cert.expired:true http.status:200` | Expired cert, still serving |
| `ssl.cert.self_signed:true http.status:200` | Internal box on the public internet |
| `ssl.version:"TLSv1"` | Legacy TLS still offered |
| `ssl.version:"TLSv1.1"` | Legacy TLS still offered |
| `ssl.cert.subject.cn:"localhost"` | Never properly configured |
| `ssl.cert.subject.cn:"*.local"` | Internal naming scheme leaked |
| `ssl.cert.subject.cn:"admin"` | Hostname states its purpose |
| `ssl.cert.issuer.cn:"Let's Encrypt" http.title:"Admin"` | Admin panel behind LE |
| `ssl:"jenkins"` | Certificate text names the product |

---

## 🧪 Triage Workflow

Cheap and rich first, expensive and ambiguous last:

1. Directory listing, `.git`, `.env`
2. Stock default pages — nobody watches these
3. Unauthenticated admin panels
4. Databases on native ports — read the auth state in the banner
5. `vuln:` tags — always verify independently

Per hit, before touching it:

```bash
curl -skI https://target/           # status, server, cert
curl -sk  https://target/robots.txt # paths the owner admitted to
dig +short target                   # is it even theirs
```

Sections that **must** be scoped before paging: `Index of /`, `port:9200`, `vuln:CVE-2021-44228`, `ssl.cert.expired:true`.

---

## ⚠️ Important Notes

- Shodan indexes observations; results go stale. Verify before believing.
- Filter availability differs by product, dataset and account tier — a Search filter may not exist in Trends.
- `vuln:` and `has_vuln:` are heuristic tags, not confirmations.
- Version and banner matches never prove exploitability; check config, patch level and applicability.
- Favicon hashes drift between builds — recompute on zero hits.
- Keep API keys in environment variables, never committed.
- Discovery queries are passive. Verification requests are not — stay shallow unless you have clearance.

---

## 📚 Further Reading

| Resource | Purpose |
|:---|:---|
| [Shodan Search Filters](https://www.shodan.io/search/filters) | Live filter reference |
| [Search Query Fundamentals](https://help.shodan.io/the-basics/search-query-fundamentals) | Syntax and filter behavior |
| [Shodan Book: Query Syntax](https://book.shodan.io/getting-started/query-syntax/) | Multi-filter composition |
| [Shodan REST API](https://developer.shodan.io/api) | Programmatic use, filter discovery |
| [Shodan Datapedia](https://datapedia.shodan.io/) | Banner fields and metadata |
| [Filter discovery endpoint](https://api.shodan.io/shodan/host/search/filters) | Authoritative filter list for your key |

---

<p align="center">
  <sub>Built for learning, OSINT, defensive security, and authorized attack-surface discovery.</sub>
</p>
