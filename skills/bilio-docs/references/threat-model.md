# Threat model: <project>

> Version <n> · Status: draft | approved at G2 on <date> · Based on architecture v<n> · Task: <link>

## 1. What we protect
| Asset | Why it's valuable | Sensitivity (low, medium, high) |
|---|---|---|

## 2. Who could attack or misuse it
<Anonymous visitors, logged-in users acting beyond their rights, bots, a curious employee of the client, a stolen session…>

## 3. Entry points and trust boundaries
<Browser → Cloudflare → Caddy → app → database; admin screens; email; uploads; webhooks; imports; outside APIs.>

## 4. Threats
Categories (STRIDE): **S**poofing, **T**ampering, **R**epudiation, **I**nformation disclosure, **D**enial of service, **E**levation of privilege.

| ID | Threat | Category | Where | P | I | Mitigation | Task | Status |
|---|---|---|---|---|---|---|---|---|

## 5. Personal data
| Data | Purpose | Minimised? | Kept for | Deletion and export | Law (09-08, GDPR) |
|---|---|---|---|---|---|

## 6. Abuse cases
<How a legitimate feature could be misused: spam through the contact form, scraping, account enumeration, coupon abuse…>

## 7. Security requirements for build tasks
- **SR-01** <requirement>, applies to <tasks>
- **SR-02** …

## 8. Residual risks
<What stays after the mitigations. Each needs Bilal's acceptance at G2; copy them to the risk register.>
