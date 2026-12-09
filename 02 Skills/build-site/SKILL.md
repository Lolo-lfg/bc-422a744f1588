---
name: build-site
description: Use for steps 2.1, 2.2, 4.8 and 4.9, for adding a blog article and for later changes to the buyer's website.
---

# Build site

The site lives in the buyer's own GitHub repository and is hosted on their own Cloudflare account (recommended), or on the services they chose in step 2.1; read GitHub and Cloudflare below as those. Local files are in `08 Website`. Read `08 Website\README.md` first.

## Before you start
Read the Brand style, Brand File, ground rules, About Me (once it exists), name file and `Inventory and permissions.md` in `07 My brand`. A website or domain marked leave alone is left alone. Open the step file for the work first (1.2, 2.1, 2.2, 4.8 or 4.9) and follow its safety lines. Check `04 Photos and videos/Processed/Images` for the approved headshot.

Before touching a live site or DNS: save a copy of the old site and a record of all DNS entries, email records included, in `08 Website\Old site and DNS`. A test page never goes over a live site.

The copy must be one that can bring the old site back. Pictures of the pages or saved page text are not enough for a site with an editor or database: use the provider's own backup or export (VERIFY what it includes). Write in `08 Website\Old site and DNS` how to put the old site and the old records back, and list the old page addresses. If you cannot say how, do not replace the site.

Before you push files, publish or change a record, name the account, domain and repository (for GitHub also the name and email the files are saved under, VERIFY how to see them), check them against the account register, and include them in the one numbered list the buyer says yes to.

The buyer creates the GitHub, Cloudflare and Search Console accounts and does passwords, codes, terms and payment. You do the repository, deploy, DNS preparation, verification and sitemap.

## Keeping the current website
Use this instead of Build and Publish below when the buyer keeps their site.
1. Read the live pages. List what is missing for Home, About, Blog and Contact: the frozen bio, the definition sentence, a contact address, one title and description per page, sitemap, a `robots.txt` that allows search engines, and the schema block of step 4.9. Draft only what is missing, in `08 Website\drafts`.
2. Before the first change, save a backup or export that can bring the site back, as in `08 Website/Old site and DNS`. Show the texts and get one yes. Then add them in the site's own editor with `browser-assist`, or give the buyer a page of instructions for whoever manages the site. VERIFY: what that site system allows.
3. If the system cannot take a file or a block, write that in `STATE.md` and go on. Never replace or move the site on your own.
4. Later steps that say publish, blog or sitemap use the same route: the site's own editor, one approved change at a time. With no blog there, ask the buyer whether to add one in that system. If not, early posts go on Medium (step 3.3), and step 6.2 waits until step 3.3 or 5.3 is passed or submitted, then publishes the first article on a writing platform, and that link is the proof.

## Build
One structure, always: `08 Website\site` holds what goes online, and the chosen template folder in `08 Website\templates` holds everything you copy from.
1. Show the buyer `preview.png` from `templates\Template A` and `templates\Template B`. If a template folder is missing, stop and write it in `STUCK.md`.
2. Copy the contents of the chosen template's `site\` folder into `08 Website\site`. Keep `_headers`, which is already there. If `site\index.html` already exists, the site is built: change it, do not copy the template over it. Write the template letter under "Our settings" in `08 Website\README.md`.
3. Fine-tune with the colours and fonts of the approved brand style: colours are at the top of `site\assets\style.css`. A changed font is changed in `style.css` and in the font line of every page head. Plain HTML and CSS, no build tool, readable without scripts (keep the template's small intro script, which counts 0 to 100 and shows name and title; the page works without it). Do not add a dark mode.
4. Replace every placeholder in double curly brackets with confirmed facts. If a fact is missing, remove that line or section. Never fill it with a guess. Social links are full links; remove the ones not used, everywhere they appear.
5. Copy the approved headshot to `site\assets\photo.jpg`. Put the buyer's initials in `site\assets\favicon.svg`, in the brand colours.
6. Complete `sitemap.xml` and `robots.txt`. Allow search engines and AI search tools and block AI training robots unless the buyer asks otherwise; say so in one line. VERIFY: current crawler names on each provider's own page, and that the `_headers` file is read by the buyer's hosting type.

### First version (step 2.2)
Home and Blog only: exactly the files in the template's `site\` folder.
- Home has the photo, name, title, location line, definition sentence, a few publishable facts and the confirmed social links. The blog list is empty.
- Nothing from `parts\` is added, and no link goes to a page that does not exist yet. One exception: with a contact address the buyer already shows in public, add the email block from `parts\home-sections.html`.
- The small WebSite block on Home stays. Other hidden facts and `llms.txt` come in step 4.9.

### More pages and sections (steps 4.5a and 4.8)
- Start each new page from the template's `parts\` folder, then give it the same header, footer and font line as `site\blog\index.html`.
- Step 4.5a: the FAQ block in `parts\home-sections.html` (or a page `site\faq\index.html`). Add the FAQ link to the menu of every page.
- Step 4.8: copy `parts\about.html` to `site\about\index.html` and `parts\contact.html` to `site\contact\index.html`. Add the About and Contact links to the menu of every page in `site`, `404.html` and all posts included (the template README shows the menu). Template B: add them under "On this site" in each footer too. Add both addresses to the sitemap. Add the email line or button from `parts\home-sections.html`, link the author name on each post to `/about/`, and add the other Home sections only where confirmed facts already fill them.
- CV: add it only after the buyer has seen it and agreed, as `site\assets\cv.pdf`. Remove home address, birth date, phone and ID numbers unless they say otherwise. With no CV, remove the line marked data-optional="cv".

### Hidden search facts (step 4.9)
- The blocks are in `templates\schema.html`; the article block for posts is in the template's `parts\article.html`. The one Person block is on About, inside ProfilePage. Home has a small block that only points to the same "@id". Never copy the Person. List the personal details for the buyer's yes. Remove any field without a confirmed value. "dateCreated" and "dateModified" are the real dates the About page was made and last changed. Add "alternateName" only for another name the buyer really uses and agrees to show. Home keeps its WebSite block.
- Add "sameAs" inside the Person (on About) only for profiles that are live and checked, as a list of full links. Leave it out when there are none.
- `llms.txt` is an optional extra: Google Search does not use it, so no step depends on it. If the buyer wants it, copy `templates\llms.txt` to `site\llms.txt` and fill it.

## Check before every publish
1. Search every file in `site` for "{{". There must be no result. In names and text, write & as &amp; and < as &lt; in HTML, and escape double quotes inside JSON-LD.
2. Each canonical line, "og:url" and sitemap entry is the same address: https, the main domain, ending in a slash. 404.html has no canonical and is not in the sitemap.
3. Every JSON-LD block and `sitemap.xml` can be read without errors.
4. Every link and picture that points inside the site leads to a file that is in `site`.
5. Preview at computer width and at phone width (about 375 pixels). Nothing scrolls sideways. If you cannot preview, show the page text for approval and check both widths on the live site.

## Publish
1. Show the buyer the pages. Wait for "publish".
2. Put the contents of `site` online with the publish method saved in step 2.1. VERIFY: current menu names on GitHub and Cloudflare before telling the buyer where to click.
3. Open every page on the live domain. The address shown must equal the canonical line, with no redirect. Use `check-links`.
4. For schema, run the Schema.org validator and Google's Rich Results Test on the About page. The validator must show one Person and no errors. Google's test must show no errors. If Google reports no items, note that in `STATE.md`.

## If something goes wrong after publishing
Stop. Put back the last working version (VERIFY how in the repository or host) or the old records saved in `08 Website\Old site and DNS`. Check the site and that email still arrives. Write it in `STUCK.md`.

## Add a post
Only for an article whose text the buyer has approved.
1. Make a short slug from the title: small letters, digits and hyphens. Check that `site\blog\<slug>` does not exist.
2. Copy the chosen template's `parts\article.html` to `site\blog\<slug>\index.html`. Give it the same header, footer and font line as `site\blog\index.html`, so the menu and look match.
3. Fill every placeholder with the approved text. Remove or add headings, paragraphs and questions to match it. Keep at most one call to action; with none, remove its box. With an article picture, replace the empty `cover` area with an `img class="cover"`; with none, leave the area and remove the "image" line. Until step 4.9, remove the whole JSON-LD block. From step 4.9, write "datePublished" and "dateModified" with date, time and time zone. From step 4.8, link the author name to `/about/`.
4. Copy the chosen template's `parts\post-list-item.html` into `site\blog\index.html`, at the top of the list with id "posts" (newest first), and fill it. If the line with id "no-posts" is there, remove it. If Home has a writing section, update its cards too.
5. Add the address `https://<domain>/blog/<slug>/` to `site\sitemap.xml`.
6. If the site keeps `site\llms.txt` (optional), add one line under "## Articles": `- [Title](https://<domain>/blog/<slug>/): summary`.
7. In titles and summaries, write & as &amp; in HTML and XML. Inside JSON-LD, put a backslash before any double quote.
8. Run "Check before every publish", show the preview and wait for "publish".
9. After publishing, open the article, the blog page, the sitemap and `llms.txt` if the site has one. Use `check-links`.

To change a live article, edit the same file, keep the same address and update "dateModified".

Never type a password. Never save a key or token in this folder. The buyer accepts connections between accounts.
