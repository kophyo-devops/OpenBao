# OpenBao — Secret Management Documentation

<img src="https://kifarunix.com/wp-content/uploads/2026/04/openbao-kubernetes-auth-on-openshift.png" alt="Logo" width="1000">

OpenBao ကို အသုံးပြု၍ Application Credentials, Database Passwords, API Keys, TLS Certificates နှင့် အခြား Sensitive Information များကို စနစ်တကျ စီမံခန့်ခွဲနိုင်ရန် ရည်ရွယ်ထားသော Technical Documentation ဖြစ်သည်။

ဤ Repository တွင် OpenBao Installation, Server Configuration, Security Hardening, User Management, Access Control နှင့် Application Integration အတွက် လိုအပ်သော လုပ်ဆောင်ချက်များကို အဆင့်လိုက် စုစည်းထားသည်။ System Administrator, DevOps Engineer နှင့် Developer များအတွက် Reference Guide အဖြစ် အသုံးပြုနိုင်သည်။

## Documentation

| Guide | Description | Target Audience |
| --- | --- | --- |
| [Installation & Configuration Guide](./OpenBao_Installation_Configuration.md) | Infrastructure setup, deployment, TLS, storage, monitoring, backup နှင့် maintenance | System Administrators, DevOps Engineers |
| [User Guide](./OpenBao_User_Guide.md) | Authentication, ACL Policies, User Management, Secret Management နှင့် Application Integration | Administrators, Developers, Application Owners |

## Repository Structure

```text
.
├── README.md
├── OpenBao_Installation_Configuration.md
└── OpenBao_User_Guide.md
```

## Installation & Configuration

[Installation & Configuration Guide](./OpenBao_Installation_Configuration.md) တွင် အောက်ပါအကြောင်းအရာများ ပါဝင်သည်။

- System Architecture, VM Requirements နှင့် Network Ports
- Ubuntu, Docker Engine နှင့် Docker Compose Installation
- Existing Deployment Inspection နှင့် Fresh Installation
- OpenBao Server Configuration နှင့် Integrated Storage (Raft)
- Initialization, Seal နှင့် Unseal
- Self-Signed Certificate, Internal CA, DNS နှင့် Nginx Reverse Proxy
- Audit Logging, Monitoring နှင့် Health Checks
- Backup, Restore နှင့် Disaster Recovery
- High Availability (HA), Upgrade နှင့် Rollback
- Security Hardening နှင့် Infrastructure Troubleshooting
- Native Ubuntu နှင့် Windows Docker Desktop Setup
- Deployment Acceptance Checklist

## User Guide

[User Guide](./OpenBao_User_Guide.md) တွင် အောက်ပါအကြောင်းအရာများ ပါဝင်သည်။

- Authentication Methods နှင့် Token Lifecycle
- Administrator, Developer နှင့် Read-only User Management
- Web UI နှင့် CLI အသုံးပြုနည်း
- ACL Policies နှင့် Role-Based Access Control (RBAC)
- KV Version 2 Secrets Engine
- Identity Groups, LDAP နှင့် OIDC / SSO
- AppRole Authentication နှင့် Application Integration
- Bun / Node.js နှင့် OpenBao Agent
- PostgreSQL Dynamic Credentials
- PKI နှင့် Transit Secrets Engines
- Login Errors, Permission Troubleshooting နှင့် User Offboarding
- User and Access Acceptance Checklist

## Reference Environment

| Component | Reference |
| --- | --- |
| Operating System | Ubuntu 26.04.1 LTS |
| OpenBao | 2.7.x (image example: 2.7.3) |
| Deployment | Docker Compose |
| Storage | Integrated Storage (Raft) |
| Reverse Proxy | Nginx |
| TLS | Internal CA / Self-Signed Certificate (lab) |
| Human Authentication | Userpass / OIDC / LDAP |
| Application Authentication | AppRole |
| Access Control | ACL Policies / RBAC |
| Secrets Management | KV v2, Database, PKI, Transit |

Version နှင့် Deployment Environment အလိုက် Configuration နှင့် Commands များ ကွာခြားနိုင်သည်။ Production Environment တွင် အသုံးမပြုမီ သက်ဆိုင်ရာ version နှင့် ကိုက်ညီမှုရှိကြောင်း စစ်ဆေးပြီး Staging Environment တွင် စမ်းသပ်ရမည်။

## Getting Started

1. OpenBao အသစ်တည်ဆောက်မည်ဆိုပါက [Installation & Configuration Guide](./OpenBao_Installation_Configuration.md) မှ စတင်ပါ။ Existing Deployment ဖြစ်ပါက Inspection အပိုင်းကို အရင်လုပ်ပါ။
2. Installation, Initialization, Unseal, HTTPS နှင့် Health Checks များကို အတည်ပြုပါ။
3. [User Guide](./OpenBao_User_Guide.md) တွင် Authentication Methods, ACL Policies နှင့် User Accounts များကို ပြင်ဆင်ပါ။
4. သက်ဆိုင်ရာ User နှင့် Application များအတွက် Secret Access ကို Least Privilege အတိုင်း သတ်မှတ်ပါ။
5. Backup, Audit Logging, Monitoring နှင့် Acceptance Checks များကို စမ်းသပ်ပြီးမှ Production တွင် အသုံးပြုပါ။

## Security Guidelines

- Root Token ကို Initial Setup နှင့် Emergency Recovery အတွက်သာ အသုံးပြုပါ။
- User တစ်ယောက်ချင်းစီအတွက် Individual Account နှင့် လိုအပ်သည့် ACL Policies များကို သတ်မှတ်ပါ။
- UAT နှင့် Production Secrets များအတွက် Access Control သီးခြားထားပါ။
- Application များအတွက် AppRole သို့မဟုတ် သင့်လျော်သော Workload Authentication ကို အသုံးပြုပါ။
- HTTPS နှင့် Certificate Verification ကို အသုံးပြုပြီး Production တွင် TLS Verification မပိတ်ပါနှင့်။
- Root Tokens, Unseal Keys, Passwords, Private Keys, Secret IDs, Actual `.env` Files, Audit Logs နှင့် Backup Files များကို Git Repository ထဲ မတင်ပါနှင့်။
- Existing Deployment တွင် `operator init` ပြန်လုပ်ခြင်း၊ Storage Volume ဖျက်ခြင်း၊ Auth Method disable လုပ်ခြင်းတို့ မလုပ်မီ သက်ရောက်မှုနှင့် Recovery Procedure များကို စစ်ဆေးပါ။
- Backup များကို လုံခြုံစွာ သိမ်းဆည်းပြီး Restore Procedure ကို ပုံမှန် စမ်းသပ်ပါ။

Documentation အတွင်းရှိ Account Names, Project Names, IP Addresses, Domain Names နှင့် Configuration Values များသည် Examples များဖြစ်ပြီး မိမိအသုံးပြုမည့် Environment အတိုင်း ပြောင်းလဲသတ်မှတ်ရမည်။

## Official References

| Resource | Link |
| --- | --- |
| OpenBao Documentation | [openbao.org/docs](https://openbao.org/docs/) |
| OpenBao Source Code | [github.com/openbao/openbao](https://github.com/openbao/openbao) |
| OpenBao Releases | [Release Notes](https://github.com/openbao/openbao/releases) |
| OpenBao HTTP API | [API Documentation](https://openbao.org/api-docs/) |
| OpenBao CLI | [CLI Reference](https://openbao.org/docs/commands/) |
| Docker Engine | [Docker Documentation](https://docs.docker.com/engine/install/ubuntu/) |
| Nginx | [Nginx Documentation](https://nginx.org/en/docs/) |

---

ဤ Documentation ကို OpenBao Deployment နှင့် Daily Operations အတွက် Reference Guide အဖြစ် အသုံးပြုနိုင်သည်။ Configuration အပြောင်းအလဲများကို Version Control ဖြင့် စီမံပြီး Sensitive Information များကို Repository ပြင်ပတွင် လုံခြုံစွာ ထိန်းသိမ်းပါ။
