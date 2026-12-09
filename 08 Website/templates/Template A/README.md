# Template A: warm editorial

Plain HTML and CSS. No build step, no libraries, no trackers. The only script is the short opening on Home (see below). The `build-site` skill says how to use it.

## `site\`: the first version (step 2.2)
Copy the contents of this folder into `08 Website\site`.
- `index.html`: Home, with one photo, name, title, location line, definition sentence, a few facts and social links
- `blog\index.html`: the blog list, empty until the first post
- `404.html`, `sitemap.xml`, `robots.txt`
- `assets\style.css`: layout, type and colours (colours at the top)
- `assets\favicon.svg`: browser tab picture with initials

Add one photo as `assets\photo.jpg`. `preview.png` shows this first version with sample words.

## The opening
Home first counts from 0 to 100, then shows the name and title (about 2 seconds, once per visit). A few lines of inline script and style in `index.html` do this. It is skipped when scripts are off or the visitor asks for less motion. To remove it, delete the part marked OPENING in the body and the style block under "OPENING style" in the head.

## `parts\`: used later, never copied as a whole
- `article.html`: one post (step 2.3 and after)
- `post-list-item.html`: its card in the blog list
- `about.html`, `contact.html`: step 4.8
- `home-sections.html`: more Home sections, each with the step that fills it

The first menu is Blog and a Contact button that leads to the foot of Home. Menu from step 4.8, which replaces it: `<a href="/about/">About</a><a href="/blog/">Blog</a><a href="/#faq">FAQ</a><a class="pill peach" href="/contact/">Contact</a>`. Keep the FAQ link only once the FAQ exists (step 4.5a).

## Placeholders
Everything in double curly brackets, such as {{NAME}}, is replaced with a confirmed fact. A line or section with no fact is removed.

## Note
The fonts load from Google Fonts. To avoid any outside request, remove the Google Fonts line in each page head. The site then uses system fonts.
