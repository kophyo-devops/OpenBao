# OpenBao — User Guide

OpenBao Web UI နှင့် CLI မှ Administrator, Developer, Read-only User နှင့် Backend Application တို့၏ authentication, authorization, secret management နှင့် daily usage ကို အဆင့်လိုက်ရှင်းပြထားသည်။ User Management, ACL Policy assignment, AppRole, KV v2, Database, PKI, Transit နှင့် login troubleshooting တို့ ပါဝင်သည်။

OpenBao 2.7.x ကို reference baseline အဖြစ် သတ်မှတ်ထားသည်။ UI menu နှင့် API fields များသည် version အလိုက် ကွာနိုင်သည်။ ဤ guide တွင် `bao-admin`, `developer01`, `project-a` စသည့် example accounts, policies နှင့် project paths များကိုသာ သုံးထားသည်။ Actual credentials မပါဝင်ပါ။

> OpenBao ကို initialize/unseal လုပ်ပြီး HTTPS endpoint နှင့် certificate trust ပြင်ဆင်ထားရမည်။ System installation, Docker, TLS, Nginx, backup နှင့် infrastructure troubleshooting အတွက် [Installation & Configuration Guide](./OpenBao_Installation_Configuration.md) ကို ကြည့်ပါ။ CLI examples တွင် Docker container မှ local HTTP endpoint ကို သုံးထားသည်။ End-to-end TLS သုံးထားပါက `BAO_ADDR` နှင့် `BAO_CACERT` ကို သက်ဆိုင်ရာ TLS configuration အတိုင်း ပြောင်းပါ။

---

## Table of Contents

| No. | Topic |
|---:|---|
| 01 | OpenBao Fundamentals |
| 02 | Authentication Methods and Token Settings |
| 03 | KV Version 2 Secrets Engine |
| 04 | ACL Policy / RBAC Design |
| 05 | User Management from Web UI and CLI |
| 06 | Identity Groups and Enterprise SSO |
| 07 | Token Lifecycle, Access Review and Offboarding |
| 08 | AppRole Authentication for Backend Applications |
| 09 | Bun / Node.js Integration and OpenBao Agent |
| 10 | Database Secrets Engine — PostgreSQL Dynamic Credentials |
| 11 | PKI Secrets Engine — Certificate Issuance |
| 12 | Transit Secrets Engine and Other Engines |
| 13 | Troubleshooting — Userpass Login and Access Errors |
| 14 | User and Access Command Reference |
| 15 | User and Access Acceptance Checklist |
| 16 | Official Documentation and Reference Links |

---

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

## 2. Authentication Methods and Token Settings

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

**Root-authenticated container shell ([Installation & Configuration Guide](./OpenBao_Installation_Configuration.md) — Section 6.1):**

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
| Username | `developer01` | Individual account |
| Password | Strong unique password | Plain input over TLS; OpenBao hashes it |
| Password hash | Leave blank | Precomputed password hash only; password နှင့် တွဲမထည့်ရ |
| `token_policies` | `project-a-uat-developer` | Policies included at login |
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

## 3. KV Version 2 Secrets Engine

KV v2 သည် static secrets ကို versions နှင့် သိမ်းသည်။ Value အသစ်ရေးလိုက်ခြင်းက previous version ကို ချက်ချင်းမဖျက်ပါ။ Old version ဖတ်ခွင့်ရှိသော user သည် old credential ကို ရနိုင်ခြေရှိသည်။ External password rotation ကို OpenBao KV update တစ်ခုတည်းက မလုပ်ပေးပါ။

### 3.1 Mount design

```text
uat/
  project-a/
    application
    database
    integrations/payment
  project-b/
    application
  project-c/
    application
pro/
  project-a/
    application
    database
  project-b/
    application
  project-c/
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

### 3.2 CLI operations (dummy values only)

```sh
bao kv put -mount=uat project-a/application APP_NAME=project-a APP_ENV=uat
bao kv get -mount=uat project-a/application
bao kv get -mount=uat -field=APP_NAME project-a/application
bao kv list -mount=uat project-a
bao kv metadata get -mount=uat project-a/application
bao kv patch -mount=uat project-a/application LOG_LEVEL=info
bao kv get -mount=uat -version=1 project-a/application
```

`kv put` သည် secret တစ်ခုလုံး overwrite လုပ်သည်။ `kv patch` သည် partial update ဖြစ်သည်။ Read-only app များကို write permission မပေးပါနှင့်။ Real passwords ကို arguments ထဲ မရေးပါနှင့်။ CLI မှ hidden prompt / stdin ကို သုံးနိုင်သည်။ ဥပမာ lab secret password အသစ်ထည့်ရန် (overwrite မလုပ်စေလိုပါက `patch` သုံးပါ):

```sh
printf 'Database password: '
IFS= read -r -s DB_PASSWORD
printf '\n'
if [ -n "$DB_PASSWORD" ]; then
  printf '%s' "$DB_PASSWORD" | bao kv put -mount=uat project-a/database password=-
fi
unset DB_PASSWORD
```

### 3.3 Check-and-set (CAS)

Concurrent update conflict မဖြစ်အောင် expected version သတ်မှတ်နိုင်သည်။

```sh
bao kv metadata get -mount=uat project-a/application
# Example only: if current version is 2
bao kv patch -mount=uat -cas=2 project-a/application LOG_LEVEL=warn
```

`-cas=0` ကို new key create-only condition အဖြစ် `kv put` နှင့် သုံးနိုင်သည်။ CAS mismatch ဖြစ်ရင် current version ပြန်ဖတ်ပြီး approved update ပြန်လုပ်ပါ။ Engine-level `cas_required=true` သတ်မှတ်မည်ဆိုလျှင် UI, scripts, applications အားလုံး compatible ဖြစ်ကြောင်း အရင်စမ်းပါ။

### 3.4 Soft delete, undelete, destroy (admin-only, lab data only)

```sh
# Soft delete latest version
bao kv delete -mount=uat project-a/application
# Restore selected version (replace 2 with actual version)
bao kv undelete -mount=uat -versions=2 project-a/application
# Permanent version destruction -- irreversible
bao kv destroy -mount=uat -versions=1 project-a/application
# Permanent metadata + all versions deletion -- do not run on live data
# bao kv metadata delete -mount=uat project-a/application
```

Destroy သည် irreversible ဖြစ်သည်။ Retention / backup policy နှင့် change approval မရှိဘဲ production မှာ မလုပ်ရ။ `bao secrets disable` သည် mount နှင့် data/leases ဖျက်နိုင်သည်။

### 3.5 KV v2 API paths

| Action | API path (without `/v1/`) | ACL capability |
|---|---|---|
| Read values | `uat/data/project-a/application` | read |
| Write values | `uat/data/project-a/application` | create/update |
| Partial update | `uat/data/project-a/application` | patch |
| List secrets | `uat/metadata/project-a` | list |
| Read version metadata | `uat/metadata/project-a/application` | read |
| Soft delete latest | `uat/data/project-a/application` | delete |
| Soft delete versions | `uat/delete/project-a/application` | update |
| Undelete versions | `uat/undelete/project-a/application` | update |
| Destroy versions | `uat/destroy/project-a/application` | update |
| Delete all versions | `uat/metadata/project-a/application` | delete |

ACL `list` ခွင့်က secret name များပြနိုင်သည်။ Name ထဲမှာ password, customer data မရေးပါနှင့်။

## 4. ACL Policy / RBAC Design

Policies are deny-by-default. Path match + capability နှစ်ခုစလုံးမှန်မှ request အောင်မြင်သည်။ `deny` explicit rule သည် အခြား allow rules ထက် ဦးစားပေးသည်။ `*` သည် broad prefix access ဖြစ်နိုင်၍ narrowly scope လုပ်ပါ။ Policy names / permission များကို Git မှာ version control လုပ်နိုင်သည်၊ actual secrets မထည့်ပါနှင့်။

### 4.1 Role matrix

| Action | Platform Admin | Project A UAT Developer | Project A UAT Viewer | Project A PRO App |
|---|---|---|---|---|
| Manage users/policies | Yes | No | No | No |
| Read Project A UAT values | Not granted by admin template | Yes | Yes | No |
| Create/update Project A UAT | Not granted by admin template | Yes | No | No |
| Delete/destroy Project A UAT | Not granted by admin template | No | No | No |
| Read other projects | No direct grant | No | No | No |
| Read Project A PRO application secret | No direct grant | No | No | Yes |

Admin template သည် ACL policies ကို ပြင်နိုင်သဖြင့် ကိုယ်တိုင် permission escalation လုပ်နိုင်သည့် privileged role ဖြစ်သည်။ 'No direct grant' သည် strict security boundary မဟုတ်ပါ။ Broad policy administration ကို trusted operators သာ ပေးပါ။ Namespace-scoped admin / approval workflow / separation of duties ကို လိုအပ်သလို သုံးပါ။

### 4.2 Platform admin policy (UI user and policy management)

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

### 4.3 Developer policy (Project A UAT only)

```sh
bao policy write project-a-uat-developer - <<'HCL'
path "uat/data/project-a/*" {
  capabilities = ["create", "read", "update", "patch"]
}
path "uat/metadata" {
  capabilities = ["list"]
}
path "uat/metadata/project-a" {
  capabilities = ["list"]
}
path "uat/metadata/project-a/*" {
  capabilities = ["read", "list"]
}
HCL
```

`uat/metadata` list က other project folder names မြင်နိုင်သည်။ Secret values ကတော့ permission မရှိသဖြင့် မဖတ်နိုင်။ User ကို `pro` permissions ထပ်ပေးထားခြင်း မရှိလျှင် production access deny ဖြစ်မည်။

### 4.4 Read-only policy

```sh
bao policy write project-a-uat-readonly - <<'HCL'
path "uat/data/project-a/*" {
  capabilities = ["read"]
}
path "uat/metadata" {
  capabilities = ["list"]
}
path "uat/metadata/project-a" {
  capabilities = ["list"]
}
path "uat/metadata/project-a/*" {
  capabilities = ["read", "list"]
}
HCL
```

### 4.5 Application policy (exact path, production)

```sh
bao policy write project-a-pro-app - <<'HCL'
path "pro/data/project-a/application" {
  capabilities = ["read"]
}
path "pro/data/project-a/database" {
  capabilities = ["read"]
}
HCL
```

Application က exact known path ကိုဖတ်သည့်အတွက် list/metadata permission မလိုပါ။ Service တစ်ခုက database secret မလိုလျှင် ဒုတိယ rule ကိုဖယ်ပါ။

### 4.6 Policy validation

```sh
bao policy list
bao policy read project-a-uat-developer
```

Actual developer token session မှာ:

```sh
bao token capabilities uat/data/project-a/application
bao token capabilities uat/data/project-b/application
bao token capabilities pro/data/project-a/application
bao token capabilities uat/destroy/project-a/application
bao token capabilities auth/userpass/users
```

First path မှာ `create, patch, read, update`; ကျန် paths တွင် `deny` expected ဖြစ်သည် (other policies မရှိလျှင်)။ `bao token capabilities` က effective policy check ဖြစ်ပြီး dummy actual KV request နဲ့လည်း စမ်းပါ။

## 5. User Management from Web UI and CLI

### 5.1 Root bootstrap through Web UI

Browser: `https://vault/ui/` (TLS trust အရင်တည်ဆောက်ထားရန်)။ Root Token ဖြင့် bootstrap login ဝင်ပါ။ Existing UI route က version အလိုက် အနည်းငယ်ကွာနိုင်သည်။

1. `Access` → `Authentication Methods` → `Enable new method` → `Username & Password` → path `userpass` → Enable. Existing mount ရှိလျှင် skip.
2. Auth method → `Configuration` → Edit/Tune → `Listing visibility` = `unauth` (လိုအပ်လျှင်).
3. `Policies` → `ACL Policies` → `Create ACL policy` → Name `bao-admin` → Section 4.2 HCL paste → Save.
4. `Access` → `Authentication Methods` → `userpass` → `Users` → `Create user`.
5. Username ကို individual admin account name (ဥပမာ `bao-admin`) သတ်မှတ်ပါ။ Password ထည့်ပြီး **Password hash အလွတ်ထားပါ**။
6. `Tokens` section ဖြန့်ပြီး `Generated Token's Policies` / `Token Policies` = `bao-admin`, `Token TTL` = 1h, `Token Max TTL` = 8h, `Token No Default Policy` unchecked, `Token Number of Uses` = 0, `Token Bound CIDRs` empty unless approved.
7. Save. Incognito session မှ `Username` method နဲ့ admin account login စမ်းပြီး user/policy screens အလုပ်လုပ်ကြောင်း စစ်ပါ။ Root session ကို မပိတ်သေးပါနှင့်။

Admin Account အောင်မြင်ပြီးမှ နောက်ပိုင်း User Management ကို UI မှာ သာမန်အားဖြင့် လုပ်နိုင်သည်။ Admin account က identity / engine / audit management စသည် မလိုဘဲ access မပေးသင့်ပါ။

### 5.2 Create developer through Web UI

`Policies` → ACL Policies → Create `project-a-uat-developer` (Section 4.3) → Save.

`Access` → Authentication Methods → `userpass` → Users → Create user.

| UI field | Value |
|---|---|
| Username | `developer01` (example) |
| Password | Unique strong password |
| Password hash | Empty |
| Generated Token's Policies | `project-a-uat-developer` |
| Token TTL | 8h |
| Token Max TTL | 24h |
| Token No Default Policy | Unchecked |
| Token Number of Uses | 0 |
| Token Bound CIDRs | Empty unless approved |

Existing user ဆိုလျှင် `Users` → `developer01` → Edit → token policies ပြင်ပါ။ New login ဖြင့် policy assignment refresh လုပ်ရနိုင်ပြီး old tokens ကို revoke လုပ်ပါ။ Password change သီးခြားလုပ်နိုင်သည်။

Developer UI တွင် `Secrets` → `uat` → `project-a` → `application` ကို ဖွင့်ပါ။ Secret mount မပေါ်လျှင် policy capabilities, mount path, namespace နှင့် UI version စစ်ပါ။ Policy မရှိခြင်းသည် ပုံမှန်အားဖြင့် login endpoint ကိုယ်တိုင် 403 ဖြစ်စေသော အကြောင်းရင်း မဟုတ်ပါ။

### 5.3 CLI create user without plaintext command arguments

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
# Example developer account; do not overwrite an existing account:
create_bao_user developer01 project-a-uat-developer 8h 24h
```

```sh
bao list auth/userpass/users
bao read auth/userpass/users/developer01
```

Reset password without changing policy:

```sh
printf 'New password: '
IFS= read -r -s NEW_PASSWORD
printf '\n'
if [ -n "$NEW_PASSWORD" ]; then
  printf '%s' "$NEW_PASSWORD" | bao write auth/userpass/users/developer01/password password=-
fi
unset NEW_PASSWORD
```

Change token policies (replace current assignment, so review existing policies first):

```sh
bao write auth/userpass/users/developer01/policies token_policies=project-a-uat-developer
```

If installed version rejects the field, `bao path-help auth/userpass/users/developer01/policies` ဖြင့် schema စစ်ပါ။

### 5.4 User login test in separate terminal

```bash
sudo docker exec -it openbao sh
```

```sh
unset BAO_TOKEN VAULT_TOKEN
export BAO_ADDR=http://127.0.0.1:8200
export BAO_TOKEN_PATH="$(mktemp)"
chmod 600 "$BAO_TOKEN_PATH"
trap 'rm -f "$BAO_TOKEN_PATH"' EXIT
bao login -no-print -method=userpass -path=userpass username=developer01
rc=$?
printf 'Login exit code: %s\n' "$rc"
```

`0` ဖြစ်မှ `bao token lookup -field=policies` နှင့် capability tests လုပ်ပါ။ Login fail ဖြစ်လျှင် Section 13 ကိုဖတ်ပါ။ `-no-store -no-print` တွဲသုံးလို့ မရပါ။ Test session သီးခြားဖြစ်ကြောင်း နှင့် developer token အမှန်ဖြစ်ကြောင်း စစ်ပြီးမှ `bao token revoke -self` လုပ်၍ `exit` လုပ်ပါ။

## 6. Identity Groups and Enterprise SSO

Developer တစ်ယောက်ချင်းကို policy တွေ manual assign လုပ်ခြင်းထက် group တစ်ခုကို policy assign လုပ်ပြီး membership စီမံခြင်းက team အကြီးတွေအတွက် အဆင်ပြေသည်။ Userpass login အောင်မြင်ပြီးနောက် entity/alias ရှိလာနိုင်သည်။ UI တွင် `Access` → `Entities` / `Groups` ကို actual version အတိုင်း ရှာပါ။

Example internal group (admin needs explicit identity management permissions; not part of base admin policy):

```sh
bao list identity/entity/id
# Replace ENTITY_ID with the verified entity ID, not username.
bao write identity/group name=project-a-developers type=internal \
  policies=project-a-uat-developer member_entity_ids=ENTITY_ID
bao read identity/group/name/project-a-developers
```

Membership update က previous members ကို replace ဖြစ်နိုင်သဖြင့် existing IDs အားလုံးကို စစ်ပြီးမှ update လုပ်ပါ။ Root namespace / child namespace boundary ကို သတိပြုပါ။

**OIDC planning:** Identity Provider (Keycloak / corporate SSO စသည်), client ID/secret, issuer discovery URL, redirect URIs, claim mapping, bound audiences, groups claim, token TTL, MFA policy တို့ လိုသည်။ OpenBao UI callback URL ကို actual auth mount / version documentation မှ verify လုပ်ပါ။ IdP အမျိုးအစား မသိသေးသဖြင့် fake credentials / provider-specific config မသတ်မှတ်ထားပါ။ Userpass အစား OIDC pilot ကို staging မှာလုပ်ပြီး break-glass access မပျောက်အောင် ထိန်းပါ။

**LDAP planning:** service bind identity, TLS CA, user/group DN, search filters, group mapping, short TTL. Plain LDAP bind မသုံးဘဲ LDAPS / StartTLS verification လုပ်ပါ။ Directory disable ဖြစ်သော employee ၏ active OpenBao tokens ကို offboarding မှာ revoke လုပ်ပါ။

**Namespace planning:** OpenBao တွင် namespace support ရှိသည်။ `project-a/`, `project-b/` စသည့် tenant ခွဲထားပြီး auth engines, policies, identities သီးသန့်ထားနိုင်သည်။ Namespace lifecycle နှင့် delegation ကို သီးခြား security design လုပ်ပါ။ Existing mounts ကို namespace သို့ အလိုအလျောက် migrate မဖြစ်ပါ။

## 7. Token Lifecycle, Access Review and Offboarding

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

Root Token retirement ကို [Installation & Configuration Guide](./OpenBao_Installation_Configuration.md) — Section 14 ဖြင့် စီမံပါ။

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
# bao delete auth/userpass/users/developer01
```

Accessor list အားလုံးကို revoke မလုပ်ပါနှင့်။ `VERIFIED_ACCESSOR` သည် token value မဟုတ်ပါ။ Monthly access review / role ownership / inactive users / prod exceptions စစ်ပါ။

## 8. AppRole Authentication for Backend Applications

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
bao write auth/approle/role/project-a-pro-api \
  token_policies=project-a-pro-app \
  token_type=service \
  token_ttl=30m token_max_ttl=2h token_num_uses=0 \
  secret_id_ttl=24h secret_id_num_uses=5
bao read auth/approle/role/project-a-pro-api
```

TTL/use values သည် example ဖြစ်သည်။ 24h/5 uses ပြည့်သွားလျှင် re-authentication မရနိုင်သောကြောင့် delivery automation မရှိဘဲ production သို့ မတင်ပါနှင့်။ SecretID usage သည် login counts; token usage နှင့် မတူပါ။ Kubernetes/cloud workload identity ရှိလျှင် static bootstrap secret မလိုအပ်သော method ကို ပိုဦးစားပေးပါ။

### 8.1 RoleID and response-wrapped SecretID

```sh
bao read -field=role_id auth/approle/role/project-a-pro-api/role-id
bao write -wrap-ttl=5m -f auth/approle/role/project-a-pro-api/secret-id
```

ဒုတိယ command မှ wrapping token ရလာမည်။ Single-use token ဖြစ်၍ deployment system မှ securely deliver လုပ်ပါ။ Recipient က expected `creation_path` စစ်ပြီးမှ unwrap လုပ်ရမည်။ Wrapper TTL အတွင်း အသုံးပြုရမည်။ Token, secret ID output များကို chat / logs မပို့ရ။

For a controlled one-time lab test, raw SecretID generate လုပ်နိုင်သော်လည်း terminal output sensitive ဖြစ်သည်:

```sh
# Authorized operator, isolated lab only:
# bao write -f auth/approle/role/project-a-pro-api/secret-id
```

RoleID သည် identity identifier ဖြစ်ပြီး SecretID က credential ဖြစ်သည်။ SecretID ကို Git, compose YAML, Docker image, plaintext .env ထဲ မသိမ်းပါနှင့်။ Bootstrap credentials ကို approved secret delivery system / restricted file / container secret mount ဖြင့် ထည့်ပါ။

### 8.2 API routes

| Operation | Method / endpoint |
|---|---|
| AppRole login | POST `/v1/auth/approle/login` |
| Read KV v2 | GET `/v1/pro/data/project-a/application` |
| Renew token | POST `/v1/auth/token/renew-self` |
| Revoke session | POST `/v1/auth/token/revoke-self` |
| Unwrap | POST `/v1/sys/wrapping/unwrap` |

AppRole login response → `auth.client_token`; KV v2 response → `data.data`. `X-Vault-Token` သည် OpenBao API လက်ခံသော header name ဖြစ်သည်။

## 9. Bun / Node.js Integration and OpenBao Agent

### 9.1 Basic startup secret loader (JavaScript, Node.js/Bun)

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
    const result = await request("/v1/pro/data/project-a/application", { token });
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

### 9.2 OpenBao Agent / Auto-Auth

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

## 10. Database Secrets Engine — PostgreSQL Dynamic Credentials

KV ထဲတွင် database password သိမ်းခြင်းသည် static secret ဖြစ်သည်။ Database Secrets Engine က application တစ်ခုချင်းစီအတွက် TTL ပါသော database account အသစ်ထုတ်ပေးနိုင်ပြီး lease expire/revoke ဖြစ်လျှင် account ကို revoke လုပ်နိုင်သည်။ Existing PostgreSQL database HA / VIP နှင့် သုံးနိုင်သော်လည်း OpenBao node မှ reachable ဖြစ်ပြီး database TLS certificate မှန်ရမည်။

### 10.1 PostgreSQL prerequisites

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
  printf '%s' "$DB_PASSWORD" | bao write db-uat/config/project-a-postgresql \
    plugin_name=postgresql-database-plugin \
    allowed_roles=project-a-readonly \
    connection_url='postgresql://{{username}}:{{password}}@postgres.internal:5432/uat_db?sslmode=verify-full' \
    username=openbao_manager password=- \
    password_authentication=scram-sha-256
fi
unset DB_PASSWORD
```

`sslmode=verify-full` အတွက် database CA chain မှန်ကန်ရမည်။ Plugin TLS parameters နှင့် certificate trust path ကို version-specific reference မှ verify လုပ်ပါ။ `sslmode=disable` ဖြင့် production issue ကို မဖြေရှင်းပါနှင့်။

### 10.2 Dynamic role example (read-only)

```sh
SQL=$(cat <<'SQL'
CREATE ROLE "{{name}}" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}';
GRANT CONNECT ON DATABASE uat_db TO "{{name}}";
GRANT USAGE ON SCHEMA public TO "{{name}}";
GRANT SELECT ON ALL TABLES IN SCHEMA public TO "{{name}}";
SQL
)
bao write db-uat/roles/project-a-readonly \
  db_name=project-a-postgresql creation_statements="$SQL" \
  default_ttl=1h max_ttl=8h
unset SQL
```

ဤ SQL သည် example existing tables များအတွက်သာဖြစ်သည်။ Future tables, schema owners, role membership, revoke/drop dependencies ကို DBA က သီးခြားစီမံရမည်။ App များက session pool refresh နှင့် lease renewal လုပ်ရမည်။ Read-only role အတွက် DDL/DML privileges မပေးရ။

```sh
bao policy write project-a-db-read - <<'HCL'
path "db-uat/creds/project-a-readonly" {
  capabilities = ["read"]
}
HCL
```

Approved client token ဖြင့် `bao read db-uat/creds/project-a-readonly` စမ်းနိုင်သည်။ Output တွင် actual generated username/password နှင့် lease_id ပါမည်။ Output ကို logs/chat မပို့ပါနှင့်။

```sh
bao lease renew VERIFIED_LEASE_ID
bao lease revoke VERIFIED_LEASE_ID
```

Lease revoke က external database အပေါ် သက်ရောက်မှုရှိသည်။ Staging တွင် credential expiry, DB restart, failover, revoke behaviour အားလုံး စမ်းပါ။ Management credential rotate လုပ်မည်ဆိုလျှင် `db-uat/rotate-root/project-a-postgresql` endpoint နှင့် permissions ကို verify လုပ်၍ approved change လုပ်ပါ။ Production နှင့် UAT database engines / management accounts သီးခြားထားသင့်သည်။

## 11. PKI Secrets Engine — Certificate Issuance

PKI Secrets Engine က internal CA အဖြစ် certificate issue / revoke လုပ်နိုင်သည်။ OpenBao listener TLS အတွက် bootstrap CA သီးခြားရှိထားရမည်; OpenBao မရသည့်အခါ TLS renewal ကိုပါ ထိခိုက်နိုင်သည့် circular dependency မဖြစ်စေရ။ Production မှာ offline root CA နှင့် OpenBao-managed intermediate CA design ပိုသင့်တော်သည်။

### 11.1 Isolated lab root CA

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

## 12. Transit Secrets Engine and Other Engines

Transit သည် data encryption/decryption operation ကို centralized API အဖြစ်ပေးသည်။ Plaintext data ကို KV လို storage ထဲ မသိမ်းဘဲ ciphertext ကို application database တွင် သိမ်းထားနိုင်သည်။ OpenBao key များကို raw export မလုပ်ဘဲ encrypt/decrypt permission ပေးနိုင်သည်။

```sh
bao secrets enable transit
bao write -f transit/keys/project-a-application
```

Example application ACL (exact key only):

```hcl
path "transit/encrypt/project-a-application" {
  capabilities = ["update"]
}
path "transit/decrypt/project-a-application" {
  capabilities = ["update"]
}
```

Dummy text test:

```sh
PLAINTEXT=$(printf '%s' 'dummy-test' | base64 | tr -d '\n')
bao write transit/encrypt/project-a-application plaintext="$PLAINTEXT"
unset PLAINTEXT
```

Real plaintext ကို command arguments / output ထဲ မထည့်ပါနှင့်။ Ciphertext format တွင် version ပါနိုင်သည်; `bao write -f transit/keys/project-a-application/rotate` သည် key version အသစ်ထုတ်ပေးခြင်းဖြစ်ပြီး old ciphertext ကို automatic re-encrypt မလုပ်ပေးပါ။ Rewrap / key minimum version / backup policy ကို planned change အဖြစ် စီမံပါ။

| Other engine | Use case |
|---|---|
| SSH | SSH certificate signing / controlled access |
| RabbitMQ | Dynamic broker credentials |
| LDAP | Managed LDAP credentials |
| Kubernetes | Dynamic Kubernetes credentials |
| TOTP | One-time password generation/validation |
| Cubbyhole | Per-token temporary storage, response wrapping |

Engine များအားလုံးကို enable မလုပ်သင့်ပါ။ Business need ရှိသော engine များသာ enable လုပ်ပြီး version-specific plugin support, security, permission နှင့် lease behaviour စစ်ပါ။

## 13. Troubleshooting — Userpass Login and Access Errors

### 13.1 Common error messages

- Ubuntu host မှာ `bao` command not found — Docker deployment တွင် CLI သည် container ထဲ၌သာ ရှိနိုင်သည်။
- `-no-store and -no-print cannot be used together` — invalid CLI option combination; authentication request မရောက်သေး။
- Valid userpass login command မှ `PUT http://127.0.0.1:8200/v1/auth/userpass/login/developer01` → 403 `permission denied` — request သည် OpenBao endpoint ရောက်ပြီး server က reject လုပ်သည်။ Nginx မဖြတ်သော direct container test ဖြစ်၍ proxy/TLS မူလအကြောင်းရင်း မဖြစ်နိုင်သလောက် နည်းသည်။
- `bao read auth/userpass/users/developer01` / `bao auth tune ...` → 403 — current CLI session တွင် admin token မရှိခြင်း သို့မဟုတ် policy မလုံလောက်ခြင်း ဖြစ်နိုင်သည်။ Browser login သည် CLI ကို authenticate မလုပ်ပေးပါ။
- Actual account config နှင့် lockout status ကို စစ်ပြီးမှ root cause အတည်ပြုပါ။ `developer01` သည် example account ဖြစ်သည်။

### 13.2 Step 1 — Stop repeated login attempts; verify admin session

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

### 13.3 Step 2 — Check auth mount and user existence

```sh
bao auth list -detailed
bao list auth/userpass/users
bao read auth/userpass/users/developer01
bao read sys/auth/userpass/tune
```

`userpass/` mount မှန်ရမည်။ Mount accessor ကို actual output မှ ယူပါ။ User မတွေ့လျှင် namespace / custom mount path မှားနေခြင်း စစ်ပါ။ `BAO_NAMESPACE` / `VAULT_NAMESPACE` နှင့် UI namespace တူရမည်။

### 13.4 Step 3 — Check lockout

```sh
bao read -format=json sys/locked-users
```

Default lockout threshold 5 failed attempts; lockout duration 15 minutes; counter reset 15 minutes. Custom config ကွာနိုင်သည်။ `developer01` ပါလျှင် authorized admin ဖြင့် unlock လုပ်ပါ။

```sh
# Replace MOUNT_ACCESSOR with verified auth_userpass_... value.
bao write -f sys/locked-users/MOUNT_ACCESSOR/unlock/developer01
bao read -format=json sys/locked-users
```

Account lockout feature ကို disable လုပ်စရာ မလိုပါ။ Login repeatedly စမ်းခြင်းကြောင့် lockout ပြန်ဖြစ်နိုင်သည်။ Lockout မရှိလျှင် next step သို့သွားပါ။

### 13.5 Step 4 — Check user configuration and reset password if approved

```sh
bao read auth/userpass/users/developer01
```

`token_bound_cidrs`, `token_strictly_bind_ip` (if present), `token_num_uses`, `token_type`, `token_ttl`, identity entity disabled state, mount policies နှင့် namespace ကို စစ်ပါ။ IP restriction ကို security approval မရှိဘဲ ဖြုတ်မပစ်ရ။ Password မှန်မမှန်ကို hash read ထုတ်ပြီး recover မလုပ်နိုင်ပါ။ Account owner နှင့် secure password reset လုပ်ပါ။

```sh
printf 'New password: '
IFS= read -r -s NEW_PASSWORD
printf '\n'
if [ -n "$NEW_PASSWORD" ]; then
  printf '%s' "$NEW_PASSWORD" | bao write auth/userpass/users/developer01/password password=-
fi
unset NEW_PASSWORD
```

Success ဖြစ်လျှင် account lockout status ပြန်စစ်ပါ။ Password change တစ်ခုတည်းက active tokens revoke မဖြစ်နိုင်ပါ။

### 13.6 Step 5 — Retry in independent developer session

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
bao login -no-print -method=userpass -path=userpass username=developer01
printf 'Exit code: %s\n' "$?"
```

- `0` → Authentication works. Now run `bao token lookup -field=policies` and verify allowed/denied paths.
- `403` → Authentication still fails. Check actual server version, lockout, identity state, CIDR, custom auth mount/namespace and audit request error. Do not repeatedly retry.
- CLI works / UI fails → browser login method, mount, namespace, TLS, URL, session/cookie, reverse proxy, browser Network response ကိုစစ်ပါ။

Root/admin terminal မှ `bao auth tune -listing-visibility=unauth userpass/` သည် UI discovery ကိုပြင်ခြင်းသာ ဖြစ်ပြီး CLI login 403 ကို ဖြေရှင်းသည့် command မဟုတ်ပါ။

### 13.7 Decision table

| Problem | Check | Action |
|---|---|---|
| `bao: command not found` | `sudo docker exec openbao bao version` | Use container CLI or install verified native CLI |
| Invalid CLI flags | `bao login -help` | Use `-no-print` alone in temp token session |
| Login 403 | Auth path, lockout, password, entity, CIDR | Admin inspection, unlock/reset if approved |
| Secret API 403 after login | `bao token capabilities ACTUAL_PATH` | Fix minimal ACL policy, verify mount/namespace |
| User UI not showing auth | auth mount tune / listing visibility | `-listing-visibility=unauth` if appropriate |
| UI not showing secret engine | Actual mount, KV version and metadata list | Grant required paths only |

Infrastructure-related errors အတွက် [Installation & Configuration Guide](./OpenBao_Installation_Configuration.md) ရှိ Troubleshooting အပိုင်းကို ကြည့်ပါ။

## 14. User and Access Command Reference

| Task | Command (inside container or native CLI) |
|---|---|
| Status | `bao status` |
| CLI help | `bao -help` |
| API path help | `bao path-help auth/userpass/users/developer01` |
| User login, hidden password prompt | `bao login -no-print -method=userpass username=developer01` |
| Policy check | `bao token lookup -field=policies` |
| Permission check | `bao token capabilities uat/data/project-a/application` |
| Auth list | `bao auth list -detailed` |
| User list | `bao list auth/userpass/users` |
| Read account settings | `bao read auth/userpass/users/developer01` |
| Locked users | `bao read sys/locked-users` |
| Policy list | `bao policy list` |
| Engine list | `bao secrets list -detailed` |
| KV list | `bao kv list -mount=uat project-a` |
| KV metadata | `bao kv metadata get -mount=uat project-a/application` |
| Token renew | `bao token renew` |

Docker deployment တွင် `sudo docker exec -it openbao sh` ဖြင့် container ထဲ ဝင်ပြီး `bao` commands သုံးပါ။ Admin-only commands များကို authorized session မှသာ run ပါ။

## 15. User and Access Acceptance Checklist

### Access control

- [ ] Admin named account works without root token.
- [ ] Developer can authenticate via UI and CLI.
- [ ] Developer can access assigned UAT path only; cannot read Production or destroy secrets.
- [ ] Read-only user cannot write/delete.
- [ ] AppRole token reads only service-specific secrets; renewal/re-authentication tested.
- [ ] Offboarding and token revoke test completed.
- [ ] Root recovery and key custody procedure approved; exposed credentials rotated if applicable.

## 16. Official Documentation and Reference Links

Installed version နှင့် UI/API differences ကို official documentation မှ verify လုပ်ပါ။

| Topic | Reference |
|---|---|
| Main docs | <https://openbao.org/docs/> |
| UI | <https://openbao.org/docs/configuration/ui/> |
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
| Root token recovery | <https://openbao.org/docs/commands/operator/generate-root/> |
| HTTP API | <https://openbao.org/api-docs/> |
