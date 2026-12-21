# 🛡️ crowdsec-typo3

Rules that reduce false positives when running TYPO3 CMS websites with CrowdSec, the
CrowdSec AppSec component (WAF) and the OWASP Core Rule Set (CRS).

🚧 **Status:** Work in progress.

## 🤔 What this repository is about

CrowdSec AppSec with the OWASP CRS blocks malicious requests, but regular TYPO3 requests can be
blocked as well: editors working in the backend, visitors submitting forms, and so on. The
log-based CrowdSec scenarios can also ban regular users, e.g. editors who click through the
backend quickly.

This repository provides rules that relax CrowdSec and the CRS for such regular TYPO3 requests,
as narrowly as possible. It does **not** (yet) contain rules that detect attacks.

The rules are written for the following setup:

- CrowdSec 1.7 or newer
- Nginx with the CrowdSec Nginx bouncer and AppSec enabled
- OWASP CRS (`crowdsecurity/appsec-crs`) running inband, i.e. blocking

⚠️ Every rule relaxes security to some degree. Read the notes of each rule in the
Rules section below before enabling it.

## 📋 Overview

| Rule | Type | Purpose |
|---|---|---|
| `derhansen/typo3-backend-session` | AppSec rule | Skip AppSec for TYPO3 backend requests with a backend session cookie |
| `derhansen/typo3-form-framework` | AppSec rule | CRS exclusions for the TYPO3 Form Framework (EXT:form) |
| `derhansen/typo3-backend-whitelist` | Parser (whitelist) | Keep log-based scenarios from banning backend users |

## 🚀 Installation

Clone the repository to `/etc/crowdsec-typo3` and symlink the rules into the CrowdSec
configuration directory (alternatively, you can simply copy the files there instead):

```bash
sudo git clone <repo> /etc/crowdsec-typo3

# AppSec rules
sudo ln -s /etc/crowdsec-typo3/appsec-rules/derhansen/<rule>.yaml /etc/crowdsec/appsec-rules/

# Parsers (whitelists)
sudo ln -s /etc/crowdsec-typo3/parsers/s02-enrich/derhansen/<parser>.yaml /etc/crowdsec/parsers/s02-enrich/
```

Check that CrowdSec lists the items as local items without errors:

```bash
sudo cscli appsec-rules list | grep derhansen
sudo cscli parsers list | grep derhansen
```

AppSec rules must also be enabled in your AppSec config, as described in their
section under Rules below. Parsers are active as soon as CrowdSec is restarted.

💡 Things to keep in mind:

- A `git pull` changes your live CrowdSec setup on the next CrowdSec restart. Always test the
  configuration before restarting (see Updating below).
- Whoever can write to `/etc/crowdsec-typo3` controls your CrowdSec setup. Keep it owned by root and run
  `git pull` as root.
- If a file is renamed or removed in the repository, the symlink breaks. Update or remove it manually.

### 🔄 Updating

```bash
cd /etc/crowdsec-typo3 && sudo git pull
sudo crowdsec -t && sudo systemctl restart crowdsec
```

`crowdsec -t` only tests the configuration. A broken rule can prevent CrowdSec from starting,
which disables the WAF or blocks all requests (depending on `APPSEC_FAILURE_ACTION` of your bouncer).

## 📜 Rules

### 🔑 AppSec rule `derhansen/typo3-backend-session`

File: `appsec-rules/derhansen/typo3-backend-session.yaml`

Skips AppSec inspection for requests to `/typo3/` that carry a `be_typo_user` cookie.

⚠️ **Security note:** the cookie can be forged by any client. Use this rule only if you accept
that the TYPO3 backend is not inspected by AppSec for such requests.

Add the rule to your AppSec config, directly after `crowdsecurity/base-config`:

```yaml
inband_rules:
  - crowdsecurity/base-config
  - derhansen/typo3-backend-session
  - crowdsecurity/crs
  # ...
```

```bash
sudo crowdsec -t && sudo systemctl restart crowdsec
```

### 📝 AppSec rule `derhansen/typo3-form-framework`

File: `appsec-rules/derhansen/typo3-form-framework.yaml`

CRS exclusions for the TYPO3 Form Framework (EXT:form):

1. The fields that EXT:form generates and signs (HMAC) are excluded from all CRS rules.
   TYPO3 validates the signature of these fields before it uses them.
   - `tx_form_formframework[<form-identifier>][__state]`
   - `tx_form_formframework[__trustedProperties]`
2. All form fields are excluded from the CRS SQL injection rules (tag `attack-sqli`) for POST
   requests. Free text in form fields often triggers these rules.

⚠️ **Risk:** a third-party finisher or extension that builds SQL from form values is no longer
protected by the CRS SQLi rules. All other CRS rules (XSS, RCE, PHP, ...) and the CrowdSec
virtual patches still apply. Only use this rule if you accept this risk.

Add the rule to your AppSec config, before `crowdsecurity/crs`:

```yaml
inband_rules:
  - crowdsecurity/base-config
  - derhansen/typo3-backend-session
  - derhansen/typo3-form-framework
  - crowdsecurity/crs
  # ...
```

```bash
sudo crowdsec -t && sudo systemctl restart crowdsec
```

### 🧑‍💻 Parser `derhansen/typo3-backend-whitelist`

File: `parsers/s02-enrich/derhansen/typo3-backend-whitelist.yaml`

Whitelists successful TYPO3 backend requests in HTTP access logs, so that log-based scenarios
(e.g. `crowdsecurity/http-crawl-non_statics`) do not ban editors who work in the backend.

- Only requests to `/typo3/` with a 2xx or 3xx status are whitelisted. Requests with a 4xx/5xx
  status (e.g. probing for non-existent files) are still evaluated by all scenarios.
- Paths containing `..` or an encoded `.` are never whitelisted.
- Access logs contain no cookies, so this whitelist cannot check for a backend session.
- It only affects log-based scenarios, not AppSec.

```bash
sudo crowdsec -t && sudo systemctl restart crowdsec
```

## ⚖️ License

MIT, see [LICENSE](LICENSE).
