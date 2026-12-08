# OpenBao — Installation & Configuration Guide

OpenBao ကို Ubuntu Server ပေါ်တွင် Docker Compose ဖြင့် install လုပ်ခြင်း၊ persistent storage, TLS, Nginx Reverse Proxy, audit logging, monitoring, backup/restore နှင့် High Availability တည်ဆောက်ခြင်းအတွက် အသုံးပြုနိုင်သည့် guide ဖြစ်သည်။ Native Ubuntu နှင့် Windows Docker Desktop နည်းလမ်းများကိုလည်း သီးခြားထည့်သွင်းထားသည်။

OpenBao 2.7.x ကို reference baseline အဖြစ် သတ်မှတ်ထားပြီး Docker image example သည် `2.7.3` ဖြစ်သည်။ Ubuntu 26.04.1 LTS ကို အဓိက platform အဖြစ် အသုံးပြုထားသည်။ Version နှင့် deployment environment အလိုက် command/configuration ကွာနိုင်သဖြင့် production မတင်မီ staging တွင် validate လုပ်ပါ။

> IP `172.20.10.99/24`, interface `ens34`, hostname `vault` နှင့် FQDN `vault.example.internal` တို့သည် configuration examples ဖြစ်သည်။ Actual network, DNS နှင့် storage paths အတိုင်း အစားထိုးပါ။ Existing deployment ကို ပြန်တည်ဆောက်မည့်အစား inspection အပိုင်းကို အရင်လုပ်ပါ။

Authentication, ACL policies, user accounts, KV secrets နှင့် Application integration အတွက် [OpenBao User Guide](./OpenBao_User_Guide.md) ကို ဆက်လက်အသုံးပြုပါ။

---

## Table of Contents

| No. | Topic |
|---:|---|
| 01 | Architecture and Deployment Decisions |
| 02 | Ubuntu Prerequisites |
| 03 | Existing OpenBao Installation — Inspect Before Changing |
| 04 | Fresh Installation — Docker Engine / Compose |
| 05 | OpenBao Server Configuration |
| 06 | Initialization, Unseal and Root Login |
| 07 | TLS Certificate and Internal DNS |
| 08 | Nginx Reverse Proxy |
| 09 | Audit Logging and Security Events |
| 10 | Monitoring and Health Checks |
| 11 | Backup and Disaster Recovery |
| 12 | High Availability (HA) — 3-node Raft Cluster |
| 13 | Upgrade and Rollback |
| 14 | Root Token, Key Rotation and Hardening |
| 15 | Alternative Native Ubuntu Installation |
| 16 | Windows PowerShell / Docker Desktop Lab |
| 17 | Infrastructure Troubleshooting |
| 18 | System Administration Command Reference |
| 19 | Deployment Acceptance Checklist |
| 20 | Official Documentation and Reference Links |

---

## 1. Architecture and Deployment Decisions

### 1.1 Example single-node design

| Component | Example setting |
|---|---|
| Server | Ubuntu 26.04.1 LTS, `openbao-host` |
| LAN interface | `ens34` |
| Server IP | `172.20.10.99/24` |
| Short hostname | `vault` |
| Optional FQDN | `vault.example.internal` (DNS record ရှိလျှင်သာ သုံးရန်) |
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

ဤ single-node design တွင် same-host Nginx နှင့် OpenBao အကြား loopback HTTP upstream သုံးထားသည်။ Docker bridge traffic သည် HTTPS မဟုတ်ပါ။ Untrusted containers များနှင့် host sharing မလုပ်သင့်ပါ။ Production security requirement က end-to-end TLS ဖြစ်လျှင် Section 8.5 ကို သုံးပါ။ Node တစ်လုံး ပျက်လျှင် service unavailable ဖြစ်နိုင်၍ HA မဟုတ်ပါ။

### 1.2 Sizing (initial planning estimates, not vendor minimums)

| Environment | vCPU | RAM | SSD storage | Notes |
|---|---:|---:|---:|---|
| Lab | 2 | 2–4 GB | 20–40 GB | limited users, dummy secrets |
| Small single-node | 2–4 | 4–8 GB | 50–100 GB | monitor disk latency, log growth |
| HA | 4 per node | 8 GB per node | 100 GB per node | 3 or 5 nodes, separate failure domains |

Workload, version count, leases, audit volume, CPU, memory, request rate နှင့် disk IOPS တိုင်းပြီး sizing ပြင်ရမည်။ Backup storage ကို သီးခြားစီတွက်ပါ။

### 1.3 Network ports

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

## 2. Ubuntu Prerequisites

**Ubuntu host shell (`admin@openbao-host:~$`)**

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

## 3. Existing OpenBao Installation — Inspect Before Changing

> **Existing OpenBao deployment ဖြစ်လျှင် ဤအပိုင်းကို အရင်ဖတ်ပါ။** Fresh installation section ကို မလိုအပ်ဘဲ run မလုပ်ရ။ `docker compose down -v`, `docker volume rm`, `docker system prune --volumes`, `bao operator init` ပြန်လုပ်ခြင်းက data loss / wrong cluster ဖြစ်စေနိုင်သည်။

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

ဤ example သည် HTTP loopback listener သုံးသော deployment အတွက် ဖြစ်သည်။ TLS listener ဖြစ်နေလျှင် `BAO_ADDR` နှင့် `BAO_CACERT` ကို အမှန်ပြောင်းရမည်။

| Status | Meaning / action |
|---|---|
| Initialized true, Sealed false | အသုံးပြုနိုင်ပြီ; init/unseal မလို |
| Initialized true, Sealed true | Existing key quorum ဖြင့် unseal |
| Initialized false | Wrong volume / new empty storage ဖြစ်နိုင်; existing instance ဆိုလျှင် မည်သည့်အခါမှ ချက်ချင်း init မလုပ်ရ |
| Storage Type raft | Raft snapshot command သုံးနိုင် |
| Storage Type file / postgresql | Raft snapshot မသုံးရ; storage-specific backup လုပ်ရ |

`bao status` exit code 0 = unsealed, 2 = sealed, 1 = error ဖြစ်နိုင်သည်။

## 4. Fresh Installation — Docker Engine / Compose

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

### 4.1 Directory structure

```text
/opt/openbao/
├── docker-compose.yml
├── config/
│   └── openbao.hcl
└── policies/
    ├── bao-admin.hcl
    ├── project-a-uat-developer.hcl
    ├── project-a-uat-readonly.hcl
    ├── project-a-pro-app.hcl
    └── bao-monitor.hcl
```

```bash
sudo install -d -m 0750 /opt/openbao
sudo install -d -m 0750 /opt/openbao/config /opt/openbao/policies
cd /opt/openbao
```

### 4.2 Docker Compose file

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

## 5. OpenBao Server Configuration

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

## 6. Initialization, Unseal and Root Login

**Fresh cluster only.** မူရင်း data volume ပျောက်နေသည်ဆိုလျှင် init ပြန်လုပ်မည့်အစား volume mapping / backup ကို ပြန်စစ်ပါ။

```bash
sudo docker exec -it openbao sh
```

```sh
export BAO_ADDR=http://127.0.0.1:8200
bao status
bao operator init -key-shares=5 -key-threshold=3
```

Initial output မှာ Unseal Keys 5 ခု နှင့် Initial Root Token ရရှိမည်။ 3 shares လိုအပ်သည်။ ဤ example သည် PGP encryption မသုံးသည့် manual bootstrap ဖြစ်သည်။ Production တွင် authorized key holders တစ်ဦးစီ၏ PGP key သုံးပြီး share encryption နှင့် offline custody plan ပြုလုပ်သင့်သည်။ Screenshot, ticket, Git, chat သို့မဟုတ် plaintext spreadsheet ထဲ မသိမ်းပါနှင့်။

```sh
bao operator unseal
bao operator unseal
bao operator unseal
bao status
```

Command တစ်ခါစီတွင် မတူညီသော Unseal Key တစ်ခုထည့်ရမည်။ Key ကို command argument ထဲ မထည့်ပါနှင့်။ `Sealed false` ဖြစ်ရမည်။

### 6.1 Secure CLI session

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

### 6.2 Restart behaviour

Shamir seal သုံးလျှင် server restart အပြီး unseal keys threshold ပြန်လိုနိုင်သည်။ Restart စမ်းမီ admin access, backups, key holders အားလုံး ရှိကြောင်း စစ်ပါ။

## 7. TLS Certificate and Internal DNS

### 7.1 Names and trust strategy

`vault` ကို short name အဖြစ် သုံးနိုင်သည်။ `vault.example.internal` သည် နမူနာ FQDN ဖြစ်သည်။ Actual DNS record နှင့် အဖွဲ့အစည်းပိုင် domain အောက်ရှိ သက်ဆိုင်ရာ subdomain ကို အသုံးပြုပါ။ `.local` သည် mDNS နှင့် conflict ဖြစ်နိုင်သည်။ IP နှင့် DNS name အားလုံး certificate SAN ထဲ ပါရမည်။

| Certificate approach | Use |
|---|---|
| Direct self-signed leaf | Isolated lab; clients trust explicitly, some clients may reject |
| Internal Root CA + leaf | Enterprise internal deployment; preferred |
| Public CA | Public domain နှင့် supported validation; internal short names မရ |

### 7.2 Direct self-signed certificate (lab only)

ရှိပြီးသား `/etc/ssl/certs/vault.crt` နှင့် `/etc/ssl/private/vault.key` ရှိပြီး SAN မှန်လျှင် ထပ်မထုတ်ပါနှင့်။ ရှိပြီးသား key/cert ကို overwrite မလုပ်မီ backup ယူပါ။

```bash
sudo openssl req -x509 -newkey rsa:4096 -sha256 -days 365 -noenc \
  -keyout /etc/ssl/private/vault.key \
  -out /etc/ssl/certs/vault.crt \
  -subj '/C=MM/O=IT Infrastructure/CN=vault' \
  -addext 'subjectAltName=DNS:vault,DNS:vault.example.internal,IP:172.20.10.99' \
  -addext 'basicConstraints=critical,CA:FALSE' \
  -addext 'keyUsage=critical,digitalSignature,keyEncipherment' \
  -addext 'extendedKeyUsage=serverAuth'
sudo chown root:root /etc/ssl/private/vault.key /etc/ssl/certs/vault.crt
sudo chmod 600 /etc/ssl/private/vault.key
sudo chmod 644 /etc/ssl/certs/vault.crt
openssl x509 -in /etc/ssl/certs/vault.crt -noout -subject -dates -ext subjectAltName
```

### 7.3 Internal Root CA (recommended)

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
subjectAltName=DNS:vault,DNS:vault.example.internal,IP:172.20.10.99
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

### 7.4 DNS and client trust

Internal DNS A record: `vault.example.internal -> 172.20.10.99` နှင့် DNS search suffix / short-name resolution သတ်မှတ်ပါ။ Test only အတွက် client hosts file:

```text
172.20.10.99 vault vault.example.internal
```

Ubuntu `/etc/hosts`; Windows `C:\Windows\System32\drivers\etc\hosts` (Administrator)။

Ubuntu client: verified **public CA certificate only** ကို `/usr/local/share/ca-certificates/internal-root-ca.crt` ထဲ copy ပြီး `sudo update-ca-certificates` လုပ်ပါ။ Windows client: `certlm.msc` → Trusted Root Certification Authorities → Certificates → Import (approved CA only). Browser/runtime trust store သီးသန့်ဖြစ်နိုင်သည်။ Direct self-signed leaf ကို trust လုပ်ရာတွင် compatibility မတူနိုင်၍ internal CA ကို ဦးစားပေးပါ။

## 8. Nginx Reverse Proxy

### 8.1 Install and inspect

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
sudo cp -a /etc/nginx /etc/nginx.backup-$(date +%Y%m%d-%H%M%S)
sudo rm -f /etc/nginx/sites-enabled/default
curl -i http://127.0.0.1:8200/v1/sys/health
```

### 8.2 Log format (no query strings or headers)

`/etc/nginx/conf.d/openbao-log.conf`:

```nginx
log_format openbao_safe '$remote_addr $request_method $uri $status '
                       'rt=$request_time upstream=$upstream_status';
```

Secret values, Authorization header, X-Vault-Token, body, query strings မထည့်ပါနှင့်။ URI တွင် path names ပါနိုင်သဖြင့် log access restrict လုပ်ပါ။

### 8.3 Reverse proxy site

`/etc/nginx/sites-available/vault.conf`:

```nginx
upstream openbao_backend {
    server 127.0.0.1:8200;
    keepalive 16;
}

server {
    listen 80;
    server_name vault vault.example.internal 172.20.10.99;
    return 308 https://vault$request_uri;
}

server {
    listen 443 ssl;
    server_name vault vault.example.internal 172.20.10.99;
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

### 8.4 Test / firewall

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

### 8.5 End-to-end TLS variant (recommended for production)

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

## 9. Audit Logging and Security Events

Audit log သည် operational server log နှင့် မတူပါ။ User မည်သည့် API ကို access လုပ်သည်၊ request/response metadata, error, auth details စသည်တို့ကို security investigation အတွက် သုံးသည်။ Sensitive fields များကို ပုံမှန်အားဖြင့် HMAC လုပ်ထားသော်လည်း audit logs ကို confidential data အဖြစ် ကာကွယ်ပါ။ Raw logging ကို production တွင် မဖွင့်ပါနှင့်။

Section 5 တွင် declarative audit devices နှစ်ခု ထည့်ထားသည်။ OpenBao 2.3.2+ တွင် API/CLI မှ audit device creation လုပ်ရန် `unsafe_allow_api_audit_creation = true` လိုနိုင်သည်။ အဆိုပါ option သည် arbitrary file/network effects ရှိနိုင်သဖြင့် default off ထားပြီး configuration-driven audit ကို ပိုသင့်တော်သည်။ Existing audit devices ကို inspect လုပ်ပြီး duplicate path မသုံးရ။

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

## 10. Monitoring and Health Checks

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

Section 5 telemetry settings enable metric retention. Monitoring account should get dedicated read-only policy:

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

## 11. Backup and Disaster Recovery

Snapshot က KV versions, policies, auth configuration နှင့် other stored data များကိုပါ ပါဝင်နိုင်သဖြင့် sensitive backup ဖြစ်သည်။ Encrypt at rest, off-host storage, restricted restore permissions, retention, integrity verification လိုသည်။ Snapshot တစ်ခုတည်းဖြင့် TLS key, external CA, server config, audit logs, seal keys နှင့် infrastructure recovery အားလုံး မရနိုင်ပါ။ သီးခြား backup ထားရမည်။

### 11.1 Raft backup policy and manual backup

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

### 11.2 Restore procedure (disaster recovery exercise)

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

### 11.3 Backup checklist

| Item | Strategy |
|---|---|
| Raft data | Consistent Raft snapshot |
| PostgreSQL backend (if used) | DBA-managed consistent backup/PITR, not Raft snapshot |
| Config / policy files | Version-controlled, no actual secret values |
| TLS private keys / CA chain | Protected encrypted backup |
| Unseal/recovery keys | Independent key custodians, offline secure copies |
| Audit logs | Central restricted archive with retention |
| Deployment metadata | Image digest/version, node IDs, network/DNS configuration |

## 12. High Availability (HA) — 3-node Raft Cluster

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

### 12.1 Node configuration pattern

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

### 12.2 Failover and maintenance

- One node at a time restart/upgrade, peer health and quorum restore ဖြစ်မှ next node ကိုလုပ်ပါ။
- Shamir unseal ကို node တစ်လုံးချင်းစီ ပြန်လုပ်ရနိုင်သည်။ Auto Unseal သုံးပါက KMS/HSM availability နှင့် recovery key custody ကို စီမံပါ။ Auto Unseal သည် backup အစားမဟုတ်ပါ။
- Failed peer remove/rejoin operation ကို current leader, quorum, node ID နှင့် disk state အတည်ပြုပြီး official recovery guide အတိုင်းလုပ်ပါ။
- Existing single-node data ကို HA သို့ migrate/add peers လုပ်မည်ဆိုလျှင် backup နှင့် maintenance plan လိုသည်။ Storage backend ပြောင်းခြင်းကို volume path edit လုပ်ရုံဖြင့် မလုပ်ရ။

## 13. Upgrade and Rollback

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

## 14. Root Token, Key Rotation and Hardening

### 14.1 Root Token handling

Initial Root Token ကို daily login, developer access, backend .env, automated backup အတွက် မသုံးရ။ Temporary admin credentials, named user accounts နှင့် narrow policies သုံးပါ။ Key custodians / emergency recovery procedure အတည်ပြုပြီး staging rehearsal လုပ်ပါ။ Root Token ကို retire/revoke မလုပ်မီ existing automation မမှီခိုကြောင်း, daily admin login / required privileged operations / disaster recovery paths စမ်းသပ်ပြီး child tokens/leases impact စစ်ပါ။

```sh
# ONLY after approved retirement plan; verify current token is intended root token.
# bao token revoke -self
```

OpenBao 2.6+ မှာ `bao operator generate-root` သည် authenticated `sys/generate-root-token` endpoint ကို သုံးသည်။ Version အဟောင်းက unauthenticated recovery route နှင့် မတူပါ။ Authorized recovery token/policy နှင့် quorum လိုအပ်ချက်ကို installed version docs အတိုင်း ကြိုတင်တည်ဆောက်ပြီး test လုပ်ပါ။ Admin login တစ်ခုတည်းရှိရုံဖြင့် root recovery အာမခံမရပါ။ Authenticated recovery privilege မရှိတော့ပါက legacy unauthenticated recovery endpoint ကို အမြဲဖွင့်ထားမည့်အစား approved maintenance/restricted listener procedure အတိုင်း အချိန်တိုအတွင်းသာ အသုံးပြုရမည်။ ပြီးလျှင် ပိတ်ပါ။

### 14.2 Unseal key rotation vs encryption key rotation

| Operation | What changes |
|---|---|
| `operator rotate-keys` (2.4+) | Unseal/recovery key shares, threshold |
| `operator rekey` | Older/deprecated command; version check required |
| `operator rotate` | Underlying barrier encryption key |
| KV password update | Stored secret value only; external service password not automatically changed |
| Transit key rotate | New transit key version; old ciphertext may still need rewrap |

Key shares များ chat/screenshot ထဲ ပေါက်ကြားခဲ့ပါက exposed အဖြစ် သတ်မှတ်ပြီး approved key rotation လုပ်ပါ။ Root Token သို့မဟုတ် secret values ပါ ပေါက်ကြားခဲ့ပါက သီးခြား revoke/rotate လုပ်ရမည်။ Snapshot restore အတွက် old key custody လိုနိုင်ကြောင်း စဉ်းစားပါ။

```sh
bao version
bao operator rotate-keys -help
# Authorized rotation ceremony only, unsealed and current quorum available:
# bao operator rotate-keys -init -key-shares=5 -key-threshold=3 -verify
```

Initialization response nonce နှင့် verification steps ကို official docs အတိုင်း လိုက်နာရမည်။ New shares ကို independently verify ပြီး custodian records update လုပ်ပါ။ CLI version အလိုက် flags ကွာနိုင်သဖြင့် blind command run မလုပ်ပါနှင့်။

### 14.3 Hardening checklist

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

## 15. Alternative Native Ubuntu Installation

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

## 16. Windows PowerShell / Docker Desktop Lab

Windows ကနေ OpenBao test လုပ်ချင်လျှင် Docker Desktop Linux containers mode သုံးနိုင်သည်။ Fresh lab only; production Ubuntu server volume ကို မသုံးရ။ Section 4 Compose နှင့် Section 5 HCL ကို `E:\VAULT` လို project folder တစ်ခုမှာ ထားနိုင်သည်။ Lab မှာ `api_addr` ကို `http://localhost:8200` သို့ပြောင်းပြီး port publish ကို loopback ပဲထားပါ။ LAN users အား HTTP endpoint မပေးရ။

```powershell
Set-Location E:\VAULT
docker version
docker compose version
docker compose config -q
docker compose up -d
docker ps
docker exec -it openbao sh
```

Container `/ $` prompt ရောက်မှ Linux shell commands (`export`, `unset`, `bao`, `trap`, heredoc) သုံးပါ။ PowerShell မှ `sudo`, POSIX `export`, `$(mktemp)` မသုံးရ။ Existing Windows lab instance initialized ဖြစ်နေပါက Section 3 inspection principle အတိုင်း data volume မဖျက်ရ။ Browser lab URL `http://localhost:8200/ui/`.

## 17. Infrastructure Troubleshooting

Service, storage, network, TLS နှင့် Docker-related errors များကို အောက်ပါအတိုင်း ခွဲခြားစစ်ဆေးပါ။ Userpass login / ACL error များအတွက် [User Guide](./OpenBao_User_Guide.md) ကို ကြည့်ပါ။

| Problem | Check | Action |
|---|---|---|
| `bao: command not found` | `sudo docker exec openbao bao version` | Use container CLI or install verified native CLI |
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

## 18. System Administration Command Reference

| Task | Command (inside container or native CLI) |
|---|---|
| Version | `bao version` |
| Status | `bao status` |
| CLI help | `bao -help` |
| Login, hidden token prompt | `bao login -no-print` |
| Auth list | `bao auth list -detailed` |
| Engine list | `bao secrets list -detailed` |
| Audit devices | `bao audit list -detailed` |
| Raft peers | `bao operator raft list-peers` |
| Raft backup | `bao operator raft snapshot save FILE.snap` |
| Unseal | `bao operator unseal` |

Host commands: `sudo docker ps`, `sudo docker exec -it openbao sh`, `sudo docker logs --tail 100 openbao`, `sudo nginx -t`, `sudo systemctl reload nginx`, `sudo ss -lntp`.

## 19. Deployment Acceptance Checklist

### Infrastructure

- [ ] OS, architecture, clock, DNS and actual IP confirmed.
- [ ] Existing storage inspected; fresh initialization only on intended empty volume.
- [ ] OpenBao image version/digest pinned; non-dev server configuration.
- [ ] Raft volume survives controlled restart; unseal procedure tested.
- [ ] Docker access restricted; 8200/8201 not unintentionally exposed.
- [ ] Nginx HTTPS certificate SAN correct; client CA trust works; backend TLS strategy approved.
- [ ] `nginx -t`, OpenBao config validation, health checks pass.

### Operations

- [ ] Audit devices healthy and logs collected off-host.
- [ ] Health, certificate expiry, disk and backup monitoring configured.
- [ ] Snapshot backup verified and isolated restore drill passed.
- [ ] Maintenance window, recovery contacts, RPO/RTO documented.
- [ ] HA required? If yes, 3/5 node quorum and LB failover tested before production acceptance.

Access-control acceptance အတွက် [User Guide](./OpenBao_User_Guide.md) ရှိ checklist ကိုပါ စစ်ပါ။

## 20. Official Documentation and Reference Links

Installed version နှင့် exact configuration/API differences ကို official documentation မှ verify လုပ်ပါ။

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
| ACL policies | <https://openbao.org/docs/concepts/policies/> |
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
