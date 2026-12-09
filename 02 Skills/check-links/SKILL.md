---
name: check-links
description: Use to check that every link on the site, profiles and published pieces opens, points to the right place and matches Links.md.
---

# Check links

1. Collect public links from the live site, schema, sitemap, `07 My brand/Links.md`, the account register, `05 Content engine/Publish log.csv` and `09 Proof/Outside mentions.csv`. A public link is a page meant for visitors.
   Do not check private account links signed out: email and forwarding, password manager, GitHub repository, Cloudflare, schedulers, search tools, press service sign-ins, and any account marked "forwarding only", "not used", "declined", "refused" or under review. List them as "private, not checked". They are neither failures nor unchecked links. A link shown on the site, in the schema or in a published piece is always public and is always checked.
2. Open each one signed out, with `browser-assist` or by fetching the page. For websites on the copy and paste list in `browser-assist`, do not open or fetch them: the buyer opens each and tells you or sends a screenshot, recorded as "confirmed by buyer".
3. A link passes only if the page loads and shows the right person, page and name.
4. On the buyer's own site, the canonical address, the sitemap address and the served address are the same, with no redirect.
5. Fetch three site pages without a browser engine. Each shows its own text, title and canonical address.
6. If a platform blocks automatic checks, do not try another way: ask the buyer to open it and record "confirmed by buyer" with the date. Never pass it on your own.
7. For profiles, also record whether they link back to the site: yes, no or not allowed.
8. Write a table: address, where it appears, opens, right person, links back, checked by, date.
9. Report numbers checked, failed and not checked.
10. Fix files in `08 Website` and wrong entries in `Links.md`. Publish after one yes.
11. Update the "link ok" column in the publish log.
12. Save the result in `09 Proof/Gates` with the date.

The check passes with zero failures and zero unchecked public links. "Confirmed by buyer" counts as checked.
Stop after two repair rounds and use the fallback in the current step.
