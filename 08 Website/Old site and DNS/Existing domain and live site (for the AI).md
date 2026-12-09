# Existing domain and live site (for the AI)

Read only if the buyer already owns a domain or has a live website (steps 1.2, 2.1, 2.2).

## Before any change
- Save a copy of any old site that can bring it back (the provider's backup or export), a record of all DNS entries (email records included) and how to go back, as `08 Website\README.md` says. If you cannot say how to put it back, change nothing.
- Leave alone what the inventory says to leave alone.
- Put every change in one numbered list and get one yes. Say that a nameserver change can affect email.

## Existing domain
- Buy no second one. Recommend moving it to Cloudflare; the buyer chooses.
- Nameserver change: the domain stays registered where it is. Transfer: the registration moves; it can be locked about 60 days and can cost a renewal fee (VERIFY). The buyer types any transfer code only on the provider's page.
- Compare Cloudflare's records with your record one by one, email first. VERIFY: whether DNSSEC must be off first.
- Afterwards check the old site opens and ask for one test mail. If something broke, put the old settings back.
- No move wanted: leave it there and guide the buyer at their own provider.
- Save L3, the register row and check automatic renewal.

## Live website
- Ask: keep it or replace it? Recommend keeping a site that works. Save the choice as a later answer.
- Keep: follow "Keeping the current website" in the build-site skill. No GitHub or hosting needed. Use the keep gate.
- Replace: never upload over the live site or into its repository. Make a test page `08 Website\test\index.html` with the name, nothing private and `<meta name="robots" content="noindex">`, on the free preview address only. The domain changes in step 2.2.

## Domain settings not at Cloudflare
Do not change nameservers just for hosting. Use the preview address, or point only www with one record where allowed (VERIFY), after a yes.

## Publishing over an old site
Check that the copy, DNS record and way back are current, and say in the list that publishing replaces the old site.
