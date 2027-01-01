<p align="center">
  <a href="https://ag.tavardt.com/nz/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Consent Mode v2 & NZ Privacy Act 2020 (IPPs) Framework (`@tavardt-nz/consent-mode-v2-framework`)

[![CI](https://github.com/TAVARDT-New-Zealand/consent-mode-v2-privacy-act-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-New-Zealand/consent-mode-v2-privacy-act-framework/actions/workflows/ci.yml)
[![TAVARDT Web Validator](https://img.shields.io/badge/TAVARDT-Web%20Validator-1e00ff.svg)](https://tools.tavardt.com/nz/consent-mode-v2-checker/)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](package.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

New Zealand Privacy Act 2020 (Information Privacy Principles: IPPs 1-13), Office of the Privacy Commissioner (OPC) guidance, and NCSC-NZ security alignment: zero-dependency JavaScript runtime + **`npx` CLI Auditor** + **GitHub Action**.

## Local Regulatory Requirements

" + "
".join(f"* {it}" for it in r['checklist_items']) + "

***

## 1. Audit your site in 5 seconds (CLI)

Zero cloning, zero dependencies:

```bash
npx @tavardt-nz/consent-mode-v2-framework https://ag.tavardt.com/nz/
```

### Sample terminal output

```text
==============================================================
  TAVARDT: Consent Mode v2 & NZ Privacy Act 2020 (IPPs) Auditor
==============================================================
  Target:  https://ag.tavardt.com/nz/
  Score:   [####################] 100/100 (Grade A+)
  Status:  COMPLIANT (>= 80)
--------------------------------------------------------------
  [OK]    consent default declaration present (+25 pts)
  [OK]    Execution order before GTM / gtag.js (+20 pts)
  [OK]    All 4 mandatory v2 signals set to "denied" (+25 pts)
  [OK]    ads_data_redaction & url_passthrough enabled (+10 pts)
  [OK]    No third-party pixels firing before consent (+15 pts)
  [OK]    NZ Privacy Act 2020 (IPPs) / Privacy notice reference detected (+5 pts)
--------------------------------------------------------------
  Web validator: https://tools.tavardt.com/nz/consent-mode-v2-checker/
==============================================================
```

### CLI Options (CI/CD & reporting ready)

* `--markdown`: outputs a clean table ready for Pull Requests, Notion, or client reports.
* `--json`: structured output for automation and monitoring.
* `--strict`: exits with code `1` if score < `80` (fails non-compliant deploys).

***

## 2. GitHub Actions Automation (PR Gate)

Add to `.github/workflows/consent-audit.yml`:

```yaml
name: Consent Mode v2 Audit
on: [push, pull_request]

jobs:
  consent-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-New-Zealand/consent-mode-v2-privacy-act-framework@v1
        with:
          target: https://ag.tavardt.com/nz/
          strict: 'true'
          format: 'markdown'
```

***

## 3. Runtime Setup in `<head>`

Load `consent-mode-v2.js` strictly **before** Google Tag Manager or `gtag.js`:

```html
<script src="consent-mode-v2.js"></script>
```

### Declarative blocking for third-party pixels (`Meta`, `TikTok`, `Hotjar`, etc.)

Third-party pixels without native Consent Mode support must use `type="text/plain"` and `data-tavardt-consent`:

```html
<script type="text/plain" data-tavardt-consent="marketing">
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

### Browser / npm API (auto-persistence & TypeScript)

```javascript
window.tavardtUpdateConsent({
  marketing: true,
  analytics: true,
  preferences: false
});

const current = window.tavardtGetConsent();
window.tavardtResetConsent();
```

Or via npm / bundler (includes `index.d.ts`):

```bash
npm install @tavardt-nz/consent-mode-v2-framework
```

```ts
import TAVARDTConsent from '@tavardt-nz/consent-mode-v2-framework';

TAVARDTConsent.updateConsent({ marketing: true, analytics: true, preferences: false });
```

***

## 4. Automated Tests

```bash
npm test
```

***

## 5. Frequently Asked Questions (NZ Legal & Technical FAQ)

### 1. How does default-denied Consent Mode v2 support the NZ Privacy Act 2020?

Under IPP 1 to IPP 4, agencies must collect personal information lawfully, transparently, and only as necessary. Declaring `denied` defaults before GTM loads ensures identifiers are not collected before user notice and authorisation.

### 2. Why is IPP 12 (Cross-Border Disclosure) relevant to analytics and ad pixels?

IPP 12 restricts sending personal information outside New Zealand unless comparable safeguards apply or the individual authorises the disclosure. Blocking non-essential tags until opt-in and enabling `ads_data_redaction` reduces unconsented offshore data transfers.

### 3. Does this runtime block third-party pixels like Meta or LinkedIn automatically?

Only tags wrapped with `type="text/plain" data-tavardt-consent="marketing"` are deferred until `tavardtUpdateConsent({ marketing: true })` is called; native Google tags obey Consent Mode v2 signals directly.

### 4. How do visitors withdraw consent under IPP 10 and IPP 11 limits?

Calling `window.tavardtResetConsent()` clears persisted `localStorage` preferences, resets all non-essential Consent Mode v2 signals to `denied`, and dispatches `tavardt_consent_reset` to the `dataLayer`.

### 5. How can teams audit a New Zealand site before deployment?

Use `npx @tavardt-nz/consent-mode-v2-framework https://your-site.co.nz --strict` or the GitHub Action to catch tag-sequencing issues and exposed pixels automatically.

***

## Useful Links

* **Free Web Validator (Browser):** https://tools.tavardt.com/nz/consent-mode-v2-checker/
* **Corporate Portal:** https://ag.tavardt.com/nz/
* **Technical Checklist:** [checklist.md](checklist.md)
* **Technical Contact:** https://ag.tavardt.com/nz/contact/

***

## License

Distributed under the MIT License. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
