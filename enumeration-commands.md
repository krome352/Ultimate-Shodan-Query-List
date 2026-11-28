# 🧪 Service Enumeration Command Reference

> Companion to the [Shodan query masterlist](shodan-queries.md). Every command below is tagged by how much it touches the host: read-only, read-only-but-loud, state-changing, or lockout-risky. Sections are keyed to the Shodan query that surfaces the host, so you can move from a hit straight to the right probe.

![Shodan](https://img.shields.io/badge/Pairs%20With-Query%20Masterlist-1f6feb?style=for-the-badge)
![Markdown](https://img.shields.io/badge/Format-GitHub%20Markdown-181717?style=for-the-badge)
![Mode](https://img.shields.io/badge/Default-Read%20Only-238636?style=for-the-badge)
![Risk](https://img.shields.io/badge/Marked-Per%20Command-bf8700?style=for-the-badge)

---

## 📑 Table of Contents

- [Marker Legend](#-marker-legend)
- [Ground Rules](#-ground-rules)
- [Noise Budget](#-noise-budget)
- [HTTP & Web Surface](#-http--web-surface)
- [Admin Panels & Dashboards](#-admin-panels--dashboards)
- [Databases & Data Stores](#-databases--data-stores)
- [File Services & Object Storage](#-file-services--object-storage)
- [Remote Access](#-remote-access)
- [Mail & DNS](#-mail--dns)
- [Directory Services](#-directory-services)
- [SNMP](#-snmp)
- [Cameras & Streaming](#-cameras--streaming)
- [Printers](#-printers)
- [Industrial & Building Systems](#-industrial--building-systems)
- [Containers & Orchestration](#-containers--orchestration)
- [Source Control & CI](#-source-control--ci)
- [Where Enumeration Stops](#-where-enumeration-stops)
- [Important Notes](#-important-notes)

---

## 🎯 Marker Legend

Every command carries exactly one marker. Read it before you run it.

| Marker | Meaning | What it costs the target |
|:---:|:---|:---|
| 🟢 `RO` | Read-only | A handful of packets. Nobody notices. |
| 🟡 `RO!` | Read-only but **loud** | Hundreds to thousands of requests, or a blocking command. Visible in logs, possibly in a SIEM. |
| 🟠 `WR` | Changes state | Writes a key, sets a config value, mounts, sends mail. Assume it persists. |
| 🔴 `LK` | Authenticates | Any credential is submitted. Wrong guesses can lock an account, so count them. |

**The distinction that matters:** `RO` and `RO!` differ in volume, not in effect. `WR` and `LK` differ from both because the target is now different afterwards.

---

## ⚖️ Ground Rules

**Rate before breadth.** Default everything to boring, escalate only when nobody complains:

```bash
nmap -T2 --max-rate 200 -p 22,80,443 TARGET    # polite starting point
nmap -T4 --max-rate 1000 -p- TARGET            # only when you're clear to be noisy
```

**Identify yourself** unless you have a reason not to. Some admins grep logs for it before deciding whether to block you:

```bash
curl -A "recon/1.0 (+your-handle)" -sk https://TARGET/
```

**Always `-sV` with `-sT`** on untrusted paths. `-sS` needs raw socket privileges and silently degrades to a full connect when it lacks them — you'll get different timing and sometimes different results.

**Never run `--script vuln` blind.** It's dozens of scripts, several of which are intrusive, and `vuln` category includes brute-forcers on some hosts.

**Cap your own output.** `| tee` into a file per target, or you'll lose the one result that mattered.

---

## 📊 Noise Budget

Rough packets-per-host, so you can pick without guessing.

| Tool / mode | Relative noise | Notes |
|:---|:---|:---|
| `dig`, `host` | Negligible | Single query |
| `openssl s_client`, `ssh-keyscan` | Negligible | One handshake |
| `curl` single request | Negligible | One request |
| `nmap -T2` top-100 ports | Low | |
| `nmap -sV` | Low–medium | Version probes, several per port |
| `nmap --script` (safe only) | Medium | |
| `nmap -p- -T4` | High | 65k probes |
| `ffuf`, `feroxbuster` | High | Thousands of requests |
| `nuclei` full template set | Very high | Hundreds per host |
| `enum4linux-ng -A`, `testssl.sh` | Very high | Deep, sequential, slow |
| `*-brute` NSE scripts | Very high + `LK` | Add real credential attempts |

---

## 🌐 HTTP & Web Surface

Discovery: any `http.title:` / `http.html:` query, or an open `port:80/443/8080`.

| Command | Mode | What it returns |
|:---|:---:|:---|
| `curl -skI https://TARGET/ -A "recon/1.0"` | 🟢 | Status, `Server`, `X-Powered-By`, redirect chain |
| `curl -sk https://TARGET/robots.txt` | 🟢 | Paths the owner admitted to |
| `curl -sk https://TARGET/sitemap.xml` | 🟢 | Same, often richer |
| `curl -sk https://TARGET/.well-known/security.txt` | 🟢 | Contact, and whether they run a bounty |
| `curl -sk -o /dev/null -w "%{http_code} %{size_download}\n" https://TARGET/x` | 🟢 | Status and size without the body |
| `curl -sk https://TARGET/favicon.ico -o fav.ico` | 🟢 | Hash it and match against product databases |
| `openssl s_client -connect TARGET:443 -servername TARGET` | 🟢 | Full cert chain, SANs, expiry, TLS version |
| `whatweb -a 1 https://TARGET` | 🟢 | CMS, framework, headers |
| `whatweb -a 3 https://TARGET` | 🟡 | Same, hundreds of probes |
| `httpx -u https://TARGET -status-code -title -tech-detect -web-server -silent` | 🟢 | Normalized fingerprint |
| `testssl.sh --quiet https://TARGET` | 🟡 | Every TLS weakness in one run |
| `nmap -p443 --script http-headers,http-security-headers,http-title TARGET` | 🟢 | Header set, missing security headers |
| `nmap -p443 --script http-enum TARGET` | 🟡 | Common paths from the default list |
| `ffuf -u https://TARGET/FUZZ -w list.txt -t 20 -mc all -fc 404` | 🟡 | Directory and file brute force |
| `nuclei -u https://TARGET -rl 40 -severity info,low` | 🟡 | Info-tier template matches |

```bash
# Comparison trick: a real 403 and a real 404 differ in size
for p in admin api backup .git; do
  curl -sk -o /dev/null -w "$p %{http_code} %{size_download}\n" "https://TARGET/$p"
done
```

---

## 🛠️ Admin Panels & Dashboards

Discovery: the corresponding `http.title:` query. These are the highest-value section — unauthenticated means the read endpoints below just answer.

**Grafana** — `http.title:"Grafana"`

| Command | Mode | What it returns |
|:---|:---:|:---|
| `curl -s https://TARGET/api/health` | 🟢 | Version and DB state, no auth |
| `curl -s https://TARGET/metrics` | 🟡 | Full Prometheus dump, huge |
| `curl -s https://TARGET/api/dashboards/home` | 🔴 | Dashboard list, may need a session |
| `curl -s https://TARGET/api/datasources` | 🔴 | Datasource config, often with creds |

**Jenkins** — `http.title:"Dashboard [Jenkins]"`

| Command | Mode | What it returns |
|:---|:---:|:---|
| `curl -s "https://TARGET/api/json?tree=jobs[name]"` | 🟢 | Job inventory |
| `curl -s https://TARGET/crumbIssuer/api/json` | 🟢 | CSRF crumb, proves the API is live |
| `curl -s https://TARGET/asynchPeople/` | 🟢 | User list |
| `curl -s https://TARGET/job/NAME/lastBuild/consoleText` | 🟢 | Build log, frequently contains secrets |
| `curl -s https://TARGET/script` | 🔴 | Groovy console (`GET` is read; a POST executes) |

**Kibana / Elastic front end** — `http.title:"Kibana"`

| Command | Mode | What it returns |
|:---|:---:|:---|
| `curl -s https://TARGET/_cluster/health?pretty` | 🟢 | Shard and node state |
| `curl -s https://TARGET/_cat/indices?v` | 🟢 | Every index and its doc count |
| `curl -s https://TARGET/_cat/nodes?v` | 🟢 | Node inventory |
| `curl -s "https://TARGET/_search?size=1&pretty=true"` | 🟡 | Sample documents across indices |

**Jupyter** — `http.title:"Jupyter Notebook"`

| Command | Mode | What it returns |
|:---|:---:|:---|
| `curl -s https://TARGET/api` | 🟢 | Server metadata and version |
| `curl -s https://TARGET/api/kernels` | 🟢 | Running kernels, exposed notebooks |
| `curl -s https://TARGET/api/contents` | 🟢 | Directory listing when tokenless |

**Others**

| Command | Mode | What it returns |
|:---|:---:|:---|
| `curl -s http://TARGET:9000/api/status` — Portainer | 🟢 | Auth state, version |
| `curl -s http://TARGET:9000/api/endpoints` — Portainer | 🟢 | Connected Docker hosts |
| `curl -s http://TARGET:8500/v1/agent/self` — Consul | 🟢 | Node config, DC name |
| `curl -s http://TARGET:8500/v1/catalog/services` — Consul | 🟢 | Service inventory |
| `curl -s "http://TARGET:2379/v2/keys/?recursive=true"` — etcd | 🟡 | Whole key tree |
| `curl -s http://TARGET:8200/v1/sys/health` — Vault | 🟢 | Seal status, version |
| `curl -s http://TARGET:9090/api/v1/targets` — Prometheus | 🟢 | Scrape targets, internal hostnames |
| `curl -s http://TARGET:15672/api/overview` — RabbitMQ | 🔴 | Queue and node overview |
| `curl -s http://TARGET:9000/minio/health/live` — MinIO | 🟢 | Liveness only |
| `curl -s http://TARGET:19999/api/v1/info` — Netdata | 🟢 | Host identity, OS, uptime |
| `curl -s http://TARGET/flows` — Node-RED | 🟢 | Whole flow graph, creds referenced by name |
| `curl -s http://TARGET/api/v1/dags` — Airflow | 🟢 | DAG inventory |
| `curl -s http://TARGET/api/rawdata` — Traefik | 🟢 | Routing table, backend hosts |
| `curl -s http://TARGET/api/system/status` — SonarQube | 🟢 | Version and health |
| `curl -s http://TARGET/api/projects/search` — SonarQube | 🟢 | Public project list |
| `curl -s http://TARGET/service/rest/v1/repositories` — Nexus | 🟢 | Repo list, often anonymous |
| `curl -s http://TARGET/artifactory/api/repositories` — Artifactory | 🟢 | Same |

`/api/...` reads are `GET` and non-destructive, but many panels require a session — hence `LK`. The line to watch: any `POST` to `/api/...` is a write.

---

## 🗄️ Databases & Data Stores

Discovery: the corresponding `port:` + banner query. Read the banner for `unauthorized` / `auth` / `readonly` first — it tells you which of these will work.

**Redis** — `port:6379 product:Redis`

| Command | Mode | Notes |
|:---|:---:|:---|
| `redis-cli -h TARGET --no-auth-warning PING` | 🟢 | `PONG` = no auth |
| `redis-cli -h TARGET --no-auth-warning INFO` | 🟢 | Version, role, keyspace, config path |
| `redis-cli -h TARGET --no-auth-warning DBSIZE` | 🟢 | Key count, cheap |
| `redis-cli -h TARGET --no-auth-warning "CONFIG GET *"` | 🟢 | Full config including `dir`, `requirepass` |
| `redis-cli -h TARGET --no-auth-warning --scan --count 200` | 🟢 | Cursor-based, safe on big DBs |
| `redis-cli -h TARGET --no-auth-warning "KEYS *"` | 🟡 | Blocks on large keyspaces — prefer `--scan` |
| `redis-cli -h TARGET --no-auth-warning MONITOR` | 🟡 | Live command stream, run 30s then Ctrl-C |
| `redis-cli -h TARGET --no-auth-warning "CONFIG SET save \"\""` | 🟠 | Disables persistence until restart |
| `redis-cli -h TARGET --no-auth-warning SLAVEOF NO ONE` | 🟠 | Promotes a replica, changes topology |

**MongoDB** — `port:27017`

| Command | Mode | Notes |
|:---|:---:|:---|
| `mongosh "mongodb://TARGET:27017/?directConnection=true" --quiet --eval 'db.adminCommand({listDatabases:1})'` | 🟢 | Database names and sizes |
| `--eval 'db.getCollectionNames()'` | 🟢 | Collections |
| `--eval 'db.users.findOne()'` | 🟢 | Sample doc, reveals schema |
| `--eval 'db.users.countDocuments()'` | 🟡 | Full scan on big collections |
| `nmap -p27017 --script mongodb-info,mongodb-databases TARGET` | 🟢 | Same data via NSE, no client needed |

**Elasticsearch** — `port:9200`

| Command | Mode | Notes |
|:---|:---:|:---|
| `curl -s http://TARGET:9200/` | 🟢 | Version, cluster name, Lucene version |
| `curl -s http://TARGET:9200/_cluster/health?pretty` | 🟢 | Shard state |
| `curl -s http://TARGET:9200/_cat/indices?v` | 🟢 | Indices and doc counts |
| `curl -s "http://TARGET:9200/_search?size=1&pretty=true"` | 🟡 | Cross-index sample |
| `curl -s http://TARGET:9200/INDEX/_mapping?pretty` | 🟡 | Full field map, large |

**CouchDB** — `port:5984`

| Command | Mode | Notes |
|:---|:---:|:---|
| `curl -s http://TARGET:5984/_all_dbs` | 🟢 | Database list |
| `curl -s "http://TARGET:5984/DB/_all_docs?limit=10"` | 🟢 | Doc IDs |
| `curl -s http://TARGET:5984/_node/_local/_config` | 🔴 | Full config with secrets; needs admin |

**Memcached** — `port:11211`

| Command | Mode | Notes |
|:---|:---:|:---|
| `stats` (via `nc TARGET 11211`) | 🟢 | Version, uptime, hit ratio |
| `stats items` / `stats slabs` | 🟢 | Slab layout, hints at key sizes |
| `flush_all` | 🟠 | Empties the cache; apps survive, but cold |

**Relational** — all `LK`, one wrong password three times can lock the role

| Command | Mode | Notes |
|:---|:---:|:---|
| `psql -h TARGET -U postgres -c '\l'` | 🔴 | Database list |
| `psql -h TARGET -U postgres -c '\dt'` | 🔴 | Tables after connecting |
| `mysql -h TARGET -u root -p -e 'show databases'` | 🔴 | Database list |
| `sqlcmd -S TARGET -U sa -P PASS -Q "SELECT name FROM sys.databases"` | 🔴 | Database list |
| `cqlsh TARGET -e "describe keyspaces"` | 🔴 | Cassandra keyspaces |

`tnscmd10g status` (Oracle) is 🟢 — the listener answers without credentials.

---

## 📂 File Services & Object Storage

Discovery: `port:21`, `product:Samba`, `port:2049`, `port:873`, `http.title:"MinIO"`.

**FTP**

| Command | Mode | Notes |
|:---|:---:|:---|
| `curl -s --user anonymous: ftp://TARGET/` | 🟢 | Anonymous listing attempt |
| `nmap -p21 --script ftp-anon,ftp-syst TARGET` | 🟢 | Anonymous flag, then `STAT` |
| `nmap -p21 --script ftp-proftpd-backdoor TARGET` | 🟢 | Version-specific probe |
| `wget -r ftp://anonymous:@TARGET/ --no-passive` | 🟡 | Recursive mirror, pulls everything |

**SMB**

| Command | Mode | Notes |
|:---|:---:|:---|
| `smbclient -L //TARGET -N` | 🟢 | Share list via null session |
| `smbclient //TARGET/share -N` | 🟢 | Browse a null-accessible share |
| `smbclient //TARGET/share -c 'recurse; ls' -N` | 🟡 | Full recursive listing |
| `netexec smb TARGET -u '' -p '' --shares` | 🟢 | Null-session share enum |
| `netexec smb TARGET -u guest -p '' --shares` | 🟢 | Guest variant |
| `smbmap -H TARGET` | 🟢 | Share permissions in one table |
| `enum4linux-ng -A TARGET` | 🟡 | Users, groups, shares, policy — deeply sequential |

**NFS**

| Command | Mode | Notes |
|:---|:---:|:---|
| `showmount -e TARGET` | 🟢 | Exported paths and allow-lists |
| `nmap -p111 --script nfs-showmount,nfs-ls TARGET` | 🟢 | Same over RPC |
| `mount -o ro,nolock TARGET:/export /mnt/x` | 🟠 | Local mount; `ro` keeps it read-only |

**rsync** — `port:873`

| Command | Mode | Notes |
|:---|:---:|:---|
| `rsync rsync://TARGET/` | 🟢 | Module list |
| `rsync rsync://TARGET/module/ --list-only` | 🟢 | Files inside a module |
| `nmap -p873 --script rsync-list-modules TARGET` | 🟢 | Same via NSE |

**S3 / MinIO** — `port:9000 "MinIO"`

| Command | Mode | Notes |
|:---|:---:|:---|
| `curl -s http://TARGET:9000/` | 🟢 | Bucket list on misconfigured instances |
| `aws s3 ls --endpoint-url http://TARGET:9000 --no-sign-request` | 🟢 | Same with the AWS client, anonymous |
| `curl -s http://TARGET:5000/v2/_catalog` | 🟢 | Docker registry repo list |

Pull operations (`skopeo copy`, `docker pull`) write nothing remotely, but fill your disk — treat as 🟡.

---

## 🖥️ Remote Access

**RDP**

| Command | Mode | Notes |
|:---|:---:|:---|
| `nmap -p3389 --script rdp-ntlm-info TARGET` | 🟢 | Hostname, domain, OS build — no auth |
| `nmap -p3389 --script rdp-enum-encryption TARGET` | 🟢 | NLA and protocol level |
| `xfreerdp /v:TARGET /cert:ignore` | 🔴 | Connects; credential prompt |

**VNC** — `port:5900 "RFB"`

| Command | Mode | Notes |
|:---|:---:|:---|
| `nmap -p5900 --script vnc-info TARGET` | 🟢 | Security types offered — `None` means no password |
| `nmap -p5900 --script realvnc-auth-bypass TARGET` | 🟢 | Historic bypass check |
| `vncviewer TARGET::5900` | 🔴 | Connects |

**SSH**

| Command | Mode | Notes |
|:---|:---:|:---|
| `ssh-keyscan -T 5 TARGET` | 🟢 | Host key, offline-analyzable |
| `nmap -p22 --script ssh-hostkey TARGET` | 🟢 | Same, with fingerprints |
| `ssh-audit TARGET` | 🟢 | KEX, ciphers, MACs, known weaknesses |
| `ssh -o PreferredAuthentications=none -o StrictHostKeyChecking=no user@TARGET` | 🟢 | Auth methods without submitting a password |
| `nmap -p22 --script ssh-auth-methods --script-args="ssh.user=root" TARGET` | 🟢 | Same via NSE |
| `ssh user@TARGET` | 🔴 | Interactive session |

`PreferredAuthentications=none` is the trick worth remembering: you learn whether password auth is even offered without spending an attempt.

**Telnet / WinRM**

| Command | Mode | Notes |
|:---|:---:|:---|
| `nc -w 5 TARGET 23` | 🟢 | Banner, sometimes a `login:` prompt |
| `nmap -p23 --script telnet-ntlm-info TARGET` | 🟢 | Version and OS leak |
| `nmap -p5985,5986 --script http-ntlm-info TARGET` | 🟢 | WinRM host identity |
| `curl -s http://TARGET:5985/wsman` | 🟢 | 405 or 401 = endpoint alive |

---

## 📧 Mail & DNS

**SMTP** — `port:25`

| Command | Mode | Notes |
|:---|:---:|:---|
| `nc -w 5 TARGET 25` then `EHLO x` `QUIT` | 🟢 | Banner, extensions, auth methods |
| `nmap -p25 --script smtp-commands TARGET` | 🟢 | Same as above |
| `nmap -p25 --script smtp-ntlm-info TARGET` | 🟢 | Exchange/Windows identity |
| `smtp-user-enum -M VRFY -U users.txt -t TARGET` | 🟡 | Enumerates valid mailboxes, one line per user |
| `nmap -p25 --script smtp-open-relay TARGET` | 🟠 | Actually **sends** a test message |

**IMAP / POP3**

| Command | Mode | Notes |
|:---|:---:|:---|
| `openssl s_client -connect TARGET:993` then `a1 CAPABILITY` | 🟢 | Capabilities, auth mechanisms |
| `nmap -p143 --script imap-capabilities TARGET` | 🟢 | Same |
| `nmap -p110 --script pop3-capabilities TARGET` | 🟢 | POP3 capabilities |

**DNS**

| Command | Mode | Notes |
|:---|:---:|:---|
| `dig @TARGET CH TXT version.bind` | 🟢 | Server software version |
| `dig @TARGET example.com AXFR` | 🟢 | Full zone transfer, if permitted |
| `nmap -p53 --script dns-zone-transfer --script-args dns-zone-transfer.domain=example.com TARGET` | 🟢 | Same via NSE |
| `dnsrecon -d example.com -t std` | 🟡 | Record sweep |

---

## 📇 Directory Services

`port:389 "LDAP"` — a root DSE read is anonymous and harmless; a full subtree search is not.

| Command | Mode | Notes |
|:---|:---:|:---|
| `ldapsearch -x -H ldap://TARGET -s base -b ""` | 🟢 | Root DSE: naming contexts, supported controls |
| `nmap -p389 --script ldap-rootdse TARGET` | 🟢 | Same |
| `ldapsearch -x -H ldap://TARGET -b "dc=example,dc=com" "(objectClass=*)"` | 🟡 | Full subtree, thousands of entries |
| `nmap -p389 --script ldap-search TARGET` | 🟡 | Same via NSE |

---

## 📡 SNMP

`product:SNMP` / `port:161`. Community string `public` is still the default on more devices than it should be.

| Command | Mode | Notes |
|:---|:---:|:---|
| `snmpwalk -v2c -c public TARGET 1.3.6.1.2.1.1` | 🟢 | `sysDescr`, `sysName`, uptime — 8 OIDs |
| `nmap -sU -p161 --script snmp-sysdescr TARGET` | 🟢 | Same |
| `snmpwalk -v2c -c public TARGET` | 🟡 | Entire MIB tree, tens of thousands of lines |
| `snmpbulkwalk -v2c -c public TARGET` | 🟡 | Faster, same volume |
| `onesixtyone -c communities.txt TARGET` | 🟡 | Community-string sweep |
| `snmpset -v2c -c public TARGET OID s "value"` | 🟠 | Writes a value |

Pipe through `| head -200` or you'll dump megabytes into the terminal.

---

## 📹 Cameras & Streaming

`http.title:"Network Camera"`, `port:554 "RTSP"`.

| Command | Mode | Notes |
|:---|:---:|:---|
| `nmap -p80 --script http-title TARGET` | 🟢 | Confirms the web UI |
| `curl -sk http://TARGET/ISAPI/System/status` — Hikvision | 🟢 | Device status, sometimes unauthenticated |
| `curl -sk --digest -u admin:PASS "http://TARGET/ISAPI/System/deviceInfo"` | 🔴 | Full device identity |
| `nmap -p554 --script rtsp-methods TARGET` | 🟢 | Allowed RTSP methods |
| `ffprobe -rtsp_transport tcp rtsp://TARGET:554/Streaming/Channels/101` | 🟢 | Stream codec, resolution — decodes one frame |
| `curl -s -X POST http://TARGET/onvif/device_service -H 'Content-Type: application/soap+xml' -d @getdev.xml` | 🟢 | ONVIF device info (SOAP POST, but read-only) |

Hikvision paths worth trying on a confirmed ISAPI host: `/ISAPI/System/deviceInfo`, `/ISAPI/Streaming/channels`. Dahua answers similar questions on `/cgi-bin/magicBox.cgi?action=getDeviceType`.

---

## 🖨️ Printers

`port:9100 "PJL"`, `http.title:"CUPS"`.

| Command | Mode | Notes |
|:---|:---:|:---|
| `nc -w 3 TARGET 9100` then `@PJL INFO STATUS` | 🟢 | Printer state, error codes |
| `@PJL INFO CONFIG` / `@PJL INFO ID` | 🟢 | Model, memory, tray config |
| `nmap -p631 --script http-title TARGET` | 🟢 | CUPS or IPP detection |
| `curl -s http://TARGET/printers/` | 🟢 | CUPS queue list |
| `ipptool -tv ipp://TARGET/ipp/print get-printer-attributes.test` | 🟢 | Full IPP attributes |
| `nmap -p161 --script snmp-printers TARGET` | 🟡 | Toner, page counts, serial via SNMP |

PJL is read-only as long as you stay on `INFO`. `@PJL ENTER LANGUAGE` starts a job — that's 🟠.

---

## 🏭 Industrial & Building Systems

`port:502`, `port:102`, `port:47808`, `port:20000`. Almost no auth anywhere, which is the entire problem.

| Command | Mode | Notes |
|:---|:---:|:---|
| `nmap -p502 --script modbus-discover TARGET` | 🟡 | Slave IDs and device identity; NSE files it under `intrusive` |
| `modpoll -m tcp -a 1 -r 1 -c 10 TARGET` | 🟢 | Reads 10 registers starting at 1 |
| `nmap -p102 --script s7-info TARGET` | 🟢 | Module type, order number, firmware, plant name |
| `nmap -sU -p47808 --script bacnet-info TARGET` | 🟢 | BACnet device identity object |
| `nmap -p20000 --script dnp3-info TARGET` | 🟢 | Link-layer and device attributes |
| `nmap -p44818 --script enip-info TARGET` | 🟢 | EtherNet/IP identity |

Modbus writes are where the risk jumps: `modpoll -m tcp -a 1 -r 100 TARGET 1` writes a coil, and on a live plant that can move an actuator. Test on a read first, always.

---

## 🐳 Containers & Orchestration

`port:2375 "Docker"`, `port:10250 "kubelet"`, `port:6443 "kube-apiserver"`.

| Command | Mode | Notes |
|:---|:---:|:---|
| `curl -s http://TARGET:2375/version` | 🟢 | Daemon version and API level |
| `curl -s http://TARGET:2375/info` | 🟢 | Host OS, kernel, runtime, container count |
| `curl -s http://TARGET:2375/containers/json` | 🟢 | Running containers, images, ports |
| `curl -s http://TARGET:2375/images/json` | 🟢 | Image inventory |
| `curl -s http://TARGET:2375/volumes` | 🟢 | Named volumes, host paths |
| `curl -sk https://TARGET:10250/pods` | 🟢 | Every pod spec on the node |
| `curl -sk https://TARGET:10250/healthz` | 🟢 | Liveness |
| `curl -sk https://TARGET:6443/version` | 🟢 | API server version |
| `curl -sk https://TARGET:6443/api/v1/namespaces` | 🟢 | Namespaces, when anonymous auth is on |
| `docker -H tcp://TARGET:2375 ps` | 🟢 | Same as the curl, nicer output |

State-changing here is: `docker -H tcp://TARGET:2375 run`, `... start/stop`, and kubelet `/exec` — each one leaves a container behind or kills a running one.

---

## 📦 Source Control & CI

`.git` exposure is the highest-yield read in this whole file.

| Command | Mode | Notes |
|:---|:---:|:---|
| `curl -s https://TARGET/.git/HEAD` | 🟢 | Proves a live repo directory |
| `curl -s https://TARGET/.git/config` | 🟢 | Remote URLs, sometimes embedded creds |
| `curl -s https://TARGET/.env` | 🟢 | DB passwords, API keys |
| `curl -s https://TARGET/docker-compose.yml` | 🟢 | Service topology and secrets |
| `git-dumper https://TARGET/.git/ out/` | 🟡 | Reconstructs the entire working tree |
| `curl -s "https://TARGET/api/v4/projects?per_page=20"` — GitLab | 🟢 | Project list, public visibility |
| `curl -s https://TARGET/explore/projects` — GitLab | 🟢 | Same, HTML |
| `curl -s "https://TARGET/api/json?tree=jobs[name,url]"` — Jenkins | 🟢 | Build jobs |
| `curl -s http://TARGET/api/v1/applications` — Argo CD | 🟢 | App inventory, repo references |

After a `git-dumper`, `git log` then `git grep -i "password\|secret\|token"` beats reading files one at a time.

---

## 🛑 Where Enumeration Stops

This file deliberately ends at reading. The next stage is exploitation, and it starts when one of these becomes true:

- A `RO` check returned actual data (a bucket listing, a document, a config) — you're past enumeration the moment you start *reading content* rather than *confirming access*.
- You supply a credential. `LK` is the boundary marker for a reason: `xfreerdp /v:` is a login, and a login is a small commitment.
- A `WR` command ran. `CONFIG SET`, `flush_all`, `SLAVEOF NO ONE` — the host is now different and someone else's state may depend on it.
- Industrial writes. Register and coil writes on a live plant move physical things.
- You go from "what is this" to "what can I make it do" — a Groovy console POST, a Docker `run`, a kubelet `/exec`.

**Practical stopping point:** confirm access and stop. You can always come back. The mistake is running the whole ladder on a host at 3am and not remembering what you already changed.

---

## ⚠️ Important Notes

- Discovery is passive; everything in this file is not. Enumeration is traffic into someone else's box from the first command.
- `LK` commands spend real attempts. Three wrong passwords against AD is usually safe; thirty is not. Check their `security.txt` if it exists.
- `RO!` is not "harmless" — `ffuf` against a small VPS is a DoS, and `testssl.sh` has tripped IDS rules on its own.
- NSE `safe` category is not a promise. `modbus-discover` is filed under `intrusive` and still only reads.
- Banner versions lie. `-sV` reports what the service *claims*, not what's patched.
- `--script vuln` bundles brute-forcers. It will submit credentials without asking you.
- Industrial and building systems often have no logging at all — which means nobody will tell you when you break something.
- Never leave a mount, a `MONITOR`, or an interactive session open and walk away. Unmount cleanly, or you'll leave a hung NFS mount on your own box.

---

<p align="center">
  <sub>Companion to the query masterlist. Passive discovery first, requests second, exploitation later.</sub>
</p>
