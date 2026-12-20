# Diplomatic Real Estate and Property Management Services: website

This repository is the website at https://diplomaticrepmservices.com (www. redirects there). GitHub Pages publishes it: every change saved
(committed) to the `main` branch is live within a minute or two. There is no build step and no server to look after.

## How to make a change
- **With Claude:** open this repository in Claude (claude.ai with GitHub, or Claude Code) and ask in plain words, for example
  "change the phone number on every page" or "add a new rental to Available Rentals". Claude follows `CLAUDE.md`.
- **By hand:** click a file on GitHub, the pencil icon, edit, then "Commit changes".
- Wait two minutes, then reload the site. To undo a change, revert that commit.

## What is where
| Page | File |
|---|---|
| Home | `index.html` |
| About Us | `about-us/index.html` |
| Services | `services/index.html` |
| Tenants | `tenants/index.html` |
| Owners | `clients/index.html` |
| Available Rentals | `available-rentals/index.html` |
| Top 10 Reasons | `10-reasons/index.html` |
| Page not found | `404.html` |
| Look (colors, fonts, layout) | `style.css` |
| Pictures and logo | `img/` |

`CNAME` holds the site's address and `.nojekyll` tells GitHub to publish the files as they are: leave both alone.

## History
Rebuilt in December 2026 from the Internet Archive's copy of the old WordPress site (same text, pictures and page addresses).
The two older domains, dpmgtgroup.com and diplomaticproperty.com, forward to this site from their own small repositories.
