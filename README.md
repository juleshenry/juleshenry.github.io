# juleshenry.github.io

Source for [juleshenry.github.io](https://juleshenry.github.io): Julian Henry's writing and projects. Plain Jekyll, built by GitHub Pages from `main`, no plugins.

## Run it locally

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`. To check a build without touching the repo, point it at a scratch directory: `bundle exec jekyll build -d /tmp/site`.

## Layout

| Path | What it is |
|---|---|
| `_posts/` | Every post. Stubs with `redirect_to:` forward to wherever the post moved and are hidden from the index. |
| `_layouts/default.html`, `_layouts/post.html` | Page shell (top bar, author sidebar, footer) and post template (contents sidebar, or a drawer behind the [>] button on narrower screens; derivation boxes; citation). |
| `_includes/sidebar.html` | The author box on every page; name, role, bio, location and school come from `_config.yml`. |
| `_layouts/series.html`, `blog/series/` | One landing page per series: blurb, prerequisites, volumes with their descriptions and reading times. |
| `_includes/series-cards.html` | One card per series (figure, blurb, every volume) on the home page. |
| `_includes/post-list.html` | Cards for the posts that are not part of a series (home page). |
| `_includes/series-info.html` | Splits a post title into series, volume and chapter. |
| `_includes/*-kit.html` | Shared styles and helpers for the interactive figures in each series. |
| `_data/series.yml` | Topic, one-line blurb and card figure per series. |
| `stylesheets/site.css` | The whole theme, starting with the `@font-face` rules. |
| `fonts/` | JetBrains Mono for code, self-hosted (SIL OFL, see `fonts/OFL.txt`). Everything else uses the system sans-serif. |
| `images/home/`, `images/projects/` | Series card figures; Projects card thumbnails (also used as post thumbnails). |
| `selected-works.html` | The Projects page. Generated; do not edit by hand. |
| `images/social/` | One 1200×630 share card per post, named after the post file. Generated. |
| `sitemap.xml`, `robots.txt` | Every page and post except redirect stubs, for search engines. |
| `llms.txt` | Plain-text index of every series, volume and post with descriptions, for language models. |
| `scripts/` | The Projects generator, the share-card generator, and the figure scripts for individual posts. |

## Writing a post

`scripts/make_post.sh "Title of the post"` creates the file with today's date. Front matter:

```yaml
---
layout: post
title: "Title of the post"
date: 2026-10-09
description: "One sentence. Shown on its home page card and used as the meta description."
mathjax: true   # only if the post has math
kind: project   # posts outside a series: project, study, explainer, essay or thesis (the badge)
thumbnail: "/images/projects/name.webp"   # optional: the image on its home page card
---
```

The URL comes from `date:` in the front matter, not from the filename.

### Share cards

Each post gets its own card for link previews: the series and volume (or the date), the title, and for a series the row of numeral pills. The site's own card, `images/social-card.png`, is made from `author`, `tagline` and `bio` in `_config.yml`. Once a post's title is final, run

```bash
node scripts/make_social_cards.mjs        # cards for posts that have none yet
node scripts/make_social_cards.mjs --all  # every card, after a title or series changes
```

It needs Playwright (`npm i -g playwright`) and Google Chrome. It also deletes cards for posts that are gone. A post without a card falls back to `images/social-card.png`.

### Series

A post joins a series through its title alone:

```yaml
title: "Sphere Eversion, Vol. III: Manifolds and Immersions"
```

Everything before `, Vol.` is the series name, the Roman numeral is the volume, and the rest is the chapter title. A leading `Back-of-the-Envelope:` is dropped for display. From that the site builds the series card on the home page, the kicker above the post title, and the previous/next links at the bottom of each volume. To give a new series a topic, blurb and optional `prereqs`, add an entry to `_data/series.yml` with the same name. To give it a landing page, add `blog/series/<slug>.html`:

```yaml
---
layout: series
title: "Sphere Eversion"          # the series name, exactly as in the post titles
permalink: /blog/series/sphere-eversion
---
```

Each volume's `description:` is listed under its title on that page, so give every volume one.

Volumes still open with a hand-written switcher line, which the stylesheet turns into the row of numeral tiles:

```markdown
*Sphere Eversion:* [I](/blog/…) · [II](/blog/…) · **III**
```

Do not add a "Next" link or a volume list at the end of a volume. The post template adds the previous/next links.

### Headings and math

- Start sections at `#`. It renders as `<h2>`, because the post title is the page's only `<h1>`. Posts that start at `##` are styled to look the same.
- Inline math is `$…$` and is read as Markdown before MathJax sees it, so a few sequences need a safe spelling: `\lbrace`/`\rbrace` for set braces, `\lvert`/`\rvert` for bars, `^{\ast}` for a star, `\cr` for a row break. Display math is `$$…$$` with a blank line on each side.
- Mermaid and Three.js load only on pages that use them (a ```` ```mermaid ```` block, or a figure that references `THREE`).

### Contents panel

The post template lists every `#`, `##` and `###` heading (indented by level) and every diagram, so a reader can jump straight to a figure. Keep sections short enough to find things in: if a stretch between headings runs past about two phone screens, give it a subheading at the next level down.

A diagram is any widget (`.mviz`, `.cs-stage`, `.pv`, `.gv`, `.vx-fig`), Mermaid block, `<figure>`, SVG at the top level of the post, or image on a line of its own. The list names it by, in order: its `data-toc` attribute, `aria-label`, `aria-labelledby` text, image alt text, or widget title. Give it a short `data-toc` when that would be missing or long:

````markdown
<div class="cs-stage" id="ev-belt" data-toc="The belt trick">…</div>

![A long alt text for screen readers](/blog/assets/fig.png){: data-toc="Short name"}

```mermaid
graph TD
  A --> B
```
{: data-toc="Pipeline"}
````

`data-toc=""` keeps a figure out of the list.

### Derivations

Put a proof or a long calculation in a box that starts closed, so the post reads at the level of its claims and a reader opens only the steps they want. State the result outside the box; put the argument inside:

```markdown
<div class="ev-def"><strong>Theorem.</strong> $\pi_k(S^n)=0$ for $k&lt;n$.</div>

<details class="derivation" markdown="1">
<summary>Proof: chop the cube, then miss a point</summary>

Ordinary Markdown and math, as many paragraphs and display equations as needed. $\square$

</details>
```

- `markdown="1"` and the blank lines around the body are required, or the inside is not read as Markdown.
- The summary is one line saying what is derived: `Proof: …`, `Derivation: …`, `Sketch: …`, `Why …`. It is plain HTML, so keep math in it to Unicode (τ, ⇒) or simple `$…$`.
- Leave out the old `*Proof.*` lead-in; the summary replaces it.
- When a post has at least one box, the contents panel gets a "Show derivations (n)" switch that opens or closes them all. A link to an anchor inside a box opens it, and printing opens every box.

## Projects page

`scripts/update_selected_works_stats.py` rebuilds `selected-works.html` from the public GitHub repos, and a workflow runs it daily. Three files beside it control the result:

- `selected_works_sites.txt`: live sites that are not repos, listed first (`name | URL | Description`).
- `selected_works_blacklist.txt`: repos to leave out.
- `selected_works_categories.txt`: which section each repo goes in, and optionally the post that writes it up, a description for the card, a language label, and a thumbnail (`repo-name | /blog/… | Description | Language | /images/projects/name.webp`).

Without a description there, the card shows the repo's description from GitHub; without a language label, the language GitHub detected. Thumbnails are 320×240 WebP, shown at 160×120.

## Analytics

Cloudflare Web Analytics (cookie-free). Put the site token in `cf_web_analytics_token` in `_config.yml`; the beacon then loads on GitHub Pages builds only, never in local `jekyll serve`.
