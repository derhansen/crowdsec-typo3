# crowdsec-typo3

CrowdSec rules for TYPO3 CMS websites.

**Status:** Work in progress.

## Goal

Provide rules that help protect TYPO3 websites with [CrowdSec](https://www.crowdsec.net/),
and share them with the community (CrowdSec Hub).

## Installation

Clone the repository to `/etc/crowdsec-typo3` and symlink the rules into the CrowdSec
configuration directory (alternatively, you can simply copy the files there instead):

```bash
sudo git clone <repo> /etc/crowdsec-typo3
sudo ln -s /etc/crowdsec-typo3/appsec-rules/derhansen/<rule>.yaml /etc/crowdsec/appsec-rules/
```

Check that CrowdSec lists the rule as a local item without errors:

```bash
sudo cscli appsec-rules list | grep derhansen
```

Then enable the rule as described in its section under [Rules](#rules).

Things to keep in mind:

- A `git pull` changes your live WAF on the next CrowdSec restart. Always test the
  configuration before restarting (see [Updating](#updating)).
- Whoever can write to `/etc/crowdsec-typo3` controls your WAF. Keep it owned by root and run
  `git pull` as root.
- If a file is renamed or removed in the repository, the symlink breaks. Update or remove it manually.

### Updating

```bash
cd /etc/crowdsec-typo3 && sudo git pull
sudo crowdsec -t && sudo systemctl restart crowdsec
```

`crowdsec -t` only tests the configuration. A broken rule can prevent CrowdSec from starting,
which disables the WAF or blocks all requests (depending on `APPSEC_FAILURE_ACTION` of your bouncer).

## Rules

### AppSec rule `derhansen/typo3-backend-session`

File: `appsec-rules/derhansen/typo3-backend-session.yaml`

Skips AppSec inspection for requests to `/typo3/` that carry a `be_typo_user` cookie.

**Security note:** the cookie can be forged by any client. Use this rule only if you accept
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

### AppSec rule `derhansen/typo3-form-framework`

File: `appsec-rules/derhansen/typo3-form-framework.yaml`

CRS exclusions for the TYPO3 Form Framework (EXT:form):

1. The fields that EXT:form generates and signs (HMAC) are excluded from all CRS rules.
   TYPO3 validates the signature of these fields before it uses them.
   - `tx_form_formframework[<form-identifier>][__state]`
   - `tx_form_formframework[__trustedProperties]`
2. All form fields are excluded from the CRS SQL injection rules (tag `attack-sqli`) for POST
   requests. Free text in form fields often triggers these rules.

**Risk:** a third-party finisher or extension that builds SQL from form values is no longer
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

## License

To be defined.
