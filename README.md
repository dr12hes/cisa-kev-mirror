# cisa-kev-mirror

Daily mirror of CISA's [Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).

## Why this exists

CISA serves `known_exploited_vulnerabilities.json` from `cisa.gov`, fronted by Akamai. Akamai's WAF blocks many cloud-hosting ASNs (Hetzner, OVH, several Azure/AWS ranges) at the edge regardless of User-Agent. Vulnerability scanners running on those ASNs get HTTP 403 on every request.

NVD republishes most of the feed via `?hasKev`, but drops `knownRansomwareCampaignUse` — a meaningful prioritisation signal.

This repo's GitHub Actions workflow runs on `ubuntu-latest` (Azure residential-class egress, not blocked), pulls the canonical JSON, and republishes it as `cisa_kev.json` on the `latest` release. The repo is public so downloads work without authentication.

## How to use

```
curl -sSL https://github.com/dr12hes/cisa-kev-mirror/releases/download/latest/cisa_kev.json | jq .
```

Refresh cadence: daily at 04:17 UTC. Trigger manually with:

```
gh workflow run mirror.yml --repo dr12hes/cisa-kev-mirror
```
