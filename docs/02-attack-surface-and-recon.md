# Attack Surface Identification and Reconnaissance

## Recorded discovery results

| Metric | Result in source report |
|---|---:|
| Unique subdomains | 4,343 |
| Live hosts | 1,110 |
| Separately analyzed local dataset | 187,838 unique entries |

The 187,838-entry dataset analysis and the 4,343-subdomain discovery result are described in different sections of the source report; they should not be conflated as the same dataset or collection stage.

## Hostname categories of interest

The report highlights the following names based on their apparent service roles:

- `api.vanguard.com` — API-related service
- `login.vanguard.com` — login/authentication-related service
- `oauth.vanguard.com` — OAuth-related service
- `developer.vanguard.com` — developer-facing service
- `portal.dap-orchestrator.cdn.web.vanguard.com` — portal/application-related host

These labels are based on hostname naming and report observations. They do not prove the presence of a specific vulnerability or establish that each hostname was individually tested.

## Public web observations

The final report records HTTPS redirect behavior, HSTS presence, TLS 1.2 and TLS 1.3 support, Akamai edge indicators, a Next.js-based frontend, public JavaScript/CSS references, and frontend metadata/configuration observations.

## Interpretation

Reconnaissance results help prioritize future authorized review. They are not vulnerability findings by themselves. Authentication, authorization, API access control, and input-handling areas were identified as potential assessment topics, but the source report does not demonstrate an authentication flaw or bypass.
