# links.akivayonatan.com

Link-in-bio page for Rabbi Akiva Yonatan (Instagram @akiva.yonatan).
Repo: https://github.com/akiva-yonatan/links (GitHub account akiva-yonatan).
Hosted on GitHub Pages from the `main` branch; the custom domain is set by `CNAME`
and DNS lives at Cloudflare. Every push to `main` goes live in about a minute.

## How to update links

All content lives in ONE block at the top of `index.html`, between
`LINKS — edit this block` and `end of editable block`:

- `PROFILE` — Hebrew name, tagline, location, notice (banner at the top). The English name is the logo:
  inline SVG in the `<h1>` (source: `img/logo.svg`)
- `SECTIONS` — headed groups of links. Each link: `{ label, note, url, icon, featured }`
  - `note` is the small italic line under the label (optional)
  - `featured: true` makes it the highlighted gold card (use for one link at most)
  - `style: "brand"` is the dark-gold Building Bayit Ne'eman card (the umbrella for all couples' work);
    its `kicker` is the small gold line above the title
  - `sub: true` indents a link under the card above it with a connector line (e.g. Chatan classes)
  - icons: mikdash (Beit Hamikdash), chuppah, home, compass, group, snow, torah, book, flame, wind, heart, shield, rings, hills, mic, play,
    calendar, mail, whatsapp, spotify, instagram, linkedin, link
  - `form: "newsletter"` turns the card into the sign-up form (first name + email); its Mailchimp
    action URL goes in `NEWSLETTER.mailchimp` in the same block. Until that is set, the form says sign-ups open soon.
- `SOCIALS` — the round icon buttons under the name

Do not touch the CSS or rendering script for routine link changes.

## Workflow when asked to change links

0. If there is no local copy: `~/.local/bin/gh repo clone akiva-yonatan/links` (the GitHub CLI
   lives at `~/.local/bin/gh`, already signed in as akiva-yonatan).
1. `git pull`
2. Edit only the editable block in `index.html` (keep valid JS: commas, quotes).
3. Sanity check: `python3 -c "import re;s=open('index.html').read();print('ok' if s.count('{')==s.count('}') else 'brace mismatch')"`
4. Commit with a plain message describing the change (e.g. "Add Pesach class link") and `git push`.
5. Tell the user it will be live at https://links.akivayonatan.com within a minute or two.

The profile photo is embedded in the `<img id="photo">` tag as a base64 data URI
(320px JPEG) so it shows even when the file is opened directly. `img/akiva.jpg`
(640px) is the social-share image. To change the photo, replace both.

Style: earthy and masculine — ink #141210 background, cream #F7F2EA text,
gold #B8901E / #D4AA44 accents, fire #8B3A1A, earth #6B5B47.
Fonts: Cormorant Garamond (headings), EB Garamond (body), Frank Ruhl Libre (Hebrew).

Don't use the `rings` icon for marriage content: two rings suggest a ring exchange, which isn't Orthodox practice. Use `chuppah`.

## Favorite products page

`products.html` ("My favorite products", linked from Start here) lists affiliate picks in accordion
categories. Edit only its `CATEGORIES` block: `{ title, icon, items: [ { label, note, url } ] }`.
Keep the user's full Amazon links (they carry the `tag=akivayonatan-20` affiliate tag) and keep the
"As an Amazon Associate I earn from qualifying purchases." line, which Amazon requires.
Amazon pages can't be fetched from here, so ask the user for product names when a link has only a code.
