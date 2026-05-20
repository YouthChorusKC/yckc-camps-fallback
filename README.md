# YCKC Camps Static Fallback

This public repo serves the static emergency fallback for:

`https://camps.youthchoruskc.org`

It is intentionally static: no registration form, no payments, and no database writes. During outages, families are asked to email a timestamped registration-hold request to `info@youthchoruskc.org`.

## Current Fallback DNS

Cloudflare DNS record:

- Zone: `youthchoruskc.org`
- Record: `camps`
- Type: `CNAME`
- Target while fallback is active: `YouthChorusKC.github.io`
- Proxied: `true`

## Restore Railway

When the Railway app is healthy again, restore the Cloudflare DNS record to:

`yckc-camps-production.up.railway.app`

Keep it proxied.

After switching back, verify:

```powershell
Invoke-WebRequest -UseBasicParsing "https://camps.youthchoruskc.org/api/health"
Invoke-WebRequest -UseBasicParsing "https://camps.youthchoruskc.org/"
```

While fallback is active, `/api/health` returns a static `fallback` response and `404.html` mirrors the homepage so deep registration links land on the outage page.
