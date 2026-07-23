# Positive Group — Localization Site Configuration

Single source of truth for the localization-url-hreflang skill.
Maintained by Sats. Managers: do not edit — contact Sats for changes.

Last updated: 2026-07-23

| Site | Canonical host | Trailing slash | English base | Live language subfolders | Blog path (EN) | x-default target |
|---|---|---|---|---|---|---|
| nocrm.io | https://www.nocrm.io | no | root / | /fr, /es, /pt, /it, /de | /blog | English (root) |
| rapidmail.com | https://www.rapidmail.com | TBD | root / | none yet — structure TBD, contact Sats | no blog yet | English (root) |
| iconosquare.com | https://www.iconosquare.com | no | root / | /fr, /es, /de | /blog-esm2 | English (root) |
| signitic.com | https://www.signitic.com | no | /en | /en, /fr, /it, /de | /en/resources | English (/en version) |
| user.com | https://www.user.com | no | root / | /fr, /es, /pl, /it, /de | /blog | English (root) |
| surferseo.com | https://surferseo.com | yes | root / | /fr, /de | /blog | English (root) |

## Notes

- Trailing slash: whether canonical URLs on that site end with "/".
  Verified against live canonical tags, July 2026. Surfer confirmed
  trailing-slash by Sats (canonical tag check, July 2026).
- signitic.com special case: English is itself a subfolder (/en). The
  hreflang "en" entry and x-default both point at the /en URL, never the
  bare root.
- Localized blog paths: unless listed below, verify against one existing
  localized URL on the site before assuming the English blog path carries
  over to other languages.

## Localized blog path overrides

(none confirmed yet — add rows here as they're verified, e.g.
"signitic.com fr: /fr/ressources")
