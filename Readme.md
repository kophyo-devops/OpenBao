# OpenBao Enterprise Secret Management — Installation & Operations Guide

**Language:** မြန်မာ (Technical terms, configuration နှင့် commands — English)  
**Reference baseline:** OpenBao 2.7.x; example image `2.7.3` (19 Nov 2026 release, reference checked 8 Dec 2026)  
**Primary platform:** Ubuntu 26.04.1 LTS + Docker Compose + Nginx  
**Audience:** System Administrator, DevOps Engineer, Developer, Application Owner

> ဤစာအုပ်သည် လက်တွေ့အသုံးပြုနိုင်မည့် implementation / operations runbook ဖြစ်သည်။ Official documentation အားလုံးကို တစ်ကြောင်းချင်း ဘာသာပြန်ထားခြင်း မဟုတ်ပါ။ Version အလိုက် parameter နှင့် UI ကွာခြားနိုင်သည်။ Configuration examples များကို လက်ရှိ server ပေါ်တွင် deploy မလုပ်ထားပါ။ Production မတင်မီ staging တွင် စမ်းသပ်ပါ။

---

## 0. Table of Contents

ZIP bundle ထဲတွင် `README.md` (ဤ guide), `docker-compose.yml`, `config/`, `nginx/`, `policies/`, `examples/` templates ပါဝင်သည်။ Standalone Markdown ကို ဖတ်ရုံနှင့်လည်း လုပ်ဆောင်နိုင်သည်။ Templates တွင် real credentials မပါဝင်ပါ။

| Section | Topic |
|---|---|
| 1–3 | Concepts, architecture, prerequisites |
| 4 | Existing installation inspection (လက်ရှိ server အတွက် အရင်ဖတ်ရန်) |
| 5–7 | Docker installation, OpenBao configuration, initialization |
| 8–9 | TLS, DNS, Nginx reverse proxy |
| 10–13 | Authentication, KV v2, ACL policies, user management via UI |
| 14–15 | Identity groups, token lifecycle, offboarding |
| 16–17 | AppRole, Bun/Node.js application integration, Agent |
| 18–20 | Database, PKI, Transit secrets engines |
| 21–23 | Audit, monitoring, backup and disaster recovery |
| 24–26 | HA architecture, upgrades, key rotation and hardening |
| 27 | Troubleshooting (403 userpass, TLS, Docker, Nginx) |
| 28–31 | Native Linux installation, Windows lab, command reference, checklist |
| 32 | Official references |

## 1. OpenBao Fundamentals

OpenBao သည် centralized Secret Manager ဖြစ်သည်။ Application တစ်ခုစီ၏ database password, API key, TLS key, encryption key စသည်တို့ကို source code, Git repository သို့မဟုတ် shared spreadsheet ထဲတွင် ထည့်ထားခြင်းအစား permission စစ်ပြီး ရယူနိုင်စေသည်။ OpenBao သုံးခြင်းကြောင့် secret လုံးဝ မပေါက်ကြားနိုင်ဟု မဆိုလိုပါ။ Client ဘက်မှာ secret ကို ဖတ်ပြီး အသုံးပြုသည့်အချိန် memory, log နှင့် runtime security ကိုလည်း ကာကွယ်ရမည်။

| Technical term | ရှင်းလင်းချက် |
|---|---|
| Secret | Password, credential, API key စသည့် sensitive information |
| Secrets Engine | Secret သိမ်းဆည်းခြင်း သို့မဟုတ် credential အသစ်ထုတ်ပေးခြင်းလုပ်သည့် module |
| Authentication Method | User သို့မဟုတ် application ၏ identity မှန်ကန်ကြောင်း စစ်သည့်နည်းလမ်း |
| ACL Policy | API path တစ်ခုတွင် မည်သည့် action လုပ်နိုင်သလဲ သတ်မှတ်သည့် HCL rules |
| Token | Login အောင်မြင်လျှင် ရလာသော bearer credential |
| Token Accessor | Token ကို lookup / revoke လုပ်ရန် reference; token ကိုယ်တိုင်မဟုတ် |
| TTL | Token သို့မဟုတ် lease အသုံးပြုနိုင်သည့် သက်တမ်း |
| Lease | Dynamic secret အသုံးပြုခွင့်နှင့် expiry / revoke lifecycle |
| Mount Path | Auth method သို့မဟုတ် engine ရှိသည့် prefix, ဥပမာ `auth/userpass/`, `uat/` |
| Seal / Unseal | Encryption barrier ကို lock / unlock လုပ်ခြင်း |
| Unseal Key | Shamir seal ကို unlock လုပ်ရန် key share; login password မဟုတ် |
| Root Token | ACL restrictions မရှိသည့် အလွန်မြင့်မားသော credential |
| Identity Entity / Alias | Auth methods များမှ identity ကို တစ်ဦးတည်းအဖြစ် ချိတ်ဆက်ခြင်း |
| Identity Group | Policies များကို user group အလိုက် သတ်မှတ်ခြင်း |
| Namespace | Auth, policies, engines, identities ခွဲထားနိုင်သည့် tenant boundary |
| Integrated Storage (Raft) | OpenBao data သိမ်း၍ cluster nodes ကြား replicate လုပ်သည့် storage |
| Audit Device | Request / response events များကို security review အတွက် မှတ်တမ်းတင်ခြင်း |

### 1.1 Authentication and Authorization flow

```text
Human / Application
        |
        | userpass / OIDC / AppRole / Kubernetes Auth
        v
  Authentication Method
        |  issue token with policies
        v
  OpenBao ACL Authorization
        |  allow or deny API path + capability
        v
  Secrets Engine (KV / Database / PKI / Transit)
```

`403 permission denied` သည် login endpoint မှ ပြန်လာခြင်းနှင့် login အောင်မြင်ပြီး secret endpoint မှ ပြန်လာခြင်း အဓိပ္ပါယ်မတူပါ။ ပထမအခြေအနေတွင် identity verification / lockout / restrictions ကို စစ်ရမည်။ ဒုတိယတွင် token policy, path နှင့် namespace ကို စစ်ရမည်။

## 2. Architecture and Deployment Decisions

### 2.1 Current single-node design

| Component | Example setting |
|---|---|
| Server | Ubuntu 26.04.1 LTS, `operations` |
| LAN interface | `ens34` |
| Server IP | `172.20.10.99/24` |
| Short hostname | `vault` |
| Optional FQDN | `vault.ceir.gov.local` (DNS record ရှိလျှင်သာ သုံးရန်) |
| Canonical URL in examples | `https://vault` |
| OpenBao API listener | `0.0.0.0:8200` (inside container) |
| Host port publish | `127.0.0.1:8200:8200` |
| Cluster listener | TCP 8201, not published on single-node |
| External endpoint | Nginx TCP 443 |
| Storage | Integrated Storage (Raft), persistent Docker volume |
| Seal | Shamir, 5 shares / threshold 3 (example) |
| Authentication | Userpass for humans, AppRole for apps |
| TLS | Internal CA preferred; direct self-signed for isolated lab |

```text
Developer / Application
        | HTTPS 443 (trusted certificate)
        v
Nginx on 172.20.10.99
        | HTTP 127.0.0.1:8200 (same host only)
        v
OpenBao Docker container
        | encrypted storage
        v
Persistent Raft volume + Audit logs + Off-host snapshots
```

ဤ single-node design က လက်ရှိ installation နှင့် ကိုက်ညီစေရန် loopback HTTP upstream သုံးထားသည်။ Docker bridge traffic သည် HTTPS မဟုတ်ပါ။ Untrusted containers များနှင့် host sharing မလုပ်သင့်ပါ။ Production security requirement က end-to-end TLS ဖြစ်လျှင် Section 9.5 ကို သုံးပါ။ Node တစ်လုံး ပျက်လျှင် service unavailable ဖြစ်နိုင်၍ HA မဟုတ်ပါ။

### 2.2 Sizing (initial planning estimates, not vendor minimums)

| Environment | vCPU | RAM | SSD storage | Notes |
|---|---:|---:|---:|---|
| Lab | 2 | 2–4 GB | 20–40 GB | limited users, dummy secrets |
| Small single-node | 2–4 | 4–8 GB | 50–100 GB | monitor disk latency, log growth |
| HA | 4 per node | 8 GB per node | 100 GB per node | 3 or 5 nodes, separate failure domains |

Workload, version count, leases, audit volume, CPU, memory, request rate နှင့် disk IOPS တိုင်းပြီး sizing ပြင်ရမည်။ Backup storage ကို သီးခြားစီတွက်ပါ။

### 2.3 Network ports

| Port | Protocol | Access |
|---|---|---|
| 22 | TCP | Admin management network only |
| 80 | TCP | Optional HTTPS redirect only |
| 443 | TCP | Authorized users/applications |
| 8200 | TCP | Loopback for single-node proxy; restricted node API for HA |
| 8201 | TCP | Cluster peers only; never public |
| 5432 | TCP | Optional PostgreSQL database connectivity, outbound as needed |
| 53 | TCP/UDP | DNS resolution |
| 123 | UDP | NTP if used |

## 3. Ubuntu Prerequisites

**Ubuntu host shell (`operations@operations:~$`)**

```bash
cat /etc/os-release
uname -m
ip -br addr
ip route
timedatectl
free -h
df -hT
swapon --show
sudo ss -lntp
```

```bash
sudo apt update
sudo apt install -y ca-certificates curl openssl jq gnupg
sudo timedatectl set-timezone Asia/Yangon
```

OpenBao တွင် `mlock` functionality ကို ဖယ်ရှားပြီးဖြစ်သဖြင့် Vault config အဟောင်းမှ `disable_mlock` သို့မဟုတ် `IPC_LOCK` ကို မလိုအပ်ဘဲ copy မလုပ်ပါနှင့်။ Swap ကို encrypted ဖြစ်စေခြင်း သို့မဟုတ် capacity စစ်ပြီး disable လုပ်ခြင်း၊ core dumps ကန့်သတ်ခြင်းနှင့် host access ထိန်းချုပ်ခြင်းကို ဦးစားပေးပါ။

## 4. Existing OpenBao Installation — Inspect Before Changing

> **လက်ရှိ `linkarsoe` account ရှိပြီးသား server အတွက် Section 4 နှင့် 27 ကို အရင်လုပ်ပါ။** Fresh installation section ကို မလိုအပ်ဘဲ run မလုပ်ရ။ `docker compose down -v`, `docker volume rm`, `docker system prune --volumes`, `bao operator init` ပြန်လုပ်ခြင်းက data loss / wrong cluster ဖြစ်စေနိုင်သည်။

**Host:**

```bash
sudo docker ps -a
sudo docker inspect openbao --format '{{.Config.Image}}'
sudo docker inspect openbao --format '{{json .Mounts}}' | jq
sudo docker inspect openbao --format '{{json .HostConfig.PortBindings}}' | jq
sudo docker port openbao
sudo docker exec openbao bao version
sudo docker logs --tail 80 openbao
sudo ss -lntp | grep -E ':(80|443|8200|8201)\b'
```

`docker inspect` အပြည့်အစုံကို မျှဝေမီ environment variables ထဲ secrets ရှိနိုင်သည်ကို သတိထားပါ။

```bash
sudo docker exec -it openbao sh
```

**Container shell (`/ $`):**

```sh
export BAO_ADDR=http://127.0.0.1:8200
bao status
```

လက်ရှိ instance က HTTP loopback listener သုံးနေကြောင်း သိထားသောကြောင့် အထက်ပါ address သုံးထားသည်။ TLS listener ဖြစ်နေလျှင် `BAO_ADDR` နှင့် `BAO_CACERT` ကို အမှန်ပြောင်းရမည်။

| Status | Meaning / action |
|---|---|
| Initialized true, Sealed false | အသုံးပြုနိုင်ပြီ; init/unseal မလို |
| Initialized true, Sealed true | Existing key quorum ဖြင့် unseal |
| Initialized false | Wrong volume / new empty storage ဖြစ်နိုင်; existing instance ဆိုလျှင် မည်သည့်အခါမှ ချက်ချင်း init မလုပ်ရ |
| Storage Type raft | Raft snapshot command သုံးနိုင် |
| Storage Type file / postgresql | Raft snapshot မသုံးရ; storage-specific backup လုပ်ရ |

`bao status` exit code 0 = unsealed, 2 = sealed, 1 = error ဖြစ်နိုင်သည်။

## 5. Fresh Installation — Docker Engine / Compose

**ဒီအပိုင်းသည် new deployment အတွက်သာ ဖြစ်သည်။** Docker ရှိပြီးသားဆိုလျှင် install မလုပ်ဘဲ `docker version` / `docker compose version` ဖြင့် verify လုပ်ပါ။ Docker official repository က Ubuntu 26.04 codename (`resolute`) ကို support လုပ်ခြင်း ရှိမရှိ official installation page တွင် စစ်ပါ။ မရှိပါက Ubuntu repository ရှိ package ကို သုံးနိုင်သည်။

```bash
sudo apt update
apt-cache policy docker.io docker-compose-v2
```

Package candidates ရှိလျှင်:

```bash
sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
sudo docker version
sudo docker compose version
```

Docker CE သုံးမည်ဆိုလျှင် official guide အတိုင်း install လုပ်ပါ။ Ubuntu packaged Docker နှင့် Docker CE packages ကို ရောမတင်ပါနှင့်။ `docker` group membership သည် root-equivalent ဖြစ်သဖြင့် Developers အား မလိုအပ်ဘဲ မပေးပါနှင့်။

### 5.1 Directory structure

```text
/opt/openbao/
├── docker-compose.yml
├── config/
│   └── openbao.hcl
└── policies/
    ├── bao-admin.hcl
    ├── coobs-uat-developer.hcl
    ├── coobs-uat-readonly.hcl
    ├── coobs-pro-app.hcl
    └── bao-monitor.hcl
```

```bash
sudo install -d -m 0750 /opt/openbao
sudo install -d -m 0750 /opt/openbao/config /opt/openbao/policies
cd /opt/openbao
```

### 5.2 Docker Compose file

```bash
sudo nano /opt/openbao/docker-compose.yml
```

```yaml
services:
  openbao:
    image: ghcr.io/openbao/openbao:2.7.3
    container_name: openbao
    restart: unless-stopped
    command: ["server"]
    environment:
      BAO_ADDR: http://127.0.0.1:8200
      TZ: Asia/Yangon
    ports:
      - "127.0.0.1:8200:8200"
    volumes:
      - ./config/openbao.hcl:/openbao/config/openbao.hcl:ro
      - openbao_data:/openbao/file
      - openbao_audit:/openbao/logs
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    ulimits:
      core: 0
    logging:
      driver: json-file
      options:
        max-size: "50m"
        max-file: "5"

volumes:
  openbao_data:
  openbao_audit:
```

- `image` ကို fixed version သုံးထားသည်။ Production တွင် verified digest pin ထားနိုင်သည်။
- `command` ကို explicit `server` သုံး၍ image ၏ default dev mode မဝင်အောင် လုပ်ထားသည်။ Official image entrypoint က `/openbao/config` directory ကို load လုပ်သည်။
- `openbao_data` က persistent Raft data ဖြစ်သည်။ `openbao_audit` က persistent logs ဖြစ်သည်။
- Container ၏ default non-root user ကို သုံးသည်။ Folder permission မမှန်လျှင် UID/GID ကို inspect လုပ်ပြီး ပြင်ပါ၊ `chmod 777` မလုပ်ပါနှင့်။
- `restart: unless-stopped` သည် process restart ပေးနိုင်သော်လည်း Shamir seal အလိုအလျောက် unseal မလုပ်ပေးပါ။

## 6. OpenBao Server Configuration

```bash
sudo nano /opt/openbao/config/openbao.hcl
```

```hcl
ui = true

api_addr = "https://vault"
cluster_addr = "https://127.0.0.1:8201"
cluster_name = "internal-openbao"
log_level = "info"

storage "raft" {
  path = "/openbao/file"
  node_id = "openbao-01"
}

listener "tcp" {
  address = "0.0.0.0:8200"
  cluster_address = "127.0.0.1:8201"
  tls_disable = true
}

telemetry {
  prometheus_retention_time = "30s"
  disable_hostname = true
}

audit "file" "local-file" {
  description = "Persistent local audit log"
  options {
    file_path = "/openbao/logs/audit.json"
    mode = "0600"
  }
}

audit "file" "to-stdout" {
  description = "Audit output for external log collection"
  options {
    file_path = "stdout"
  }
}
```

| Setting | ရှင်းလင်းချက် |
|---|---|
| `ui` | Web UI enable |
| `api_addr` | Client-facing advertised address; DNS resolve / TLS match ဖြစ်ရမည် |
| `cluster_addr` | Node-to-node advertised address; single-node example only |
| `storage` | Raft data path နှင့် stable node ID |
| `address` | Container network listener |
| `tls_disable` | Local proxy backend အတွက်သာ HTTP; LAN/public မဖွင့်ရ |
| `audit` | Declarative audit devices; existing API-created same path နှင့် conflict မဖြစ်စေရ |
| `telemetry` | Prometheus metrics in memory |

```bash
sudo chmod 0644 /opt/openbao/config/openbao.hcl
cd /opt/openbao
sudo docker compose config -q
sudo docker compose pull
sudo docker compose run --rm --no-deps --entrypoint /usr/bin/bao openbao operator validate-config -config=/openbao/config/openbao.hcl
sudo docker compose up -d
sudo docker compose ps
sudo docker logs --tail 80 openbao
sudo docker exec openbao bao status
```

Expected for truly fresh storage: `Initialized false`, `Sealed true`. Audit config အလုပ်လုပ်ရန် persistent volume writable ဖြစ်ရမည်။ Config validate pass ဖြစ်ရုံနှင့် deployment security အားလုံး အတည်ပြုခြင်း မဟုတ်ပါ။

## 7. Initialization, Unseal and Root Login

**Fresh cluster only.** မူရင်း data volume ပျောက်နေသည်ဆိုလျှင် init ပြန်လုပ်မည့်အစား volume mapping / backup ကို ပြန်စစ်ပါ။

```bash
sudo docker exec -it openbao sh
```

```sh
export BAO_ADDR=http://127.0.0.1:8200
bao status
bao operator init -key-shares=5 -key-threshold=3
```

Initial output မှာ Unseal Keys 5 ခု နှင့် Initial Root Token ရရှိမည်။ 3 shares လိုအပ်သည်။ လက်ရှိ example သည် PGP encryption မသုံးသည့် manual bootstrap ဖြစ်သည်။ Production တွင် authorized key holders တစ်ဦးစီ၏ PGP key သုံးပြီး share encryption နှင့် offline custody plan ပြုလုပ်သင့်သည်။ Screenshot, ticket, Git, chat သို့မဟုတ် plaintext spreadsheet ထဲ မသိမ်းပါနှင့်။

```sh
bao operator unseal
bao operator unseal
bao operator unseal
bao status
```

Command တစ်ခါစီတွင် မတူညီသော Unseal Key တစ်ခုထည့်ရမည်။ Key ကို command argument ထဲ မထည့်ပါနှင့်။ `Sealed false` ဖြစ်ရမည်။

### 7.1 Secure CLI session

Container shell တစ်ခုစီတွင် အောက်ပါပုံစံသုံးပါ။ Browser login နှင့် CLI session သီးခြားဖြစ်သည်။

```sh
unset BAO_TOKEN VAULT_TOKEN
export BAO_ADDR=http://127.0.0.1:8200
export BAO_TOKEN_PATH="$(mktemp)"
chmod 600 "$BAO_TOKEN_PATH"
trap 'rm -f "$BAO_TOKEN_PATH"' EXIT
bao login -no-print
bao token lookup -field=policies
```

Root Token ကို hidden prompt မှာထည့်ပါ။ Expected policies: `[root]` (output format က version အလိုက်ကွာနိုင်သည်)။ `-no-print` နှင့် `-no-store` ကို တွဲမသုံးရ။ `-no-print` သုံးလျှင် token helper file ထဲသိမ်းသည်။ Shell ထွက်လျှင် file ဖျက်သော်လည်း server token ကို revoke မလုပ်ပါ။

### 7.2 Restart behaviour

Shamir seal သုံးလျှင် server restart အပြီး unseal keys threshold ပြန်လိုနိုင်သည်။ Restart စမ်းမီ admin access, backups, key holders အားလုံး ရှိကြောင်း စစ်ပါ။

## 8. TLS Certificate and Internal DNS

### 8.1 Names and trust strategy

`vault` ကို short name အဖြစ် သုံးနိုင်သည်။ `vault.ceir.gov.local` ကို DNS server မှာ တကယ်သတ်မှတ်ထားမှ သုံးပါ။ `.local` သည် mDNS နှင့် conflict ဖြစ်နိုင်၍ infrastructure အသစ်တွင် အဖွဲ့အစည်းပိုင် DNS domain အောက် subdomain သုံးခြင်း ပိုသင့်တော်သည်။ IP နှင့် DNS name အားလုံး certificate SAN ထဲ ပါရမည်။

| Certificate approach | Use |
|---|---|
| Direct self-signed leaf | Isolated lab; clients trust explicitly, some clients may reject |
| Internal Root CA + leaf | Enterprise internal deployment; preferred |
| Public CA | Public domain နှင့် supported validation; internal short names မရ |

### 8.2 Direct self-signed certificate (lab only)

လက်ရှိ `/etc/ssl/certs/vault.crt` နှင့် `/etc/ssl/private/vault.key` ရှိပြီး SAN မှန်လျှင် ထပ်မထုတ်ပါနှင့်။ ရှိပြီးသား key/cert ကို overwrite မလုပ်မီ backup ယူပါ။

```bash
sudo openssl req -x509 -newkey rsa:4096 -sha256 -days 365 -noenc \
  -keyout /etc/ssl/private/vault.key \
  -out /etc/ssl/certs/vault.crt \
  -subj '/C=MM/O=IT Infrastructure/CN=vault' \
  -addext 'subjectAltName=DNS:vault,DNS:vault.ceir.gov.local,IP:172.20.10.99' \
  -addext 'basicConstraints=critical,CA:FALSE' \
  -addext 'keyUsage=critical,digitalSignature,keyEncipherment' \
  -addext 'extendedKeyUsage=serverAuth'
sudo chown root:root /etc/ssl/private/vault.key /etc/ssl/certs/vault.crt
sudo chmod 600 /etc/ssl/private/vault.key
sudo chmod 644 /etc/ssl/certs/vault.crt
openssl x509 -in /etc/ssl/certs/vault.crt -noout -subject -dates -ext subjectAltName
```

### 8.3 Internal Root CA (recommended)

**Offline CA machine only:** root CA private key ကို OpenBao host / Nginx host ထဲ မကူးရ။

```bash
mkdir -m 700 ~/internal-ca
cd ~/internal-ca
umask 077
openssl genrsa -aes256 -out root-ca.key 4096
openssl req -x509 -new -key root-ca.key -sha256 -days 3650 \
  -out root-ca.crt -subj '/C=MM/O=IT Infrastructure/CN=Internal Root CA' \
  -addext 'basicConstraints=critical,CA:TRUE,pathlen:0' \
  -addext 'keyUsage=critical,keyCertSign,cRLSign' \
  -addext 'subjectKeyIdentifier=hash'
```

Direct-signing example ဖြစ်၍ `pathlen:0` သုံးထားသည်။ Enterprise PKI တွင် offline root + intermediate CA သုံးမည်ဆိုပါက root policy နှင့် chain design ကို သီးသန့် ပြင်ဆင်ရမည်။

**Nginx host:** existing valid key ကို reuse လုပ်နိုင်သော်လည်း key exposure / rotation လိုအပ်လျှင် key အသစ်ထုတ်ပါ။

```bash
sudo openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 \
  -out /etc/ssl/private/vault-new.key
sudo chmod 600 /etc/ssl/private/vault-new.key
sudo openssl req -new -key /etc/ssl/private/vault-new.key \
  -out /tmp/vault.csr -subj '/C=MM/O=IT Infrastructure/CN=vault'
```

CSR ကို CA machine သို့ trusted channel မှ ကူးပါ။ CA machine မှာ `vault.ext` ဆောက်ပါ။

```ini
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:vault,DNS:vault.ceir.gov.local,IP:172.20.10.99
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid,issuer
```

```bash
openssl x509 -req -in vault.csr -CA root-ca.crt -CAkey root-ca.key \
  -CAcreateserial -out vault-new.crt -days 365 -sha256 -extfile vault.ext
openssl verify -purpose sslserver -CAfile root-ca.crt vault-new.crt
```

`vault-new.crt` နှင့် `root-ca.crt` ကို Nginx host သို့ ကူးပြီး fingerprint ကို trusted source နှင့် တိုက်စစ်ပါ။ Existing cert/key backup ယူပြီးမှ install / reload လုပ်ပါ။

```bash
sudo install -m 644 vault-new.crt /etc/ssl/certs/vault-new.crt
sudo install -m 644 root-ca.crt /usr/local/share/ca-certificates/internal-root-ca.crt
sudo update-ca-certificates
```

Nginx တွင် certificate/key path ကို `vault-new.crt` / `vault-new.key` သို့ တစ်ပြိုင်နက်ပြောင်းရမည်။ Intermediate CA သုံးလျှင် server certificate + intermediate chain ကို `ssl_certificate` ထဲ ထည့်ရမည်။ Root certificate ကို client trust store သို့ သီးသန့်ထည့်ပါ။

### 8.4 DNS and client trust

Internal DNS A record: `vault.ceir.gov.local -> 172.20.10.99` နှင့် DNS search suffix / short-name resolution သတ်မှတ်ပါ။ Test only အတွက် client hosts file:

```text
172.20.10.99 vault vault.ceir.gov.local
```

Ubuntu `/etc/hosts`; Windows `C:\Windows\System32\drivers\etc\hosts` (Administrator)။

Ubuntu client: verified **public CA certificate only** ကို `/usr/local/share/ca-certificates/internal-root-ca.crt` ထဲ copy ပြီး `sudo update-ca-certificates` လုပ်ပါ။ Windows client: `certlm.msc` → Trusted Root Certification Authorities → Certificates → Import (approved CA only). Browser/runtime trust store သီးသန့်ဖြစ်နိုင်သည်။ Direct self-signed leaf ကို trust လုပ်ရာတွင် compatibility မတူနိုင်၍ internal CA ကို ဦးစားပေးပါ။

## 9. Nginx Reverse Proxy

### 9.1 Install and inspect

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
sudo cp -a /etc/nginx /etc/nginx.backup-$(date +%Y%m%d-%H%M%S)
sudo rm -f /etc/nginx/sites-enabled/default
curl -i http://127.0.0.1:8200/v1/sys/health
```

### 9.2 Log format (no query strings or headers)

`/etc/nginx/conf.d/openbao-log.conf`:

```nginx
log_format openbao_safe '$remote_addr $request_method $uri $status '
                       'rt=$request_time upstream=$upstream_status';
```

Secret values, Authorization header, X-Vault-Token, body, query strings မထည့်ပါနှင့်။ URI တွင် path names ပါနိုင်သဖြင့် log access restrict လုပ်ပါ။

### 9.3 Reverse proxy site

`/etc/nginx/sites-available/vault.conf`:

```nginx
upstream openbao_backend {
    server 127.0.0.1:8200;
    keepalive 16;
}

server {
    listen 80;
    server_name vault vault.ceir.gov.local 172.20.10.99;
    return 308 https://vault$request_uri;
}

server {
    listen 443 ssl;
    server_name vault vault.ceir.gov.local 172.20.10.99;
    server_tokens off;

    ssl_certificate /etc/ssl/certs/vault.crt;
    ssl_certificate_key /etc/ssl/private/vault.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:OPENBAO_SSL:10m;
    ssl_session_tickets off;

    client_max_body_size 10m;
    client_header_timeout 15s;
    client_body_timeout 30s;
    send_timeout 120s;

    access_log /var/log/nginx/openbao-access.log openbao_safe;
    error_log /var/log/nginx/openbao-error.log warn;
    add_header X-Content-Type-Options nosniff always;

    location / {
        proxy_pass http://openbao_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Forwarded "";
        proxy_connect_timeout 5s;
        proxy_send_timeout 120s;
        proxy_read_timeout 120s;
        proxy_buffering off;
        proxy_cache off;
        proxy_next_upstream off;
    }
}
```

CA-signed leaf သုံးထားလျှင် certificate paths ပြောင်းပါ။ OpenBao UI နှင့် API ကို same origin မှာ root path ဖြင့် serve လုပ်ထား၍ `/v1/` နှင့် `/ui/` rewrite မလိုပါ။ Request body က sensitive ဖြစ်နိုင်သဖြင့် API clients ကို HTTP သို့ password/token မပို့ခိုင်းပါနှင့်။ Snapshot operations ကို direct active node မှ သီးခြားလုပ်ပါ; proxy upload limit ကို အလွတ်တိုးမထားပါနှင့်။

```bash
sudo ln -s /etc/nginx/sites-available/vault.conf /etc/nginx/sites-enabled/vault.conf
sudo nginx -t && sudo systemctl reload nginx
sudo ss -lntp | grep -E ':(80|443|8200)\b'
```

### 9.4 Test / firewall

```bash
curl --cacert /etc/ssl/certs/vault.crt \
  --resolve vault:443:172.20.10.99 https://vault/v1/sys/health
```

CA-signed certificate သုံးလျှင် `--cacert` မှာ root CA certificate သုံးပါ။ System trust မှန်လျှင် `curl https://vault/v1/sys/health` သုံးနိုင်သည်။

```bash
sudo ufw status verbose
sudo ufw allow from 172.20.10.0/24 to any port 443 proto tcp
# Optional redirect; API clients must use HTTPS directly
sudo ufw allow from 172.20.10.0/24 to any port 80 proto tcp
```

Subnet သည် example ဖြစ်သည်။ တကယ်အသုံးပြုမည့် developer/app subnets အတိုင်းပြောင်းပါ။ UFW enable မလုပ်မီ SSH management rule ကို စစ်ပါ။ Docker published ports ကို UFW တစ်ခုတည်းဖြင့် ကာကွယ်နိုင်သည်ဟု မယူဆပါနှင့်; loopback binding နှင့် network controls ကို verify လုပ်ပါ။

### 9.5 End-to-end TLS variant (recommended for production)

OpenBao backend အတွက် သီးခြား CA-signed certificate ထုတ်ပြီး SAN `openbao-backend.internal` နှင့် `127.0.0.1` (container local CLI သုံးရန်) ထည့်ပါ။ Certificate / private key ကို container user ဖတ်နိုင်ရန် ownership / permissions တိတိကျကျသတ်မှတ်ပါ။ `docker run --rm --entrypoint id ghcr.io/openbao/openbao:2.7.3` ဖြင့် image UID/GID စစ်နိုင်သည်။

Compose မှာ `/opt/openbao/tls` ကို `/openbao/tls:ro` mount လုပ်ပြီး `BAO_ADDR=https://127.0.0.1:8200`, `BAO_CACERT=/openbao/tls/root-ca.crt` သတ်မှတ်ပါ။ Existing Raft volume mapping မပြောင်းပါနှင့်။

Listener block ကို အစားထိုးပါ:

```hcl
listener "tcp" {
  address = "0.0.0.0:8200"
  cluster_address = "127.0.0.1:8201"
  tls_cert_file = "/openbao/tls/backend.crt"
  tls_key_file = "/openbao/tls/backend.key"
  tls_min_version = "tls12"
}
```

Nginx location block တွင် `proxy_pass` ကို ပြောင်းပြီး verification ထည့်ပါ:

```nginx
proxy_pass https://openbao_backend;
proxy_ssl_server_name on;
proxy_ssl_name openbao-backend.internal;
proxy_ssl_trusted_certificate /etc/ssl/certs/internal-root-ca.pem;
proxy_ssl_verify on;
proxy_ssl_verify_depth 2;
proxy_ssl_protocols TLSv1.2 TLSv1.3;
```

`internal-root-ca.pem` ကို actual trusted CA path နှင့် ကိုက်ညီစေပါ။ Config validate, backup, maintenance window နှင့် unseal keys ready ဖြစ်မှ restart လုပ်ပါ။ `proxy_ssl_verify off`, `BAO_SKIP_VERIFY=true` ကို production solution အဖြစ် မသုံးပါနှင့်။

## 10. Authentication Methods and Token Settings

| Method | Suitable for | Recommendation |
|---|---|---|
| Token | Bootstrap / limited emergency use | Root Token မျှဝေမသုံးရ |
| Userpass | Individual human users | Small team / lab; central SSO preferred for enterprise |
| OIDC | Corporate SSO | Central identity lifecycle, MFA at identity provider |
| LDAP | Corporate directory | TLS / LDAPS, group mapping |
| AppRole | VM / Docker workloads | Separate role per service and environment |
| Kubernetes | Kubernetes workloads | Use service account identity |
| JWT / cloud auth | CI/CD and workload identity | Prefer short-lived workload credentials |
| TLS certificate auth | Certificate-based clients | Manage client certificates and revocation |

`userpass` သည် external directory မှ account မဖတ်ပါ။ Username ကို lowercase normalize လုပ်သည်။ Auth mount disable လုပ်ပါက သက်ဆိုင်ရာ authentication / tokens / leases ထိခိုက်နိုင်၍ existing mount ကို မလိုအပ်ဘဲ မဖျက်ပါနှင့်။

**Root-authenticated container shell (Section 7.1):**

```sh
bao auth list -detailed
# Only if userpass/ is missing:
bao auth enable userpass
bao auth tune -listing-visibility=unauth \
  -default-lease-ttl=8h -max-lease-ttl=24h userpass/
bao read sys/auth/userpass/tune
```

`listing_visibility=unauth` သည် login screen မှာ auth method တွေ့နိုင်အောင်သာ လုပ်ပေးသည်။ User authorization မပြောင်းပါ။

| User field | Example | Meaning |
|---|---|---|
| Username | `linkarsoe` | Individual account |
| Password | Strong unique password | Plain input over TLS; OpenBao hashes it |
| Password hash | Leave blank | Precomputed password hash only; password နှင့် တွဲမထည့်ရ |
| `token_policies` | `coobs-uat-developer` | Policies included at login |
| `token_ttl` | `8h` | Initial/default lifetime, subject to mount limits |
| `token_max_ttl` | `24h` | Maximum lifetime limit |
| `token_explicit_max_ttl` | `0` | Additional hard limit if set; 0 = unset |
| `token_bound_cidrs` | Empty initially | Allowed network ranges; test effective peer address behind proxy before enabling |
| `token_strictly_bind_ip` | `false` | If enabled, token use is tied to initial source IP (version-dependent) |
| `token_num_uses` | `0` | Unlimited uses within token lifetime |
| `token_no_default_policy` | `false` | Keep default policy for ordinary human sessions |
| `token_period` | `0` | No periodic token |
| `token_type` | `default` | Default type for mount; prefer service for renewable human sessions |

CIDR restriction သတ်မှတ်ထားသော existing account ကို security approval မရှိဘဲ မဖယ်ပါနှင့်။ Nginx/Docker topology ကြောင့် OpenBao မြင်ရသော client source address သည် browser IP မဖြစ်နိုင်ပါ။ Trusted proxy settings သီးခြား verify လုပ်ရမည်။

## 11. KV Version 2 Secrets Engine

KV v2 သည် static secrets ကို versions နှင့် သိမ်းသည်။ Value အသစ်ရေးလိုက်ခြင်းက previous version ကို ချက်ချင်းမဖျက်ပါ။ Old version ဖတ်ခွင့်ရှိသော user သည် old credential ကို ရနိုင်ခြေရှိသည်။ External password rotation ကို OpenBao KV update တစ်ခုတည်းက မလုပ်ပေးပါ။

### 11.1 Mount design

```text
uat/
  coobs/
    application
    database
    integrations/payment
  ceir/
    application
  oss/
    application
pro/
  coobs/
    application
    database
  ceir/
    application
  oss/
    application
```

`uat` / `pro` mounts သီးခြားထားသည်။ Project paths ကို ACL ဖြင့် ခွဲသည်။ Project name list ကိုပါ ဖုံးထားချင်လျှင် mount per project သို့မဟုတ် namespace စနစ် သုံးပါ။

```sh
bao secrets list -detailed
# Run only for missing mounts:
bao secrets enable -path=uat kv-v2
bao secrets enable -path=pro kv-v2
# Example retention: keep at most 10 versions per key
bao write uat/config max_versions=10
bao write pro/config max_versions=10
bao read uat/config
```

ရှိပြီးသား `secret/` mount သုံးနေပါက actual version နှင့် path ကို သေချာစစ်ပါ။ KV v1 ကို v2 သို့ upgrade လုပ်ခြင်းတွင် downtime / ACL path changes ဖြစ်နိုင်သည်။

### 11.2 CLI operations (dummy values only)

```sh
bao kv put -mount=uat coobs/application APP_NAME=coobs APP_ENV=uat
bao kv get -mount=uat coobs/application
bao kv get -mount=uat -field=APP_NAME coobs/application
bao kv list -mount=uat coobs
bao kv metadata get -mount=uat coobs/application
bao kv patch -mount=uat coobs/application LOG_LEVEL=info
bao kv get -mount=uat -version=1 coobs/application
```

`kv put` သည် secret တစ်ခုလုံး overwrite လုပ်သည်။ `kv patch` သည် partial update ဖြစ်သည်။ Read-only app များကို write permission မပေးပါနှင့်။ Real passwords ကို arguments ထဲ မရေးပါနှင့်။ CLI မှ hidden prompt / stdin ကို သုံးနိုင်သည်။ ဥပမာ lab secret password အသစ်ထည့်ရန် (overwrite မလုပ်စေလိုပါက `patch` သုံးပါ):

```sh
printf 'Database password: '
IFS= read -r -s DB_PASSWORD
printf '\n'
if [ -n "$DB_PASSWORD" ]; then
  printf '%s' "$DB_PASSWORD" | bao kv put -mount=uat coobs/database password=-
fi
unset DB_PASSWORD
```

### 11.3 Check-and-set (CAS)

Concurrent update conflict မဖြစ်အောင် expected version သတ်မှတ်နိုင်သည်။

```sh
bao kv metadata get -mount=uat coobs/application
# Example only: if current version is 2
bao kv patch -mount=uat -cas=2 coobs/application LOG_LEVEL=warn
```

`-cas=0` ကို new key create-only condition အဖြစ် `kv put` နှင့် သုံးနိုင်သည်။ CAS mismatch ဖြစ်ရင် current version ပြန်ဖတ်ပြီး approved update ပြန်လုပ်ပါ။ Engine-level `cas_required=true` သတ်မှတ်မည်ဆိုလျှင် UI, scripts, applications အားလုံး compatible ဖြစ်ကြောင်း အရင်စမ်းပါ။

### 11.4 Soft delete, undelete, destroy (admin-only, lab data only)

```sh
# Soft delete latest version
bao kv delete -mount=uat coobs/application
# Restore selected version (replace 2 with actual version)
bao kv undelete -mount=uat -versions=2 coobs/application
# Permanent version destruction -- irreversible
bao kv destroy -mount=uat -versions=1 coobs/application
# Permanent metadata + all versions deletion -- do not run on live data
# bao kv metadata delete -mount=uat coobs/application
```

Destroy သည် irreversible ဖြစ်သည်။ Retention / backup policy နှင့် change approval မရှိဘဲ production မှာ မလုပ်ရ။ `bao secrets disable` သည် mount နှင့် data/leases ဖျက်နိုင်သည်။

### 11.5 KV v2 API paths

| Action | API path (without `/v1/`) | ACL capability |
|---|---|---|
| Read values | `uat/data/coobs/application` | read |
| Write values | `uat/data/coobs/application` | create/update |
| Partial update | `uat/data/coobs/application` | patch |
| List secrets | `uat/metadata/coobs` | list |
| Read version metadata | `uat/metadata/coobs/application` | read |
| Soft delete latest | `uat/data/coobs/application` | delete |
| Soft delete versions | `uat/delete/coobs/application` | update |
| Undelete versions | `uat/undelete/coobs/application` | update |
| Destroy versions | `uat/destroy/coobs/application` | update |
| Delete all versions | `uat/metadata/coobs/application` | delete |

ACL `list` ခွင့်က secret name များပြနိုင်သည်။ Name ထဲမှာ password, customer data မရေးပါနှင့်။

## 12. ACL Policy / RBAC Design

Policies are deny-by-default. Path match + capability နှစ်ခုစလုံးမှန်မှ request အောင်မြင်သည်။ `deny` explicit rule သည် အခြား allow rules ထက် ဦးစားပေးသည်။ `*` သည် broad prefix access ဖြစ်နိုင်၍ narrowly scope လုပ်ပါ။ Policy names / permission များကို Git မှာ version control လုပ်နိုင်သည်၊ actual secrets မထည့်ပါနှင့်။

### 12.1 Role matrix

| Action | Platform Admin | COOBS UAT Developer | COOBS UAT Viewer | COOBS PRO App |
|---|---|---|---|---|
| Manage users/policies | Yes | No | No | No |
| Read COOBS UAT values | Not granted by admin template | Yes | Yes | No |
| Create/update COOBS UAT | Not granted by admin template | Yes | No | No |
| Delete/destroy COOBS UAT | Not granted by admin template | No | No | No |
| Read other projects | No direct grant | No | No | No |
| Read COOBS PRO application secret | No direct grant | No | No | Yes |

Admin template သည် ACL policies ကို ပြင်နိုင်သဖြင့် ကိုယ်တိုင် permission escalation လုပ်နိုင်သည့် privileged role ဖြစ်သည်။ 'No direct grant' သည် strict security boundary မဟုတ်ပါ။ Broad policy administration ကို trusted operators သာ ပေးပါ။ Namespace-scoped admin / approval workflow / separation of duties ကို လိုအပ်သလို သုံးပါ။

### 12.2 Platform admin policy (UI user and policy management)

```sh
bao policy write bao-admin - <<'HCL'
path "sys/auth" {
  capabilities = ["read"]
}
path "sys/auth/userpass/tune" {
  capabilities = ["read", "sudo"]
}
path "sys/mounts/auth/userpass/tune" {
  capabilities = ["read"]
}
path "auth/userpass/users" {
  capabilities = ["list"]
}
path "auth/userpass/users/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}
path "sys/policies/acl" {
  capabilities = ["list"]
}
path "sys/policies/acl/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}
path "sys/mounts" {
  capabilities = ["read"]
}
path "sys/locked-users" {
  capabilities = ["read", "sudo"]
}
path "sys/locked-users/*" {
  capabilities = ["update", "sudo"]
}
path "auth/token/accessors" {
  capabilities = ["list", "sudo"]
}
path "auth/token/lookup-accessor" {
  capabilities = ["update", "sudo"]
}
path "auth/token/revoke-accessor" {
  capabilities = ["update", "sudo"]
}
HCL
```

UI capability checks / extra API calls ကြောင့် installed version အလိုက် extra permissions လိုနိုင်သည်။ Browser DevTools Network တွင် denied path ကိုစစ်ပြီး လိုသလောက်သာ grant လုပ်ပါ။ `path "*" { capabilities = [..., "sudo"] }` ဖြင့် အဆင်ပြေအောင် မဖြေရှင်းရ။ Auth mount enable/disable, audit configuration, identity admin, snapshot restore, root recovery တို့ကို ဒီ role မှာ default မထည့်ထားပါ။

### 12.3 Developer policy (COOBS UAT only)

```sh
bao policy write coobs-uat-developer - <<'HCL'
path "uat/data/coobs/*" {
  capabilities = ["create", "read", "update", "patch"]
}
path "uat/metadata" {
  capabilities = ["list"]
}
path "uat/metadata/coobs" {
  capabilities = ["list"]
}
path "uat/metadata/coobs/*" {
  capabilities = ["read", "list"]
}
HCL
```

`uat/metadata` list က other project folder names မြင်နိုင်သည်။ Secret values ကတော့ permission မရှိသဖြင့် မဖတ်နိုင်။ User ကို `pro` permissions ထပ်ပေးထားခြင်း မရှိလျှင် production access deny ဖြစ်မည်။

### 12.4 Read-only policy

```sh
bao policy write coobs-uat-readonly - <<'HCL'
path "uat/data/coobs/*" {
  capabilities = ["read"]
}
path "uat/metadata" {
  capabilities = ["list"]
}
path "uat/metadata/coobs" {
  capabilities = ["list"]
}
path "uat/metadata/coobs/*" {
  capabilities = ["read", "list"]
}
HCL
```

### 12.5 Application policy (exact path, production)

```sh
bao policy write coobs-pro-app - <<'HCL'
path "pro/data/coobs/application" {
  capabilities = ["read"]
}
path "pro/data/coobs/database" {
  capabilities = ["read"]
}
HCL
```

Application က exact known path ကိုဖတ်သည့်အတွက် list/metadata permission မလိုပါ။ Service တစ်ခုက database secret မလိုလျှင် ဒုတိယ rule ကိုဖယ်ပါ။

### 12.6 Policy validation

```sh
bao policy list
bao policy read coobs-uat-developer
```

Actual developer token session မှာ:

```sh
bao token capabilities uat/data/coobs/application
bao token capabilities uat/data/ceir/application
bao token capabilities pro/data/coobs/application
bao token capabilities uat/destroy/coobs/application
bao token capabilities auth/userpass/users
```

First path မှာ `create, patch, read, update`; ကျန် paths တွင် `deny` expected ဖြစ်သည် (other policies မရှိလျှင်)။ `bao token capabilities` က effective policy check ဖြစ်ပြီး dummy actual KV request နဲ့လည်း စမ်းပါ။

## 13. User Management from Web UI and CLI

### 13.1 Root bootstrap through Web UI

Browser: `https://vault/ui/` (TLS trust အရင်တည်ဆောက်ထားရန်)။ Root Token ဖြင့် bootstrap login ဝင်ပါ။ Existing UI route က version အလိုက် အနည်းငယ်ကွာနိုင်သည်။

1. `Access` → `Authentication Methods` → `Enable new method` → `Username & Password` → path `userpass` → Enable. Existing mount ရှိလျှင် skip.
2. Auth method → `Configuration` → Edit/Tune → `Listing visibility` = `unauth` (လိုအပ်လျှင်).
3. `Policies` → `ACL Policies` → `Create ACL policy` → Name `bao-admin` → Section 12.2 HCL paste → Save.
4. `Access` → `Authentication Methods` → `userpass` → `Users` → `Create user`.
5. Username ကို individual admin account name (ဥပမာ `bao-admin`) သတ်မှတ်ပါ။ Password ထည့်ပြီး **Password hash အလွတ်ထားပါ**။
6. `Tokens` section ဖြန့်ပြီး `Generated Token's Policies` / `Token Policies` = `bao-admin`, `Token TTL` = 1h, `Token Max TTL` = 8h, `Token No Default Policy` unchecked, `Token Number of Uses` = 0, `Token Bound CIDRs` empty unless approved.
7. Save. Incognito session မှ `Username` method နဲ့ admin account login စမ်းပြီး user/policy screens အလုပ်လုပ်ကြောင်း စစ်ပါ။ Root session ကို မပိတ်သေးပါနှင့်။

Admin Account အောင်မြင်ပြီးမှ နောက်ပိုင်း User Management ကို UI မှာ သာမန်အားဖြင့် လုပ်နိုင်သည်။ Admin account က identity / engine / audit management စသည် မလိုဘဲ access မပေးသင့်ပါ။

### 13.2 Create developer through Web UI

`Policies` → ACL Policies → Create `coobs-uat-developer` (Section 12.3) → Save.

`Access` → Authentication Methods → `userpass` → Users → Create user.

| UI field | Value |
|---|---|
| Username | `linkarsoe` (example; use existing user rather than recreating) |
| Password | Unique strong password |
| Password hash | Empty |
| Generated Token's Policies | `coobs-uat-developer` |
| Token TTL | 8h |
| Token Max TTL | 24h |
| Token No Default Policy | Unchecked |
| Token Number of Uses | 0 |
| Token Bound CIDRs | Empty unless approved |

Existing user ဆိုလျှင် `Users` → `linkarsoe` → Edit → token policies ပြင်ပါ။ New login ဖြင့် policy assignment refresh လုပ်ရနိုင်ပြီး old tokens ကို revoke လုပ်ပါ။ Password change သီးခြားလုပ်နိုင်သည်။

Developer UI တွင် `Secrets` → `uat` → `coobs` → `application` ကို ဖွင့်ပါ။ Secret mount မပေါ်လျှင် policy capabilities, mount path, namespace နှင့် UI version စစ်ပါ။ Policy မရှိခြင်းသည် ပုံမှန်အားဖြင့် login endpoint ကိုယ်တိုင် 403 ဖြစ်စေသော အကြောင်းရင်း မဟုတ်ပါ။

### 13.3 CLI create user without plaintext command arguments

Root/admin authenticated container shell မှာ:

```sh
create_bao_user() {
  printf 'Password for %s: ' "$1"
  IFS= read -r -s USER_PASSWORD
  printf '\n'
  if [ -z "$USER_PASSWORD" ]; then
    echo 'Password cannot be empty' >&2
    return 1
  fi
  printf '%s' "$USER_PASSWORD" | bao write "auth/userpass/users/$1" \
    password=- token_policies="$2" token_ttl="$3" token_max_ttl="$4" \
    token_num_uses=0 token_no_default_policy=false
  rc=$?
  unset USER_PASSWORD
  return "$rc"
}
# Create only if account does not exist:
create_bao_user bao-admin bao-admin 1h 8h
# Example new account (do not overwrite existing linkarsoe):
create_bao_user developer02 coobs-uat-developer 8h 24h
```

```sh
bao list auth/userpass/users
bao read auth/userpass/users/linkarsoe
```

Reset password without changing policy:

```sh
printf 'New password: '
IFS= read -r -s NEW_PASSWORD
printf '\n'
if [ -n "$NEW_PASSWORD" ]; then
  printf '%s' "$NEW_PASSWORD" | bao write auth/userpass/users/linkarsoe/password password=-
fi
unset NEW_PASSWORD
```

Change token policies (replace current assignment, so review existing policies first):

```sh
bao write auth/userpass/users/linkarsoe/policies token_policies=coobs-uat-developer
```

If installed version rejects the field, `bao path-help auth/userpass/users/linkarsoe/policies` ဖြင့် schema စစ်ပါ။

### 13.4 User login test in separate terminal

```bash
sudo docker exec -it openbao sh
```

```sh
unset BAO_TOKEN VAULT_TOKEN
export BAO_ADDR=http://127.0.0.1:8200
export BAO_TOKEN_PATH="$(mktemp)"
chmod 600 "$BAO_TOKEN_PATH"
trap 'rm -f "$BAO_TOKEN_PATH"' EXIT
bao login -no-print -method=userpass -path=userpass username=linkarsoe
rc=$?
printf 'Login exit code: %s\n' "$rc"
```

`0` ဖြစ်မှ `bao token lookup -field=policies` နှင့် capability tests လုပ်ပါ။ Login fail ဖြစ်လျှင် Section 27 ကိုဖတ်ပါ။ `-no-store -no-print` တွဲသုံးလို့ မရပါ။ Test session သီးခြားဖြစ်ကြောင်း နှင့် developer token အမှန်ဖြစ်ကြောင်း စစ်ပြီးမှ `bao token revoke -self` လုပ်၍ `exit` လုပ်ပါ။

## 14. Identity Groups and Enterprise SSO

Developer တစ်ယောက်ချင်းကို policy တွေ manual assign လုပ်ခြင်းထက် group တစ်ခုကို policy assign လုပ်ပြီး membership စီမံခြင်းက team အကြီးတွေအတွက် အဆင်ပြေသည်။ Userpass login အောင်မြင်ပြီးနောက် entity/alias ရှိလာနိုင်သည်။ UI တွင် `Access` → `Entities` / `Groups` ကို actual version အတိုင်း ရှာပါ။

Example internal group (admin needs explicit identity management permissions; not part of base admin policy):

```sh
bao list identity/entity/id
# Replace ENTITY_ID with the verified entity ID, not username.
bao write identity/group name=coobs-developers type=internal \
  policies=coobs-uat-developer member_entity_ids=ENTITY_ID
bao read identity/group/name/coobs-developers
```

Membership update က previous members ကို replace ဖြစ်နိုင်သဖြင့် existing IDs အားလုံးကို စစ်ပြီးမှ update လုပ်ပါ။ Root namespace / child namespace boundary ကို သတိပြုပါ။

**OIDC planning:** Identity Provider (Keycloak / corporate SSO စသည်), client ID/secret, issuer discovery URL, redirect URIs, claim mapping, bound audiences, groups claim, token TTL, MFA policy တို့ လိုသည်။ OpenBao UI callback URL ကို actual auth mount / version documentation မှ verify လုပ်ပါ။ IdP အမျိုးအစား မသိသေးသဖြင့် fake credentials / provider-specific config မသတ်မှတ်ထားပါ။ Userpass အစား OIDC pilot ကို staging မှာလုပ်ပြီး break-glass access မပျောက်အောင် ထိန်းပါ။

**LDAP planning:** service bind identity, TLS CA, user/group DN, search filters, group mapping, short TTL. Plain LDAP bind မသုံးဘဲ LDAPS / StartTLS verification လုပ်ပါ။ Directory disable ဖြစ်သော employee ၏ active OpenBao tokens ကို offboarding မှာ revoke လုပ်ပါ။

**Namespace planning:** OpenBao တွင် namespace support ရှိသည်။ `coobs/`, `ceir/` စသည့် tenant ခွဲထားပြီး auth engines, policies, identities သီးသန့်ထားနိုင်သည်။ Namespace lifecycle နှင့် delegation ကို သီးခြား security design လုပ်ပါ။ Existing mounts ကို namespace သို့ အလိုအလျောက် migrate မဖြစ်ပါ။

## 15. Token Lifecycle, Access Review and Offboarding

| Term | Meaning |
|---|---|
| Service token | Server-side tracked, normally renewable depending on role/config |
| Batch token | Limited lifetime, lightweight; cannot individually renew/revoke like service token |
| Renewable | Eligible token/lease ကို allowed lifetime အတွင်း renew လုပ်နိုင်ခြင်း |
| Explicit max TTL | Token hard lifetime cap |
| Periodic token | Valid renewals ရှိနေသရွေ့ period တစ်ခါစီ သက်တမ်းဆက်နိုင်; explicit max TTL ရှိလျှင် cap ရှိ |
| Orphan token | Parent token revocation နှင့် lifecycle ဆက်စပ်မှု မရှိသော token |

```sh
bao token lookup -field=policies
bao token renew
# Revoke only your verified non-root test token
bao token revoke -self
```

Root Token retirement ကို Section 26 ဖြင့် စီမံပါ။

### Offboarding steps

1. User ၏ active sessions, entity ID, group membership, access scope identify လုပ်ပါ။
2. Userpass account disable login via deletion (or corporate IdP disable), group memberships remove. Account deletion တစ်ခုတည်းက existing tokens အားလုံးကို အာမမခံပါ။
3. Admin session မှ token accessors list / lookup လုပ်၍ metadata username / entity_id ကို စစ်ပြီး relevant service tokens revoke လုပ်ပါ။ Batch tokens ရှိလျှင် TTL / parent / applicable revocation mechanisms ကို သီးခြားစစ်ပါ။
4. User ဖတ်နိုင်ခဲ့သည့် shared static credentials များ exposure assessment လုပ်၍ external system မှာ rotate ပြီး OpenBao update လုပ်ပါ။
5. Audit record နှင့် completion sign-off သိမ်းပါ။

```sh
bao list auth/token/accessors
bao write auth/token/lookup-accessor accessor=VERIFIED_ACCESSOR
bao token revoke -accessor VERIFIED_ACCESSOR
# After confirming account is the intended user:
# bao delete auth/userpass/users/linkarsoe
```

Accessor list အားလုံးကို revoke မလုပ်ပါနှင့်။ `VERIFIED_ACCESSOR` သည် token value မဟုတ်ပါ။ Monthly access review / role ownership / inactive users / prod exceptions စစ်ပါ။

## 16. AppRole Authentication for Backend Applications

Application ကို human username/password သို့မဟုတ် Root Token မပေးရ။ RoleID + SecretID မှတစ်ဆင့် short-lived Token ရယူပြီး allowed paths ဖတ်ပါ။ Application တစ်ခု / environment တစ်ခုစီ role သီးခြားထားပါ။

```text
Deployment system → deliver RoleID + short-lived SecretID (prefer wrapped)
Application → AppRole login → short-lived client token
Application → KV read using client token → use secret in memory
Application → renew/re-authenticate or receive new bootstrap credential
```

Root / authorized operator session:

```sh
bao auth list
# Only if missing:
bao auth enable approle
bao write auth/approle/role/coobs-pro-api \
  token_policies=coobs-pro-app \
  token_type=service \
  token_ttl=30m token_max_ttl=2h token_num_uses=0 \
  secret_id_ttl=24h secret_id_num_uses=5
bao read auth/approle/role/coobs-pro-api
```

TTL/use values သည် example ဖြစ်သည်။ 24h/5 uses ပြည့်သွားလျှင် re-authentication မရနိုင်သောကြောင့် delivery automation မရှိဘဲ production သို့ မတင်ပါနှင့်။ SecretID usage သည် login counts; token usage နှင့် မတူပါ။ Kubernetes/cloud workload identity ရှိလျှင် static bootstrap secret မလိုအပ်သော method ကို ပိုဦးစားပေးပါ။

### 16.1 RoleID and response-wrapped SecretID

```sh
bao read -field=role_id auth/approle/role/coobs-pro-api/role-id
bao write -wrap-ttl=5m -f auth/approle/role/coobs-pro-api/secret-id
```

ဒုတိယ command မှ wrapping token ရလာမည်။ Single-use token ဖြစ်၍ deployment system မှ securely deliver လုပ်ပါ။ Recipient က expected `creation_path` စစ်ပြီးမှ unwrap လုပ်ရမည်။ Wrapper TTL အတွင်း အသုံးပြုရမည်။ Token, secret ID output များကို chat / logs မပို့ရ။

For a controlled one-time lab test, raw SecretID generate လုပ်နိုင်သော်လည်း terminal output sensitive ဖြစ်သည်:

```sh
# Authorized operator, isolated lab only:
# bao write -f auth/approle/role/coobs-pro-api/secret-id
```

RoleID သည် identity identifier ဖြစ်ပြီး SecretID က credential ဖြစ်သည်။ SecretID ကို Git, compose YAML, Docker image, plaintext .env ထဲ မသိမ်းပါနှင့်။ Bootstrap credentials ကို approved secret delivery system / restricted file / container secret mount ဖြင့် ထည့်ပါ။

### 16.2 API routes

| Operation | Method / endpoint |
|---|---|
| AppRole login | POST `/v1/auth/approle/login` |
| Read KV v2 | GET `/v1/pro/data/coobs/application` |
| Renew token | POST `/v1/auth/token/renew-self` |
| Revoke session | POST `/v1/auth/token/revoke-self` |
| Unwrap | POST `/v1/sys/wrapping/unwrap` |

AppRole login response → `auth.client_token`; KV v2 response → `data.data`. `X-Vault-Token` သည် OpenBao API လက်ခံသော header name ဖြစ်သည်။

## 17. Bun / Node.js Integration and OpenBao Agent

### 17.1 Basic startup secret loader (JavaScript, Node.js/Bun)

Example က startup တစ်ကြိမ် authentication + KV read လုပ်ပြီး token revoke လုပ်သည်။ Continuous token renewal, dynamic secret lease handling, hot reload, response wrapping delivery တို့ကို မဆောင်ရွက်သေးပါ။ Production dynamic integration မှာ Agent / proper lifecycle implementation လိုသည်။ Application process က runtime memory မှာ secret ကို ထိန်းထားရပြီး log မထုတ်ရ။

Non-secret runtime config:

```dotenv
BAO_ADDR=https://vault
BAO_ROLE_ID_FILE=/run/secrets/bao_role_id
BAO_SECRET_ID_FILE=/run/secrets/bao_secret_id
```

`/run/secrets/...` paths တွင် approved deployment mechanism မှ files mount လုပ်ပေးရမည်။ Docker Compose file-based secrets က host plaintext files ကို encrypt မလုပ်ပေးပါ; permissions, source and delivery ကို ထိန်းပါ။

`src/config/openbao.js`:

```javascript
import { readFile } from "node:fs/promises";

const base = process.env.BAO_ADDR;
if (!base || new URL(base).protocol !== "https:") {
  throw new Error("BAO_ADDR must use HTTPS");
}

async function readCredential(path) {
  if (!path) throw new Error("Missing credential file path");
  const value = (await readFile(path, "utf8")).trim();
  if (!value) throw new Error("Empty credential file");
  return value;
}

async function request(path, { token, body, method = "GET" } = {}) {
  const response = await fetch(new URL(path, base), {
    method,
    headers: {
      ...(token ? { "X-Vault-Token": token } : {}),
      ...(body ? { "Content-Type": "application/json" } : {}),
    },
    body: body ? JSON.stringify(body) : undefined,
    redirect: "error",
    signal: AbortSignal.timeout(10000),
  });
  if (!response.ok) {
    // Do not log response body, auth headers or credential values.
    throw new Error(`OpenBao request failed: HTTP ${response.status}`);
  }
  return response.status === 204 ? null : response.json();
}

export async function loadApplicationSecrets() {
  const roleId = await readCredential(process.env.BAO_ROLE_ID_FILE);
  const secretId = await readCredential(process.env.BAO_SECRET_ID_FILE);
  const login = await request("/v1/auth/approle/login", {
    method: "POST",
    body: { role_id: roleId, secret_id: secretId },
  });
  const token = login?.auth?.client_token;
  if (!token) throw new Error("OpenBao did not issue a token");
  try {
    const result = await request("/v1/pro/data/coobs/application", { token });
    const data = result?.data?.data;
    if (!data || typeof data !== "object" || Array.isArray(data)) {
      throw new Error("Missing KV data");
    }
    return data;
  } finally {
    try {
      await request("/v1/auth/token/revoke-self", { token, method: "POST" });
    } catch {
      // Token will expire per its TTL; alert without exposing token.
      console.warn("OpenBao test token revocation failed");
    }
  }
}
```

Usage:

```javascript
import { loadApplicationSecrets } from "./src/config/openbao.js";
const secrets = await loadApplicationSecrets();
// Validate required keys here, then initialize application.
// Never console.log(secrets).
```

Node.js internal CA: process မစတင်မီ `NODE_EXTRA_CA_CERTS=/path/to/root-ca.crt` သတ်မှတ်ပါ။ Bun version/runtime က trusted CA setup ကို ဘယ်လို handle လုပ်သည်ကို သက်ဆိုင်ရာ official runtime documentation ဖြင့်စစ်ပါ။ OS trust store ထည့်ထားရုံဖြင့် runtime အားလုံး အလုပ်လုပ်မည်ဟု မယူဆပါနှင့်။ `NODE_TLS_REJECT_UNAUTHORIZED=0` မသုံးရ။ Startup failure တွင် fail closed လုပ်ပြီး retry/backoff strategy ကို service policy အတိုင်း စီမံပါ။

### 17.2 OpenBao Agent / Auto-Auth

Long-running app တွေအတွက် Agent က login, token renewal, re-authentication ကို handle လုပ်နိုင်သည်။ Agent config (example, on application host):

```hcl
vault {
  address = "https://vault"
  ca_cert = "/etc/openbao-agent/root-ca.crt"
}

auto_auth {
  method "approle" {
    mount_path = "auth/approle"
    config = {
      role_id_file_path = "/run/secrets/bao_role_id"
      secret_id_file_path = "/run/secrets/bao_secret_id"
    }
  }
  sink "file" {
    config = {
      path = "/run/openbao-agent/token"
    }
  }
}
```

```bash
bao agent -config=/etc/openbao-agent/agent.hcl
```

Agent run user နှင့် application user များအတွက် `/run/openbao-agent` permission, token file mode နှင့် ownership စစ်ပါ။ Role တွင် `token_num_uses=0` လိုသည်။ SecretID file removal behaviour default / version ကို စစ်ပြီး restart/re-authentication အတွက် fresh credential delivery plan လုပ်ပါ။ Read-only mounted file ဖြင့် agent မဖျက်နိုင်ခြင်း၊ SecretID reuse limit စသည် စမ်းသပ်ပါ။ Agent local API proxy / template rendering သုံးနိုင်သော်လည်း app နှင့် agent အကြား access boundary ထိန်းရမည်။

## 18. Database Secrets Engine — PostgreSQL Dynamic Credentials

KV ထဲတွင် database password သိမ်းခြင်းသည် static secret ဖြစ်သည်။ Database Secrets Engine က application တစ်ခုချင်းစီအတွက် TTL ပါသော database account အသစ်ထုတ်ပေးနိုင်ပြီး lease expire/revoke ဖြစ်လျှင် account ကို revoke လုပ်နိုင်သည်။ Existing PostgreSQL database HA / VIP နှင့် သုံးနိုင်သော်လည်း OpenBao node မှ reachable ဖြစ်ပြီး database TLS certificate မှန်ရမည်။

### 18.1 PostgreSQL prerequisites

Database Administrator က OpenBao အတွက် dedicated management account ဆောက်ရမည်။ PostgreSQL superuser account ကို မသုံးသင့်ပါ။ Dynamic roles create/drop လုပ်နိုင်သော privilege, target schema permissions ကို grant လုပ်နိုင်သည့် authority, network restrictions နှင့် TLS configure လုပ်ရမည်။ PostgreSQL version အလိုက် role administration rules ကွာခြားနိုင်သဖြင့် DBA က creation/revocation SQL ကို အတည်ပြုရမည်။

Example test database: `uat_db`, schema `public`, hostname `postgres.internal`, port `5432`. Actual DB VIP hostname နှင့် replace လုပ်ပါ။ Backend container သည် database hostname resolve လုပ်နိုင်ပြီး CA ကို trust လုပ်နိုင်ရန် configure လုပ်ရမည်။

```sh
bao secrets list
# Only if missing:
bao secrets enable -path=db-uat database
```

```sh
printf 'OpenBao database management password: '
IFS= read -r -s DB_PASSWORD
printf '\n'
if [ -n "$DB_PASSWORD" ]; then
  printf '%s' "$DB_PASSWORD" | bao write db-uat/config/coobs-postgresql \
    plugin_name=postgresql-database-plugin \
    allowed_roles=coobs-readonly \
    connection_url='postgresql://{{username}}:{{password}}@postgres.internal:5432/uat_db?sslmode=verify-full' \
    username=openbao_manager password=- \
    password_authentication=scram-sha-256
fi
unset DB_PASSWORD
```

`sslmode=verify-full` အတွက် database CA chain မှန်ကန်ရမည်။ Plugin TLS parameters နှင့် certificate trust path ကို version-specific reference မှ verify လုပ်ပါ။ `sslmode=disable` ဖြင့် production issue ကို မဖြေရှင်းပါနှင့်။

### 18.2 Dynamic role example (read-only)

```sh
SQL=$(cat <<'SQL'
CREATE ROLE "{{name}}" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}';
GRANT CONNECT ON DATABASE uat_db TO "{{name}}";
GRANT USAGE ON SCHEMA public TO "{{name}}";
GRANT SELECT ON ALL TABLES IN SCHEMA public TO "{{name}}";
SQL
)
bao write db-uat/roles/coobs-readonly \
  db_name=coobs-postgresql creation_statements="$SQL" \
  default_ttl=1h max_ttl=8h
unset SQL
```

ဤ SQL သည် example existing tables များအတွက်သာဖြစ်သည်။ Future tables, schema owners, role membership, revoke/drop dependencies ကို DBA က သီးခြားစီမံရမည်။ App များက session pool refresh နှင့် lease renewal လုပ်ရမည်။ Read-only role အတွက် DDL/DML privileges မပေးရ။

```sh
bao policy write coobs-db-read - <<'HCL'
path "db-uat/creds/coobs-readonly" {
  capabilities = ["read"]
}
HCL
```

Approved client token ဖြင့် `bao read db-uat/creds/coobs-readonly` စမ်းနိုင်သည်။ Output တွင် actual generated username/password နှင့် lease_id ပါမည်။ Output ကို logs/chat မပို့ပါနှင့်။

```sh
bao lease renew VERIFIED_LEASE_ID
bao lease revoke VERIFIED_LEASE_ID
```

Lease revoke က external database အပေါ် သက်ရောက်မှုရှိသည်။ Staging တွင် credential expiry, DB restart, failover, revoke behaviour အားလုံး စမ်းပါ။ Management credential rotate လုပ်မည်ဆိုလျှင် `db-uat/rotate-root/coobs-postgresql` endpoint နှင့် permissions ကို verify လုပ်၍ approved change လုပ်ပါ။ Production နှင့် UAT database engines / management accounts သီးခြားထားသင့်သည်။

## 19. PKI Secrets Engine — Certificate Issuance

PKI Secrets Engine က internal CA အဖြစ် certificate issue / revoke လုပ်နိုင်သည်။ OpenBao listener TLS အတွက် bootstrap CA သီးခြားရှိထားရမည်; OpenBao မရသည့်အခါ TLS renewal ကိုပါ ထိခိုက်နိုင်သည့် circular dependency မဖြစ်စေရ။ Production မှာ offline root CA နှင့် OpenBao-managed intermediate CA design ပိုသင့်တော်သည်။

### 19.1 Isolated lab root CA

**Existing CA များကို မပြောင်းပါနှင့်။** Example `pki-lab/` mount, domain `apps.example.internal` အတွက်သာ:

```sh
bao secrets enable -path=pki-lab pki
bao secrets tune -max-lease-ttl=8760h pki-lab
bao write -field=certificate pki-lab/root/generate/internal \
  common_name='Lab Internal CA' ttl=8760h > /tmp/lab-ca.crt
bao write pki-lab/config/urls \
  issuing_certificates=https://vault/v1/pki-lab/ca \
  crl_distribution_points=https://vault/v1/pki-lab/crl
bao write pki-lab/roles/internal-apps \
  allowed_domains=apps.example.internal \
  allow_subdomains=true allow_bare_domains=false \
  allow_any_name=false max_ttl=72h
```

Authorized test client တွင် issue permission:

```hcl
path "pki-lab/issue/internal-apps" {
  capabilities = ["update"]
}
```

```sh
# Output contains private key. Only run in controlled environment.
# bao write pki-lab/issue/internal-apps common_name=api.apps.example.internal ttl=24h
```

Certificate private key ကို endpoint response မှ securely install လုပ်ရမည်။ Application က CSR ကိုယ်တိုင် generate လုပ်ပြီး signing endpoint သုံးလျှင် private key ကို OpenBao မှာ generate မလုပ်ရတော့ပါ။ Production CA ကို lab example ဖြင့် မဆောက်ပါနှင့်။ Intermediate signing procedure, issuer configuration, revocation, CRL/OCSP reachability, renewal automation နှင့် CA rotation ကို PKI official guides အတိုင်း စီမံပါ။

## 20. Transit Secrets Engine and Other Engines

Transit သည် data encryption/decryption operation ကို centralized API အဖြစ်ပေးသည်။ Plaintext data ကို KV လို storage ထဲ မသိမ်းဘဲ ciphertext ကို application database တွင် သိမ်းထားနိုင်သည်။ OpenBao key များကို raw export မလုပ်ဘဲ encrypt/decrypt permission ပေးနိုင်သည်။

```sh
bao secrets enable transit
bao write -f transit/keys/coobs-application
```

Example application ACL (exact key only):

```hcl
path "transit/encrypt/coobs-application" {
  capabilities = ["update"]
}
path "transit/decrypt/coobs-application" {
  capabilities = ["update"]
}
```

Dummy text test:

```sh
PLAINTEXT=$(printf '%s' 'dummy-test' | base64 | tr -d '\n')
bao write transit/encrypt/coobs-application plaintext="$PLAINTEXT"
unset PLAINTEXT
```

Real plaintext ကို command arguments / output ထဲ မထည့်ပါနှင့်။ Ciphertext format တွင် version ပါနိုင်သည်; `bao write -f transit/keys/coobs-application/rotate` သည် key version အသစ်ထုတ်ပေးခြင်းဖြစ်ပြီး old ciphertext ကို automatic re-encrypt မလုပ်ပေးပါ။ Rewrap / key minimum version / backup policy ကို planned change အဖြစ် စီမံပါ။

| Other engine | Use case |
|---|---|
| SSH | SSH certificate signing / controlled access |
| RabbitMQ | Dynamic broker credentials |
| LDAP | Managed LDAP credentials |
| Kubernetes | Dynamic Kubernetes credentials |
| TOTP | One-time password generation/validation |
| Cubbyhole | Per-token temporary storage, response wrapping |

Engine များအားလုံးကို enable မလုပ်သင့်ပါ။ Business need ရှိသော engine များသာ enable လုပ်ပြီး version-specific plugin support, security, permission နှင့် lease behaviour စစ်ပါ။

## 21. Audit Logging and Security Events

Audit log သည် operational server log နှင့် မတူပါ။ User မည်သည့် API ကို access လုပ်သည်၊ request/response metadata, error, auth details စသည်တို့ကို security investigation အတွက် သုံးသည်။ Sensitive fields များကို ပုံမှန်အားဖြင့် HMAC လုပ်ထားသော်လည်း audit logs ကို confidential data အဖြစ် ကာကွယ်ပါ။ Raw logging ကို production တွင် မဖွင့်ပါနှင့်။

Section 6 တွင် declarative audit devices နှစ်ခု ထည့်ထားသည်။ OpenBao 2.3.2+ တွင် API/CLI မှ audit device creation လုပ်ရန် `unsafe_allow_api_audit_creation = true` လိုနိုင်သည်။ အဆိုပါ option သည် arbitrary file/network effects ရှိနိုင်သဖြင့် default off ထားပြီး configuration-driven audit ကို ပိုသင့်တော်သည်။ Existing audit devices ကို inspect လုပ်ပြီး duplicate path မသုံးရ။

```sh
bao audit list -detailed
```

**Host:**

```bash
sudo docker logs --tail 50 openbao
sudo docker exec openbao ls -lh /openbao/logs/
sudo docker exec openbao tail -n 5 /openbao/logs/audit.json
```

Audit records တွင် identifiers/path metadata ပါနိုင်သဖြင့် output ကို public channel မပေးရ။ Audit storage / external collector များကို သီးခြား failure domain ထားပါ။ Audit devices အားလုံး unavailable ဖြစ်လျှင် request failure ဖြစ်နိုင်သည်; disk-full monitoring အရေးကြီးသည်။ Stdout နှင့် file နှစ်ခုသည် same host failure domain ဖြစ်နေသေးသည်။

### Log rotation

Docker stdout log ကို Compose logging settings က rotate လုပ်ပေးသည်။ File audit log ကို သီးခြား rotate ရမည်။ Official file audit device rotation method တွင် file rename/create အပြီး OpenBao process ကို SIGHUP ပို့၍ file handle reopen လုပ်သည်။ Docker named volume path ကို direct edit လုပ်ခြင်းအစား approved rotation job / controlled bind mount design လုပ်ပါ။ SIGHUP က config reload ပါလုပ်နိုင်သဖြင့် audit config မပြောင်းထားကြောင်း စစ်ပါ။ Log retention, archive encryption, collector permissions, tamper-resistant storage နှင့် alerts စီမံပါ။

## 22. Monitoring and Health Checks

```bash
sudo docker ps
sudo docker stats --no-stream openbao
sudo docker logs --tail 100 openbao
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8200/v1/sys/health
curl -sS -o /dev/null -w '%{http_code}\n' https://vault/v1/sys/health
```

| Health code (default) | Meaning |
|---|---|
| 200 | Initialized, unsealed, active |
| 429 | Standby node |
| 501 | Not initialized |
| 503 | Sealed |

Health codes can be customized via health endpoint parameters. `standbyok=true` may be used by a load balancer only when standby forwarding is intended. `/_rp_health` returning 200 proves Nginx only, not OpenBao readiness. For application health, use `/v1/sys/health` and the actual expected status.

### Prometheus

Section 6 telemetry settings enable metric retention. Monitoring account should get dedicated read-only policy:

```sh
bao policy write bao-monitor - <<'HCL'
path "sys/metrics" {
  capabilities = ["read", "list"]
}
HCL
```

Prometheus configuration snippet:

```yaml
scrape_configs:
  - job_name: openbao
    scheme: https
    metrics_path: /v1/sys/metrics
    params:
      format: [prometheus]
    tls_config:
      ca_file: /etc/prometheus/internal-root-ca.crt
    authorization:
      type: Bearer
      credentials_file: /run/secrets/openbao-monitor-token
    static_configs:
      - targets: ["vault:443"]
```

Monitoring token ကို root မသုံးရ။ Dedicated renewable/rotatable credential delivery and expiry alerts လိုသည်။ Standby metrics behaviour အတွက် official telemetry reference ကို စစ်ပါ။

| Alert | Suggested initial trigger |
|---|---|
| Service unavailable / sealed | Any unexpected state |
| Raft quorum / leader | Loss of quorum or sustained unexpected leader changes |
| Audit sink error | Any sustained failures |
| Storage / audit disk | 70% warning, 85% critical (tune to growth) |
| CPU / RAM | Sustained resource saturation |
| TLS expiration | 30 days warning, 7 days critical |
| Backup freshness | Latest valid backup older than agreed RPO |
| Auth failure / lockout | Unusual increase relative to baseline |
| Lease revoke errors | Sustained failure; investigate external systems |

## 23. Backup and Disaster Recovery

Snapshot က KV versions, policies, auth configuration နှင့် other stored data များကိုပါ ပါဝင်နိုင်သဖြင့် sensitive backup ဖြစ်သည်။ Encrypt at rest, off-host storage, restricted restore permissions, retention, integrity verification လိုသည်။ Snapshot တစ်ခုတည်းဖြင့် TLS key, external CA, server config, audit logs, seal keys နှင့် infrastructure recovery အားလုံး မရနိုင်ပါ။ သီးခြား backup ထားရမည်။

### 23.1 Raft backup policy and manual backup

Storage Type `raft` ဖြစ်မှ ဤ command သုံးပါ။ Active node ကို တိုက်ရိုက် connect လုပ်ပါ။ Backup token အတွက် exact snapshot read path ပေးပါ:

```sh
bao policy write bao-backup - <<'HCL'
path "sys/storage/raft/snapshot" {
  capabilities = ["read"]
}
HCL
```

Use authorized operator / dedicated backup token (not shared root) in private CLI session. Container path `/tmp` ထဲ snapshot ထုတ်ပြီး host သို့ ကူးမည့် example:

```sh
umask 077
SNAP="/tmp/openbao-$(date -u +%Y%m%dT%H%M%SZ).snap"
bao operator raft snapshot save "$SNAP"
printf '%s\n' "$SNAP"
```

**Host, separate terminal:** replace exact timestamp with output above.

```bash
sudo install -d -m 0700 /var/backups/openbao
sudo docker cp openbao:/tmp/openbao-YYYYMMDDTHHMMSSZ.snap /var/backups/openbao/
sudo chmod 600 /var/backups/openbao/*.snap
sudo sha256sum /var/backups/openbao/openbao-YYYYMMDDTHHMMSSZ.snap
```

After successful verified copy, delete the exact temporary container file. Store encrypted off-host copy + checksum manifest. Automated backup job ကို dedicated auth/role ဖြင့် implement လုပ်ပြီး failure alert, retention and restore drill ထည့်ပါ။ `docker cp` လုပ်နိုင်သူက Docker root-equivalent access ရှိသည်။ Backup job account ကို least privilege ဖြင့် သီးခြားစီမံပါ။

### 23.2 Restore procedure (disaster recovery exercise)

> Restore သည် snapshot အချိန်က data ဖြင့် current cluster ကို ပြန်အစားထိုးသည့် destructive operation ဖြစ်သည်။ Live system မှာ rehearsal မလုပ်ပါနှင့်။

1. Snapshot integrity, source version, storage backend, seal type, key shares, recovery credentials နှင့် change approval verify လုပ်ပါ။
2. Isolated test node/cluster ပြင်ပါ။ Dynamic DB/cloud credentials revoke/rotation စသည် production systems ကို ထိခိုက်စေနိုင်သောကြောင့် restored lab မှ production networks သို့ outbound connectivity ပိတ်ပါ။
3. Snapshot file ကို protected path သို့ကူးပါ။ Active node ၏ authenticated session သုံးပါ။
4. Restore target seal keys နှင့် snapshot source keys ကို verify လုပ်ပါ။ New cluster သို့ restore လုပ်ရာတွင် seal mismatch ရှိနိုင်သည်။ Forced restore ကို documentation နှင့် approved DR runbook အတိုင်းသာ လုပ်ပါ။

```sh
# Do NOT run on the current production cluster:
# bao operator raft snapshot restore /protected/verified-backup.snap
```

5. Status, unseal, policies, dummy secret, auth login, lease behaviour, audit config, TLS, health အားလုံး verify လုပ်ပါ။ RTO/RPO ကို မှတ်တမ်းတင်ပါ။ Source snapshot seal keys မရှိပါက restore ပြီးလျှင် data decrypt မရနိုင်ပါ။

### 23.3 Backup checklist

| Item | Strategy |
|---|---|
| Raft data | Consistent Raft snapshot |
| PostgreSQL backend (if used) | DBA-managed consistent backup/PITR, not Raft snapshot |
| Config / policy files | Version-controlled, no actual secret values |
| TLS private keys / CA chain | Protected encrypted backup |
| Unseal/recovery keys | Independent key custodians, offline secure copies |
| Audit logs | Central restricted archive with retention |
| Deployment metadata | Image digest/version, node IDs, network/DNS configuration |

## 24. High Availability (HA) — 3-node Raft Cluster

Single-node မလုံလောက်သော production availability requirements အတွက် dedicated nodes 3 လုံး သို့မဟုတ် 5 လုံးထားနိုင်သည်။ Raft majority quorum လိုသည်။ 3 voters → quorum 2 → 1 failure tolerate; 5 voters → quorum 3 → 2 failures tolerate. Nodes များကို failure domains သီးခြားထားပါ။ Load Balancer က storage HA အစားထိုးမပေးပါ။

```text
Clients -> HA Load Balancer / Reverse Proxy :443
                    | verified HTTPS :8200
          +---------+---------+
          |         |         |
      openbao-01 openbao-02 openbao-03
          <------ Raft / cluster :8201 ------>
              Independent persistent disks
```

| Node | Example hostname | API | Cluster |
|---|---|---|---|
| 1 | bao-01.example.internal | TCP 8200 | TCP 8201 |
| 2 | bao-02.example.internal | TCP 8200 | TCP 8201 |
| 3 | bao-03.example.internal | TCP 8200 | TCP 8201 |

Example hostnames သာဖြစ်သည်။ Actual IP allocation မသိသဖြင့် IP မတီထွင်ထားပါ။ TLS certificate တစ်ခုစီတွင် node-specific DNS SAN ပါရမည်။ Client VIP hostname အတွက် Load Balancer certificate သီးခြားလိုသည်။

### 24.1 Node configuration pattern

Each node: separate persistent data path / node_id, real reachable `api_addr` and `cluster_addr`, TLS enabled. Single-node loopback cluster configuration ကို HA သို့ copy မလုပ်ရ။ Node 2 configuration example (adjust names/paths for other nodes):

```hcl
ui = true
api_addr = "https://bao-02.example.internal:8200"
cluster_addr = "https://bao-02.example.internal:8201"
cluster_name = "internal-openbao-ha"

storage "raft" {
  path = "/openbao/file"
  node_id = "openbao-02"
  retry_join {
    leader_api_addr = "https://bao-01.example.internal:8200"
    leader_ca_cert_file = "/openbao/tls/root-ca.crt"
  }
  retry_join {
    leader_api_addr = "https://bao-03.example.internal:8200"
    leader_ca_cert_file = "/openbao/tls/root-ca.crt"
  }
}
listener "tcp" {
  address = "0.0.0.0:8200"
  cluster_address = "0.0.0.0:8201"
  tls_cert_file = "/openbao/tls/node.crt"
  tls_key_file = "/openbao/tls/node.key"
  tls_min_version = "tls12"
}
```

Node 1 new cluster seed တွင် retry_join မလိုဘဲ initialize တစ်ကြိမ်လုပ်ပါ။ Node 2/3 ကို empty storage မှ start → join via retry_join or manual join → same existing key quorum ဖြင့် unseal (Shamir) လုပ်ပါ။ **Node 2/3 တွင် `bao operator init` မလုပ်ရ။** Docker nodes များအတွက် API/cluster port mappings ကို restricted LAN address သို့ publish လုပ်ပြီး firewall enforce လုပ်ပါ။ Node data volumes ကို share မလုပ်ရ။ Audit configuration all nodes မှာ consistent ဖြစ်ရမည်။

```sh
# On active node, authenticated operator:
bao operator raft list-peers
bao operator raft autopilot state
bao status
```

Expected: three distinct voting peers, one leader, healthy cluster. Load Balancer က `/v1/sys/health` HTTP 200 ကို active readiness အဖြစ်သုံးနိုင်သည်။ Active-only routing သို့မဟုတ် tested standby forwarding design တစ်ခုကို ရွေးပါ။ Nginx OSS passive checks တစ်ခုတည်းက sealed/standby readiness သိနိုင်မည်ဟု မယူဆပါနှင့်; HAProxy or health-aware LB သုံးနိုင်သည်။ TLS upstream verify, DNS resolution, redirects/retries နှင့် LB failover ကို staging မှာ စစ်ပါ။ Non-idempotent write requests ကို unsafe retry မလုပ်ပါနှင့်။

### 24.2 Failover and maintenance

- One node at a time restart/upgrade, peer health and quorum restore ဖြစ်မှ next node ကိုလုပ်ပါ။
- Shamir unseal ကို node တစ်လုံးချင်းစီ ပြန်လုပ်ရနိုင်သည်။ Auto Unseal သုံးပါက KMS/HSM availability နှင့် recovery key custody ကို စီမံပါ။ Auto Unseal သည် backup အစားမဟုတ်ပါ။
- Failed peer remove/rejoin operation ကို current leader, quorum, node ID နှင့် disk state အတည်ပြုပြီး official recovery guide အတိုင်းလုပ်ပါ။
- Existing single-node data ကို HA သို့ migrate/add peers လုပ်မည်ဆိုလျှင် backup နှင့် maintenance plan လိုသည်။ Storage backend ပြောင်းခြင်းကို volume path edit လုပ်ရုံဖြင့် မလုပ်ရ။

## 25. Upgrade and Rollback

1. Current version / storage backend / image digest / configuration backup စစ်ပါ။ Official release notes, intermediate version-specific upgrade notes နှင့် security advisories ဖတ်ပါ။
2. Raft snapshot (or storage-specific backup) ယူပြီး isolated restore test လုပ်ပါ။
3. Staging မှာ login, KV, AppRole, dynamic secrets, audit, TLS, backup restore verify လုပ်ပါ။
4. Compose `image` tag ကို approved version/digest သို့ ပြောင်းပါ။ `latest` မသုံးသင့်ပါ။
5. Single-node maintenance window မှာ graceful restart, unseal, health and application tests လုပ်ပါ။ HA တွင် official HA upgrade ordering ကို လိုက်နာပါ။

```bash
cd /opt/openbao
sudo docker compose config -q
sudo docker compose pull
sudo docker compose up -d
sudo docker exec openbao bao version
sudo docker exec openbao bao status
```

Upgrade မတိုင်မီ backup မှန်ကန်ကြောင်း မစစ်ရသေးလျှင် commands မလုပ်ရ။ Downgrade ကို old image tag တစ်ခုတည်း ပြန်သတ်မှတ်ခြင်းဖြင့် အာမခံမရပါ; storage format ပြောင်းနိုင်သည်။ Rollback လုပ်မည်ဆို old version + matching pre-upgrade data backup + seal keys နှင့် DR approval လိုသည်။

## 26. Root Token, Key Rotation and Hardening

### 26.1 Root Token handling

Initial Root Token ကို daily login, developer access, backend .env, automated backup အတွက် မသုံးရ။ Temporary admin credentials, named user accounts နှင့် narrow policies သုံးပါ။ Key custodians / emergency recovery procedure အတည်ပြုပြီး staging rehearsal လုပ်ပါ။ Root Token ကို retire/revoke မလုပ်မီ existing automation မမှီခိုကြောင်း, daily admin login / required privileged operations / disaster recovery paths စမ်းသပ်ပြီး child tokens/leases impact စစ်ပါ။

```sh
# ONLY after approved retirement plan; verify current token is intended root token.
# bao token revoke -self
```

OpenBao 2.6+ မှာ `bao operator generate-root` သည် authenticated `sys/generate-root-token` endpoint ကို သုံးသည်။ Version အဟောင်းက unauthenticated recovery route နှင့် မတူပါ။ Authorized recovery token/policy နှင့် quorum လိုအပ်ချက်ကို installed version docs အတိုင်း ကြိုတင်တည်ဆောက်ပြီး test လုပ်ပါ။ Admin login တစ်ခုတည်းရှိရုံဖြင့် root recovery အာမခံမရပါ။ Authenticated recovery privilege မရှိတော့ပါက legacy unauthenticated recovery endpoint ကို အမြဲဖွင့်ထားမည့်အစား approved maintenance/restricted listener procedure အတိုင်း အချိန်တိုအတွင်းသာ အသုံးပြုရမည်။ ပြီးလျှင် ပိတ်ပါ။

### 26.2 Unseal key rotation vs encryption key rotation

| Operation | What changes |
|---|---|
| `operator rotate-keys` (2.4+) | Unseal/recovery key shares, threshold |
| `operator rekey` | Older/deprecated command; version check required |
| `operator rotate` | Underlying barrier encryption key |
| KV password update | Stored secret value only; external service password not automatically changed |
| Transit key rotate | New transit key version; old ciphertext may still need rewrap |

အရင် key shares များ chat/screenshot ထဲ ထည့်ထားဖူးပါက တကယ်သုံးနေသည့် keys ဖြစ်လျှင် exposed အဖြစ် သတ်မှတ်ပြီး approved key rotation လုပ်ပါ။ Root Token သို့မဟုတ် secret values ပါ ပေါက်ကြားခဲ့ပါက သီးခြား revoke/rotate လုပ်ရမည်။ Snapshot restore အတွက် old key custody လိုနိုင်ကြောင်း စဉ်းစားပါ။

```sh
bao version
bao operator rotate-keys -help
# Authorized rotation ceremony only, unsealed and current quorum available:
# bao operator rotate-keys -init -key-shares=5 -key-threshold=3 -verify
```

Initialization response nonce နှင့် verification steps ကို official docs အတိုင်း လိုက်နာရမည်။ New shares ကို independently verify ပြီး custodian records update လုပ်ပါ။ CLI version အလိုက် flags ကွာနိုင်သဖြင့် blind command run မလုပ်ပါနှင့်။

### 26.3 Hardening checklist

| Control | Standard |
|---|---|
| TLS | Verify certificate chain/hostname, TLS 1.2+; end-to-end for production |
| Access | Named accounts / SSO / MFA, least privilege, separate service identities |
| Storage | Encrypted persistent storage, no ephemeral dev mode |
| Network | Private endpoint, restrict 8200/8201, management VLAN, no direct public exposure |
| Host | Harden SSH, restrict root and Docker access, patch OS, restrict swap/core dumps |
| Secrets | Never in Git, logs, image layers, shared spreadsheets, screenshots |
| Audit | Multiple sinks, off-host collection, retention, alerts |
| Backup | Encrypted off-host backups, restore tests, key custody |
| Root | Controlled emergency use, documented version-specific recovery |
| Token TTL | Short-lived, revocation and renewal strategy |
| Monitoring | Health, quorum, disk, seal, TLS expiry, audit and backup alarms |
| Updates | Version pinning, verified release artifacts, staged upgrades |

## 27. Troubleshooting — Existing `linkarsoe` User Login 403

### 27.1 Known evidence from the existing server

- Ubuntu host မှာ `bao` command not found — CLI သည် Docker container ထဲရှိနေသည်။
- `-no-store and -no-print cannot be used together` — invalid CLI option combination; authentication request မရောက်သေး။
- Valid userpass login command မှ `PUT http://127.0.0.1:8200/v1/auth/userpass/login/linkarsoe` → 403 `permission denied` — request သည် OpenBao endpoint ရောက်ပြီး server က reject လုပ်သည်။ Nginx မဖြတ်သော direct container test ဖြစ်၍ proxy/TLS မူလအကြောင်းရင်း မဖြစ်နိုင်သလောက် နည်းသည်။
- `bao read auth/userpass/users/linkarsoe` / `bao auth tune ...` → 403 — current CLI session တွင် admin token မရှိခြင်း သို့မဟုတ် policy မလုံလောက်ခြင်း ဖြစ်နိုင်သည်။ Browser login သည် CLI ကို authenticate မလုပ်ပေးပါ။
- Actual account config / lockout status မသိသေးသဖြင့် root cause အတည်မပြုနိုင်သေးပါ။

### 27.2 Step 1 — Stop repeated login attempts; verify admin session

Ubuntu host:

```bash
sudo docker exec -it openbao sh
```

Container shell:

```sh
unset BAO_TOKEN VAULT_TOKEN
export BAO_ADDR=http://127.0.0.1:8200
export BAO_TOKEN_PATH="$(mktemp)"
chmod 600 "$BAO_TOKEN_PATH"
trap 'rm -f "$BAO_TOKEN_PATH"' EXIT
bao status
bao login -no-print
bao token lookup -field=policies
```

Root Token ကို hidden prompt ထဲသာထည့်ပါ။ `[root]` မရလျှင် user management commands မဆက်လုပ်ရ။ Existing authorized admin policy သုံးမည်ဆို exact capabilities verify လုပ်ပါ။

### 27.3 Step 2 — Check auth mount and user existence

```sh
bao auth list -detailed
bao list auth/userpass/users
bao read auth/userpass/users/linkarsoe
bao read sys/auth/userpass/tune
```

`userpass/` mount မှန်ရမည်။ Mount accessor ကို actual output မှ ယူပါ။ User မတွေ့လျှင် namespace / custom mount path မှားနေခြင်း စစ်ပါ။ `BAO_NAMESPACE` / `VAULT_NAMESPACE` နှင့် UI namespace တူရမည်။

### 27.4 Step 3 — Check lockout

```sh
bao read -format=json sys/locked-users
```

Default lockout threshold 5 failed attempts; lockout duration 15 minutes; counter reset 15 minutes. Custom config ကွာနိုင်သည်။ `linkarsoe` ပါလျှင် authorized admin ဖြင့် unlock လုပ်ပါ။

```sh
# Replace MOUNT_ACCESSOR with verified auth_userpass_... value.
bao write -f sys/locked-users/MOUNT_ACCESSOR/unlock/linkarsoe
bao read -format=json sys/locked-users
```

Account lockout feature ကို disable လုပ်စရာ မလိုပါ။ Login repeatedly စမ်းခြင်းကြောင့် lockout ပြန်ဖြစ်နိုင်သည်။ Lockout မရှိလျှင် next step သို့သွားပါ။

### 27.5 Step 4 — Check user configuration and reset password if approved

```sh
bao read auth/userpass/users/linkarsoe
```

`token_bound_cidrs`, `token_strictly_bind_ip` (if present), `token_num_uses`, `token_type`, `token_ttl`, identity entity disabled state, mount policies နှင့် namespace ကို စစ်ပါ။ IP restriction ကို security approval မရှိဘဲ ဖြုတ်မပစ်ရ။ Password မှန်မမှန်ကို hash read ထုတ်ပြီး recover မလုပ်နိုင်ပါ။ Account owner နှင့် secure password reset လုပ်ပါ။

```sh
printf 'New password: '
IFS= read -r -s NEW_PASSWORD
printf '\n'
if [ -n "$NEW_PASSWORD" ]; then
  printf '%s' "$NEW_PASSWORD" | bao write auth/userpass/users/linkarsoe/password password=-
fi
unset NEW_PASSWORD
```

Success ဖြစ်လျှင် account lockout status ပြန်စစ်ပါ။ Password change တစ်ခုတည်းက active tokens revoke မဖြစ်နိုင်ပါ။

### 27.6 Step 5 — Retry in independent developer session

Ubuntu host, new terminal:

```bash
sudo docker exec -it openbao sh
```

```sh
unset BAO_TOKEN VAULT_TOKEN
export BAO_ADDR=http://127.0.0.1:8200
export BAO_TOKEN_PATH="$(mktemp)"
chmod 600 "$BAO_TOKEN_PATH"
trap 'rm -f "$BAO_TOKEN_PATH"' EXIT
bao login -no-print -method=userpass -path=userpass username=linkarsoe
printf 'Exit code: %s\n' "$?"
```

- `0` → Authentication works. Now run `bao token lookup -field=policies` and verify allowed/denied paths.
- `403` → Authentication still fails. Check actual server version, lockout, identity state, CIDR, custom auth mount/namespace and audit request error. Do not repeatedly retry.
- CLI works / UI fails → browser login method, mount, namespace, TLS, URL, session/cookie, reverse proxy, browser Network response ကိုစစ်ပါ။

Root/admin terminal မှ `bao auth tune -listing-visibility=unauth userpass/` သည် UI discovery ကိုပြင်ခြင်းသာ ဖြစ်ပြီး CLI login 403 ကို ဖြေရှင်းသည့် command မဟုတ်ပါ။

### 27.7 Decision table

| Problem | Check | Action |
|---|---|---|
| `bao: command not found` | `sudo docker exec openbao bao version` | Use container CLI or install verified native CLI |
| Invalid CLI flags | `bao login -help` | Use `-no-print` alone in temp token session |
| Login 403 | Auth path, lockout, password, entity, CIDR | Admin inspection, unlock/reset if approved |
| Secret API 403 after login | `bao token capabilities ACTUAL_PATH` | Fix minimal ACL policy, verify mount/namespace |
| User UI not showing auth | auth mount tune / listing visibility | `-listing-visibility=unauth` if appropriate |
| UI not showing secret engine | Actual mount, KV version and metadata list | Grant required paths only |
| `503` | `bao status` | Unseal with approved quorum; check backend state |
| `501` | Volume mapping / initialized state | Do not init existing server; recover correct storage |
| `502` via Nginx | `curl -i http://127.0.0.1:8200/v1/sys/health` | Inspect upstream/port/scheme/container |
| `504` via Nginx | Service logs, network, disk, Raft quorum | Diagnose underlying service, not timeout alone |
| Certificate unknown authority | CA / trust store | Install verified CA, not TLS skip |
| Certificate hostname mismatch | SAN and URL | Reissue correct cert or use matching hostname |
| Audit errors / disk full | `df -h`, audit sinks, logs | Restore healthy sink/storage, no blind audit disable |
| Raft quorum lost | peer state, connectivity, node health | Official recovery runbook, restore approved quorum |
| After restart sealed | Shamir / Auto Unseal | Approved key quorum or KMS diagnostics |
| Docker permission denied | volume owner / mode / runtime UID | Fix minimum required permission, not chmod 777 |

## 28. Alternative Native Ubuntu Installation

Docker deployment နှင့် native systemd deployment ကို server တစ်ခုတည်းပေါ် port 8200 ဖြင့် parallel မလုပ်ရ။ Existing data volume ကို native directory သို့ ရိုးရိုး copy လုပ်မည်ဆို data corruption / permission / storage compatibility issue ဖြစ်နိုင်သည်။ Supported snapshot/migration procedure ကို သုံးပါ။

Official OpenBao downloads page တွင် architecture / distribution အတွက် DEB package ရှိသည်။ Ubuntu 26.04.1 support နှင့် dependency compatibility ကို verify လုပ်ပါ။

```bash
uname -m
dpkg --print-architecture
# Download appropriate .deb and signed checksums from official release.
# Verify official signing key fingerprint independently and verify signature.
gpg --verify checksums.txt.gpgsig checksums.txt
sha256sum --ignore-missing --check checksums.txt
# Replace filename with the verified downloaded package.
sudo apt install ./OPENBAO_PACKAGE.deb
bao version
systemctl cat openbao
```

Native config normally `/etc/openbao/openbao.hcl`. Actual service user / data paths inspect လုပ်ပါ။ Example native config with TLS termination at Nginx (same host only):

```hcl
ui = true
api_addr = "https://vault"
cluster_addr = "https://127.0.0.1:8201"
storage "raft" {
  path = "/var/lib/openbao/raft"
  node_id = "openbao-01"
}
listener "tcp" {
  address = "127.0.0.1:8200"
  cluster_address = "127.0.0.1:8201"
  tls_disable = true
}
```

```bash
# Verify actual service User/Group first, then set directory permissions.
sudo install -d -m 0700 -o openbao -g openbao /var/lib/openbao/raft
sudo -u openbao bao operator validate-config -config=/etc/openbao/openbao.hcl
sudo systemctl enable --now openbao
sudo systemctl status openbao --no-pager
sudo journalctl -u openbao -n 100 --no-pager
export BAO_ADDR=http://127.0.0.1:8200
bao status
```

Service user example `openbao` ဖြစ်သည်; package unit user မတူလျှင် adjust လုပ်ပါ။ Native version မှာ Docker-only `/openbao/file` path မသုံးရ။ Audit, TLS, initialization and access policies ကို relevant sections အတိုင်း ပြန်သတ်မှတ်ပါ။ `systemctl cat openbao` တွင် `MemorySwapMax=0` ကဲ့သို့ hardening settings စစ်ပါ။

## 29. Windows PowerShell / Docker Desktop Lab

Windows ကနေ OpenBao test လုပ်ချင်လျှင် Docker Desktop Linux containers mode သုံးနိုင်သည်။ Fresh lab only; production Ubuntu server volume ကို မသုံးရ။ Section 5 Compose နှင့် Section 6 HCL ကို `E:\VAULT` လို project folder တစ်ခုမှာ ထားနိုင်သည်။ Lab မှာ `api_addr` ကို `http://localhost:8200` သို့ပြောင်းပြီး port publish ကို loopback ပဲထားပါ။ LAN users အား HTTP endpoint မပေးရ။

```powershell
Set-Location E:\VAULT
docker version
docker compose version
docker compose config -q
docker compose up -d
docker ps
docker exec -it openbao sh
```

Container `/ $` prompt ရောက်မှ Linux shell commands (`export`, `unset`, `bao`, `trap`, heredoc) သုံးပါ။ PowerShell မှ `sudo`, POSIX `export`, `$(mktemp)` မသုံးရ။ Existing Windows lab instance initialized ဖြစ်နေပါက Section 4 inspection principle အတိုင်း data volume မဖျက်ရ။ Browser lab URL `http://localhost:8200/ui/`.

## 30. Quick Command Reference

| Task | Command (inside container or native CLI) |
|---|---|
| Version | `bao version` |
| Status | `bao status` |
| CLI help | `bao -help` |
| API path help | `bao path-help auth/userpass/users/linkarsoe` |
| Login, hidden token prompt | `bao login -no-print` |
| User login, hidden password prompt | `bao login -no-print -method=userpass username=linkarsoe` |
| Policy check | `bao token lookup -field=policies` |
| Permission check | `bao token capabilities uat/data/coobs/application` |
| Auth list | `bao auth list -detailed` |
| User list | `bao list auth/userpass/users` |
| Read account settings | `bao read auth/userpass/users/linkarsoe` |
| Locked users | `bao read sys/locked-users` |
| Policy list | `bao policy list` |
| Engine list | `bao secrets list -detailed` |
| KV list | `bao kv list -mount=uat coobs` |
| KV metadata | `bao kv metadata get -mount=uat coobs/application` |
| Audit devices | `bao audit list -detailed` |
| Raft peers | `bao operator raft list-peers` |
| Raft backup | `bao operator raft snapshot save FILE.snap` |
| Token renew | `bao token renew` |
| Unseal | `bao operator unseal` |

Host commands: `sudo docker ps`, `sudo docker exec -it openbao sh`, `sudo docker logs --tail 100 openbao`, `sudo nginx -t`, `sudo systemctl reload nginx`, `sudo ss -lntp`.

## 31. Deployment Acceptance Checklist

### Infrastructure

- [ ] OS, architecture, clock, DNS and actual IP confirmed.
- [ ] Existing storage inspected; fresh initialization only on intended empty volume.
- [ ] OpenBao image version/digest pinned; non-dev server configuration.
- [ ] Raft volume survives controlled restart; unseal procedure tested.
- [ ] Docker access restricted; 8200/8201 not unintentionally exposed.
- [ ] Nginx HTTPS certificate SAN correct; client CA trust works; backend TLS strategy approved.
- [ ] `nginx -t`, OpenBao config validation, health checks pass.

### Access control

- [ ] Admin named account works without root token.
- [ ] Developer can authenticate via UI and CLI.
- [ ] Developer can access assigned UAT path only; cannot read Production or destroy secrets.
- [ ] Read-only user cannot write/delete.
- [ ] AppRole token reads only service-specific secrets; renewal/re-authentication tested.
- [ ] Offboarding and token revoke test completed.
- [ ] Root recovery and key custody procedure approved; exposed credentials rotated if applicable.

### Operations

- [ ] Audit devices healthy and logs collected off-host.
- [ ] Health, certificate expiry, disk and backup monitoring configured.
- [ ] Snapshot backup verified and isolated restore drill passed.
- [ ] Maintenance window, recovery contacts, RPO/RTO documented.
- [ ] HA required? If yes, 3/5 node quorum and LB failover tested before production acceptance.

## 32. Official Documentation and Reference Links

အောက်ပါ links များသည် official documentation / release references ဖြစ်သည်။ ဤ guide သည် 2.7.x baseline အပေါ် practical examples ဆောက်ထားပြီး installed version နှင့် exact UI/API differences ကို verify လုပ်ရမည်။

| Topic | Reference |
|---|---|
| Main docs | <https://openbao.org/docs/> |
| Release notes and artifacts | <https://github.com/openbao/openbao/releases> |
| Installation and signatures | <https://openbao.org/docs/install/> |
| Docker Engine on Ubuntu | <https://docs.docker.com/engine/install/ubuntu/> |
| Server config | <https://openbao.org/docs/configuration/> |
| UI | <https://openbao.org/docs/configuration/ui/> |
| Raft storage | <https://openbao.org/docs/configuration/storage/raft/> |
| Integrated Storage concepts | <https://openbao.org/docs/concepts/integrated-storage/> |
| Seal and unseal | <https://openbao.org/docs/concepts/seal/> |
| CLI reference | <https://openbao.org/docs/commands/> |
| Token helpers | <https://openbao.org/docs/commands/token-helper/> |
| Userpass | <https://openbao.org/docs/auth/userpass/> |
| Userpass API | <https://openbao.org/docs/api/auth/userpass/> |
| Account lockout API | <https://openbao.org/docs/api/system/user-lockout/> |
| ACL policies | <https://openbao.org/docs/concepts/policies/> |
| KV v2 | <https://openbao.org/docs/secrets/kv/kv-v2/> |
| AppRole | <https://openbao.org/docs/auth/approle/> |
| Response wrapping | <https://openbao.org/docs/concepts/response-wrapping/> |
| Agent Auto-Auth | <https://openbao.org/docs/agent-and-proxy/autoauth/> |
| Namespace isolation | <https://openbao.org/docs/concepts/namespaces/> |
| Database engine | <https://openbao.org/docs/secrets/databases/> |
| PostgreSQL plugin | <https://openbao.org/docs/secrets/databases/postgresql/> |
| PKI | <https://openbao.org/docs/secrets/pki/setup/> |
| Transit | <https://openbao.org/docs/secrets/transit/> |
| Audit devices | <https://openbao.org/docs/audit/> |
| Declarative audit | <https://openbao.org/docs/configuration/audit/> |
| Audit log rotation | <https://openbao.org/docs/audit/file/> |
| Telemetry | <https://openbao.org/docs/configuration/telemetry/> |
| Health API | <https://openbao.org/docs/api/system/health/> |
| Raft operations/snapshot | <https://openbao.org/docs/commands/operator/raft/> |
| Upgrades | <https://openbao.org/docs/guides/upgrade/> |
| Key shares rotation | <https://openbao.org/docs/commands/operator/rotate-keys/> |
| Root token recovery | <https://openbao.org/docs/commands/operator/generate-root/> |
| HTTP API | <https://openbao.org/api-docs/> |
| Nginx proxy module | <https://nginx.org/en/docs/http/ngx_http_proxy_module.html> |
| Nginx SSL module | <https://nginx.org/en/docs/http/ngx_http_ssl_module.html> |

---

**End of guide.**  
လက်ရှိ `linkarsoe` login issue အတွက် Section 27 ကို အရင်ဖတ်ပါ။ Existing data မဖျက်ဘဲ admin session, lockout, account settings စစ်ဆေးခြင်းက စတင်သင့်သည့်အချက်ဖြစ်သည်။
