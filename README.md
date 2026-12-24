# retric.ai

Source for [retric.ai](https://retric.ai): a static site with no build step (plain HTML, CSS and SVG, with a little optional JavaScript),
deployed to GitHub Pages by `.github/workflows/pages.yml` on every push to `main`.

## Local preview

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## One-time setup

1. **Repository settings → Pages → Build and deployment → Source:** select **GitHub Actions**.
2. **Organization settings → Pages → Verified domains:** add `retric.ai` and create the TXT
   record GitHub shows you (`_github-pages-challenge-retric-ai.retric.ai`). This stops other accounts from claiming the domain.
3. **DNS at your registrar**:

   | Type  | Host  | Value |
   |-------|-------|-------|
   | A     | `@`   | `185.199.108.153` |
   | A     | `@`   | `185.199.109.153` |
   | A     | `@`   | `185.199.110.153` |
   | A     | `@`   | `185.199.111.153` |
   | AAAA  | `@`   | `2606:50c0:8000::153` |
   | AAAA  | `@`   | `2606:50c0:8001::153` |
   | AAAA  | `@`   | `2606:50c0:8002::153` |
   | AAAA  | `@`   | `2606:50c0:8003::153` |
   | CNAME | `www` | `retric-ai.github.io` |

   Many `.ai` registrars support ALIAS/ANAME records at the apex; the A/AAAA records above work everywhere.
4. **Repository settings → Pages → Custom domain:** enter `retric.ai` (the `CNAME` file in this repo
   also holds it), wait for the DNS check, then tick **Enforce HTTPS**.

## Structure

```text
index.html                  single-page site
404.html                    not-found page
assets/design/              the design base: four token files and phosphor.css, written by `devops design export` (do not edit)
assets/site.css             the parts that the design base does not give; each color, font and time is a design variable
assets/favicon.svg          logo mark
assets/og-image.png         link preview image, 1200x630
.github/workflows/pages.yml GitHub Pages deployment
.nojekyll                   stops a Jekyll build if Pages publishes from a branch (the Actions deploy has no Jekyll step)
CNAME                       custom domain for GitHub Pages
robots.txt                  crawler rules
sitemap.xml                 sitemap
```

## Design

The look is the phosphor concept: a terminal session. The light theme is a paper teletype printout with
green-bar bands and tractor-feed holes. The dark theme is a phosphor CRT with scan lines and a soft glow.
The theme follows `prefers-color-scheme`.

The menu bar shows a hot key in brackets for each entry. The hero shows a modem line, a shell prompt and line
art of a cluster that draws one time. The section labels are shell commands and a man-page header. Each service
is a numbered card. The steps are in a printout panel. The contact section has a modem with LEDs. The footer
has 88x31 buttons. The 404 page dials the missing path and gets `NO CARRIER`.

The faces are Source Sans 3, Source Serif 4 and Source Code Pro (SIL OFL) from Google Fonts, with the fallback
stacks of the design variables.

### Where the CSS comes from

The design base is in [dan-petty/devops-cli](https://github.com/dan-petty/devops-cli). Its command writes the
five files of `assets/design/`:

```bash
devops design export --out assets/design
```

The four `tokens-*.css` files give the design variables. `phosphor.css` gives the `phosphor-` components: menu,
section rule, man-page header, screen panel, card, link card, steps, facts, button, 88x31 button, 404 panel and
hero. Each page links the five files in this order: `tokens-base.css`, `tokens-light.css`, `tokens-dark.css`,
`tokens-dark-explicit.css`, `phosphor.css`. Then it links `assets/site.css`.

Do not edit the files of `assets/design/`. This command finds a file that differs from the design base:

```bash
devops design export --check --out assets/design
```

The files of `assets/design/` are the export of devops-cli at commit `b29df26ee`.

`assets/site.css` holds only the parts that the design base does not give: the page base, the grids, the
drawing of the logo mark, the dash pattern and the motion of the line art, and the modem.
Each color, font and time is a design variable, and it has no literal color. Four values are literal, because
the design has no variable for them: the width (`18ch`) and the fluid size (`5vw`) of the hero heading, the
dash pattern of a link in the line art, and the opacity of an idle modem LED.

The design base gives these parts of the concept, and the pages use its classes: the icon in a card head
(`phosphor-card__head`, `phosphor-card__icon`), the centered section rule (`phosphor-rule--center`), the slot
of the logo mark and the accent color on `.ai` (`phosphor-menu__logo`, `phosphor-menu__accent`), the total in
the step counter (`phosphor-steps--total`, with `--phosphor-steps-total` on the list), the widths of the 88x31
button, the padding of the 404 panel, and the colors and fills of the line art (`phosphor-hero__grid`,
`__muted`, `__accent`, `__face`, `__dot`, `__led`). The `art-` classes that stay in the line art are for its
motion and for the dash pattern of a link.

Five rules change a rule of the design base: the padding of `.hero` replaces the padding of `.phosphor-hero`,
`.buttons li` is a flex box so that an 88x31 button has no line gap below it, a pod of the line art draws in
half the time of the other strokes, the hero heading grows with the page width (the design base gives one
step at 75rem), and the panel of the line art (`.hero-art`) has `space.4` above and below its drawing where a
screen panel of the design base has `space.6`.

### Script and motion

The page is complete with JavaScript off. The script on the main page adds the year and lights the modem LEDs
when the modem comes into view. The script on the 404 page adds the requested path to the dial line. The
animations run one time, stop in less than 5 seconds, and do not run under `prefers-reduced-motion: reduce`.
Body text does not move.

### Link preview image

`assets/og-image.png` is the image that a chat or a social network shows for a link to the site. It is a picture of
1200x630 pixels in the dark theme. It shows the logo mark, the name, one line of text and the line art of the hero.
The `og:image` tags in `index.html` give its full address, its size and its text alternative.

The Pages workflow adds no commit mark to this address. When the picture changes, give the file a new name and
change `og:image`, because sites and the CDN keep the old picture.

### When a design token changes

1. Run `devops design export --out assets/design` with the new devops-cli version. Commit the changed files,
   and write the devops-cli commit in the section "Where the CSS comes from".
2. Update the copies of token values that cannot read CSS variables: `assets/favicon.svg` (color.accent and
   color.bg) and the `theme-color` meta tags in `index.html` and `404.html` (color.bg).

### Asset addresses on the deployed site

The CDN tells a browser to keep a file of `assets/` for 4 hours. So that a browser loads the assets of a deploy
with the page of that deploy, the Pages workflow adds the commit to each asset address of each HTML page of the
root (`assets/site.css` becomes `assets/site.css?v=<commit>`, with the first 12 characters of the commit). The
workflow fails when an asset link has no such mark. The files in the repository keep the plain addresses, and
the local preview needs no step.

The step reads only an `href` or `src` attribute in double quotes that starts with `assets/` or `/assets/`.
Write each asset link in that form. Do not write a query string or a fragment on an asset link by hand: the
workflow fails on such a link.
