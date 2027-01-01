# Guide for AI assistants editing this website

Site: https://phamlamduyanh.com (GitHub Pages, repo anhpldresearch/anhpldresearch.github.io).
The owner is not an engineer and edits everything through the admin page at /admin/.
Follow these rules so the admin page keeps working.

## How the site is built

- `content.json` holds ALL content: profile, sections, publications, news, Notebook post list,
  interface strings (`ui`), design choices (`site.design`) and on/off switches (`show`, `hidden`).
- Bilingual text is stored as `{"en": "...", "vi": "..."}`. The site shows English by default;
  Vietnamese is used only when `site.vietnameseReady` is true and the visitor picks "Tiếng Việt".
  An empty `vi` falls back to `en`. Plain strings (emails, links, dates, file paths) are shared.
- `index.html` holds the design (CSS) and the code that reads `content.json`:
  `localize()` picks the language, `toProfile()` maps the JSON, `renderSite()` draws the page.
- `admin/index.html` builds its forms automatically from the shape of `content.json`
  (bilingual objects become side-by-side English | Tiếng Việt fields). It commits to GitHub
  with the owner's token. Add a Vietnamese label for any new key in `LABELS` / `PATH_LABELS`.
- Notebook posts: metadata lives in `content.json > notebook.items`; the article body lives in
  `notebook/_src/<id>.json` as `{"en": html, "vi": html}`. When a post is published, the admin
  generates `notebook/<slug>/index.html`: a copy of index.html with `<base href="/">`,
  post-specific <title>/meta/Open Graph/JSON-LD, the article as static HTML for Google,
  and `window.__NB_POST` so the page opens straight on the article.
- On every save the admin also rewrites, in index.html, the text between `<!--SEO:START-->` and
  `<!--SEO:END-->` (static summary for search engines) and between `<!--LD:START-->` and
  `<!--LD:END-->` (Person JSON-LD), plus `sitemap.xml` and `feed.xml`.
- Images: `news/`, `images/`, `images/notebook/`, `images/logos/`; PDFs: `papers/`. The default portrait
  is embedded as base64 near the end of index.html (PHOTO_EMBED); it is used only while `about.summary.photo` is empty.
- Logos: every entry in `about.education/experience/activities.items` has its own `logo` (image path),
  `logoFit` ("contain" = white box for wide logos, "cover" = fill for square logos) and `mono` (initials shown
  when there is no logo). An entry without a logo borrows the logo of another entry with the same `org`.
  The old top-level `logos` list and LOGO_EMBED were removed (Nov 2026); `logoBox()` still reads `logos` if present.
- Share image: `site.shareImage` (empty = `og-image.png`) and `site.shareImageAlt`. On save the admin writes them
  into og:image / twitter:image / og:image:alt and the Person JSON-LD `image`; Notebook posts without a cover use it too.
  The admin crops uploads to 1200×630.
- Image crop tool (admin): every image upload (all image fields + inline Notebook images) first opens a crop dialog
  (`cropImage(file, cropOpts(path, key))` in admin/index.html): drag to move, wheel/pinch/slider to zoom, rotate 90°,
  ratio presets. Defaults: photo 4:5, Notebook cover 16:9, share image locked 1200×630, logos and
  inline images keep the original ratio. SVG and GIF skip the dialog. "Dùng nguyên ảnh" keeps the image uncropped.


## Rules

1. Never hard-code content into `index.html`; read it from `content.json`.
2. Keep these intact in `index.html`: the `<!--SEO:START/END-->` and `<!--LD:START/END-->` markers,
   the `<meta charset="utf-8">` line, the canonical/og/twitter meta tags, `localize()`,
   `toProfile()`, `renderSite()`, `renderPost()` and the loader script (including `?preview`).
3. Changing the design only touches `index.html`. Afterwards the owner opens Admin › Notebook ›
   "Cập nhật lại trang của tất cả bài" and saves, so published post pages get the new design.
4. Adding a section or field: add it to `content.json` (sections get `"show": true` and a bilingual
   `"label"`; lists use `"items"`; entries may have `"hidden": false`), render it in `index.html`,
   and optionally add Vietnamese labels in `admin/index.html`.
5. Fonts must support Vietnamese (check the font's "vietnamese" subset on Google Fonts).
6. Keep `content.json` valid UTF-8 JSON with 2-space indent.
7. Keep the comment block at the top of `index.html` that points to this guide.

## Admin layout (Dec 2026)
- Sidebar: groups with sub-pages (About) are collapsed by default; when collapsed only the open sub-page is shown. State in localStorage `adm-menu-open`.
- Section pages with a main list (`items` arrays whose objects have 4+ keys, and `publications.groups`) are split into
  zone 1 "Cài đặt chung của mục" (collapsible: show/hide, titles, other settings) and zone 2 "Từng dòng / tin / bài báo"
  as list (left) + edit pane (right). Selection reuses `openItems`; `mdList()` / `mdPane()` render it. Phone: pane is full-screen.
- Rarely used keys (`ADV_KEYS`: logoFit, mono, fit) sit under "Tùy chọn khác" in the edit pane.
- Language switch (English | Tiếng Việt | Song song) controls how EN/VI pairs are shown everywhere; stored in localStorage `adm-lang`.
  Enter in a bullet/list textarea adds a new row; Shift+Enter makes a line break.
- Bullet lists named `points` (About › Education/Experience/Activities) are edited in ONE textarea per language
  (`bulletBox()`): one line = one bullet, line N in English pairs with line N in Vietnamese. Storage is unchanged
  (`points: [{en, vi}, …]`). Leading "-", "•", "*" are stripped; `migrate()` splits any old multi-line entry into
  separate bullets on load. index.html also splits points on line breaks when rendering, as a safety net.
- Notebook writer (`#nb:<id>`) is a full-screen overlay (`html.nb-full`): title, subtitle, body; floating format bar on selection,
  "+" inserter on empty lines, "Thiết lập" drawer with status, date, slug, tags, cover, SEO and Google preview.
- Publications: each item has `role` ({en, vi}, the owner's role in the paper) and `showRole` (bool). When `showRole` is true and
  `role` is not empty, the Publications page shows one line "My role: …" under the authors (label from `ui.myRole`).
  The admin's `migrate()` adds missing `role`/`showRole`/`ui.myRole` on load, so older content.json files keep working.

## Research interests + Education (Dec 2026)
- On the About page both sections sit in one `.sec-group` block (Research interests first): one scroll stop, and both sub-menu
  links light up while the block is in view. They stay separate sections in `content.json`, the admin and the sub-menu.
- Research interests has no doodle: it is not in the admin's `DOODLE_OPTIONS`, and index.html skips doodles inside `.sec-group`.
  `DOODLES.interests` is still used as a default Notebook cover, so do not delete it.
- The admin sidebar follows the key order in `content.json > about`; keep it the same as the page order.

## News image framing (Jan 2027)
- News images are NOT cropped on upload. `frameField()` in the admin shows the real desktop and phone frames side by side, with
  drag, zoom slider and quick buttons. Stored as strings next to `image`: `imgPos` ("x% y%"), `imgZoom`
  ("0" = whole image visible, "1" = fills the frame, up to "3"), `imgRatio` (natural width / height).
- `newsImg()` in index.html renders them with the `.tl-fit` CSS formula. The admin's `.fv-box img` uses the SAME formula:
  change both together, and keep `.fv-box.d` / `.fv-box.m` equal to the real frame sizes.
- No `imgRatio` = image not framed yet: shown filling the frame, as before.
- The crop dialog (all other images) was lost in an upload on 29 Nov 2026 and restored in Jan 2027. Always start edits from the
  latest files in the repo, and check that `cropImage(` and `frameField(` still exist in admin/index.html before delivering.
- Desktop news card: the image fills the card height. On "Read more", `setupMore()` adds `.open` and keeps the image at its
  collapsed size (`--iw`, `--fh`) as a left float, so longer text continues under it and there is never an empty strip.

## News labels and list (Jan 2027)
- Labels: Mentoring, Volunteer, Academic (`news.labels`). An item stores the English label name in `type`. Every tab shows ALL of its items,
  newest month first; there is no "Show all" cut-off (`news.shownFirst` was removed). A label with no visible item gets no tab.
- Admin: `newsLabelField()` shows one-tap label chips, adds a label in place, and renaming a label also updates the items using it.
- Space around a zoomed-out news image is light sage (45% accent + white) in both `.tl-fit` (site) and `.fv-box` (admin); keep them the same.
