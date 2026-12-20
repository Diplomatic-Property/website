# CLAUDE.md: guidance for editing this website

Plain static website (HTML + one CSS file), published by GitHub Pages from `main`. The owner is not a programmer:
explain changes in plain words and keep the site simple.

## Rules
- Keep it plain HTML and CSS. Do not add JavaScript, frameworks, build tools, package managers, trackers, analytics,
  web fonts or anything loaded from another website. Do not add forms: contact is by phone and email links.
- Every page repeats the same header (logo + navigation) and footer. When you change one of them, change it on ALL pages
  (`index.html`, `*/index.html`, `404.html`) so they stay identical. A new page needs a link in the navigation of every page.
- Keep page addresses as they are (folder + `index.html`, links like `/services/`): other sites and search engines link to them.
- Images go in `img/`, as small files (under about 300 KB; resize photos first), with a meaningful `alt` text.
- Colors: logo red `#9b0a0f` and blue `#1428c8` (see `style.css`). Reuse the existing CSS classes before adding new ones.
- Never touch `CNAME` or `.nojekyll`.
- Tenant and owner logins and rental applications live on the property-management portal (links already in the pages);
  do not try to build logins or payments into this site.
- Never put passwords, tenant details or other private information into this repository: it is public.

## Before you commit
- Open the changed pages locally (`python3 -m http.server` in this folder, then http://localhost:8000) and check every
  link you touched.
- Describe the change in the commit message in plain words.
