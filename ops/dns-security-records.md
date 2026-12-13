# BaitLogic DNS Security Records

Apply these records in the authoritative DNS provider for `bait-logic.com`.

## TXT

SPF, where BaitLogic currently sends no email:

```text
v=spf1 -all
```

DMARC, after the mail pipeline and approved sending providers are confirmed:

```text
_dmarc TXT "v=DMARC1; p=reject; sp=reject; adkim=s; aspf=s"
```

Do not publish DMARC rejection until every legitimate sender has valid SPF and DKIM.

## CAA

CAA is already present. Preserve the existing allowed certificate authorities.

## Subdomains

Remove unused DNS records for `app`, `api`, `cdn`, and `mail` unless a live service is intentionally assigned to each name.

Retain `www` only if it is intentionally part of the public domain strategy. It may remain a CNAME to the Vercel custom-domain endpoint.
