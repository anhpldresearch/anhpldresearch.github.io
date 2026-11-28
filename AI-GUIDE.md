# Guide for AI assistants editing this website

Site: https://phamlamduyanh.com (GitHub Pages, repo anhpldresearch/anhpldresearch.github.io).
The owner is not an engineer and edits content through the admin page at /admin/.
Please follow these rules so the admin page keeps working.

## How the site is built

- `content.json` holds ALL text content: names, bio, contacts, education, experience,
  skills, activities, publications, news, logos, section titles and on/off switches.
- `index.html` holds the design (CSS) and the code that reads `content.json`
  (function `toProfile()` maps the JSON, function `renderSite()` draws the page).
- `admin/index.html` is the admin page. It reads `content.json` and builds its forms
  automatically from the structure of the JSON. It saves back to GitHub with the
  owner's token.
- Images: `news/` (news photos), `images/` (photo, logos), `papers/` (PDFs).
  The portrait and the original logos are also embedded as base64 near the end of
  `index.html` (PHOTO_EMBED, LOGO_EMBED) and are used when the JSON field is empty.

## Rules

1. Never hard-code content (names, bio, news, papers…) into `index.html`.
   Read it from `content.json`.
2. Changing the design (colors, fonts, layout) only touches `index.html`.
   Keep `toProfile()`, `renderSite()` and the loader script at the end of the file
   working, including the `?preview` mode used by the admin preview.
3. Adding a new section or field:
   - add it to `content.json` in the matching place. A section is an object with
     `"show": true` and `"label": "Title"`; lists of entries go in `"items": [...]`;
     each list entry may have `"hidden": false`;
   - render it in `index.html` (respect `show` and `hidden`);
   - optionally add a Vietnamese label for the new key in `LABELS` (and a hint in
     `HELP`) inside `admin/index.html`. Without it the admin still shows the field,
     using the raw key name.
4. Keep `content.json` valid JSON (UTF-8, 2-space indent). Do not rename existing keys
   unless you also update `toProfile()` in `index.html`.
5. Keep the comment block at the top of `index.html` that points to this guide.
