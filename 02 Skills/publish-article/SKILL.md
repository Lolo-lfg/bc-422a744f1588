---
name: publish-article
description: Use to check an article, publish it on the buyer's own blog and publish its rewrites on writing platforms.
---

# Publish article

## Draft check (every draft, before the buyer sees it)
- The checklists in `05 Content engine/Writing rules.md` and the platform's `Writing instructions.md`
- Every name, number, date and quote traced to a Brand File line or story
- Nothing the buyer asked to leave out
- No banned name or word, nothing marked "never publish" in the Brand File
- Title about 60 characters or less, with a short page description
- Answer in the first sentences, headings as questions, short FAQ
- One call to action, and a link back to the buyer's own site
- Every link is in `07 My brand/Links.md` or has been opened
- Pictures fit the platform card and are not reused by mistake
- Not already in `Publish log.csv`
- A rewrite has its own title, opening and structure

Early posts (step 2.3): they may be a few hundred words, need no topic list, finished voice guide (the first version from step 1.4 is enough), FAQ, question headings or call to action, and use the buyer's saved words or a draft from confirmed facts that the buyer approves. Every safety and fact line above still applies.

If one item fails, fix it first.

## Publish on the own blog (only after "publish")
Kept website: publish in its own editor (see "Keeping the current website" in `build-site`), then do points 4 to 10.
1. Confirm title, page address and tags. The address may not change later.
2. Follow "Add a post" in the `build-site` skill (it uses the `parts` folder of the chosen template in `08 Website/templates`). Text readable without scripts.
3. Check that the blog index, sitemap and internal links are updated (and `llms.txt` if the buyer keeps one).
4. From step 4.9 on, check the article schema: author with name, About page link and the same "@id" as the one Person on About, dates with time and time zone, and the article picture if there is one. No separate second Person block.
5. Check the canonical address. It equals the sitemap address and the served address, with the same trailing slash rule as the rest of the site.
6. Publish with the `build-site` skill.
7. Fetch the live page without a browser engine: it shows its own text, title and canonical address.
8. Open it, click every link, check the phone-sized view.
9. Add the row to `05 Content engine/Publish log.csv`.
10. Request indexing. VERIFY: menu names and daily limits in Search Console.

## Writing platforms
1. Publish a rewrite only on its calendar date, after the blog version is live.
2. Read the platform card. VERIFY: original-page link setting, link rules, tags, length, AI label (the buyer decides before it is written).
3. A new account gets one piece, then waits. Never use bulk import.
4. Use `browser-assist`. For websites on its copy and paste list (Medium and Publish0x among them), the buyer pastes and publishes. Publish0x takes only text the buyer wrote themselves: draft and reword nothing for it.
5. Name the account in the list the buyer says yes to.

Stop after two repair rounds. Published and approved text changes only if the buyer names it.
