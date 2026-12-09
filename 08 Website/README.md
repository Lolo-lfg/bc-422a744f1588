# Website

Your own site files. Your AI builds them here in steps 2.1, 2.2, 4.8 and 4.9. No passwords or keys in this folder.

## What is where
- `site\`: everything that goes online. Upload the contents of this folder to the top of your repository, and nothing else. No build command is needed. VERIFY: the output folder setting in Cloudflare.
- `templates\`: the two website templates, `Template A` and `Template B`, plus the hidden search facts (`schema.html`) and `llms.txt` for step 4.9. Not published.
- `test\`: a one-page test, only when a live site is to be replaced (step 2.1). Your AI makes this folder.
- `drafts\`: article drafts. Your AI makes this folder when needed. Not published.
- `Old site and DNS\`: copy of an old site and record of the domain settings, saved before anything changes. Not published.

## Templates
You choose `Template A` or `Template B` in step 2.2. Its `site\` folder is copied into `site\` and becomes your website. Its `parts\` folder holds the post, the About and Contact pages and the extra sections for later steps. Until step 2.2, `site\` holds only the settings file `_headers`.

## Placeholders
Everything in double curly brackets, such as {{NAME}}, must be replaced.
- {{DOMAIN}} is the main address without https:// and without a slash. Include www only if that is your main address.
- Add your photo as `site\assets\photo.jpg`. A square one works.
- Add your CV as `site\assets\cv.pdf`. With no approved CV, remove the line marked data-optional="cv" in the About page.
- The pages are set to English (lang="en"). Change this if you write in another language.

## Addresses
Each page is a folder with an `index.html`, so its address ends with a slash, such as /about/. Links, the canonical line and the sitemap use that same form.

## Preview
Links start with a slash, so opening a file by double click does not show the design. Your AI previews `site\` on this computer, at computer width and at phone width. VERIFY: what your computer and AI app have available for this. If no preview is possible, you approve the text of each page, and check the look on the live site right after publishing. A real phone can only show the site once it is online.

## Our settings
(Your AI writes the repository link, main address and build settings here in step 2.1.)
