# saiservizivfr.it - static copy of the Wix site

Plain HTML/CSS/JS, no build step. Open `index.html` or run `python -m http.server`.

## Domain
- Registrar: Aruba (ARUBA-REG), registrant Akshay Khanna, expires 2027-04-28.
- Wix does NOT own it; only the nameservers point to Wix (ns8/ns9.wixdns.net).
- To move: either change the DNS records at Aruba's panel, or change the nameservers at Aruba from wixdns to Aruba's own and add the records there.
  - GitHub Pages: apex A records 185.199.108.153 / .109.153 / .110.153 / .111.153, and `www` CNAME to `<user>.github.io`.
  - Render: add the custom domain in the static site settings and follow the records it shows.
  - Email: the site has no MX records on Wix (mail is Gmail), so nothing to preserve - verify before switching.
- Do NOT cancel the Wix plan until DNS has moved and the new site is live.

## Typos left as in the original
"Benvenunti" (og/twitter description), "Richesta 104"; copyright says 2023.

## Contact
No form: visitors use the email and phone cards. The email typo in the contact card was fixed to saiservizivfr@gmail.com (matches the header) - confirm it is the right address.

## Fonts
Self-hosted in `fonts/` (no Google requests). Futura and Helvetica (licensed Wix fonts) are replaced by Jost and Helvetica/Arial.
