# Design system: ninadgawad.com

The site's look, written down so every change keeps the same design. The theme is the evening sky: a deep night navy, soft starlight text and one warm lamp-amber accent. It comes in a dark theme (night) and a light theme (day), with a switch in the header.

## Colour palette

The dark theme is the reference. The tokens keep their names in the light theme and change value (see Light theme below).

| Token | Hex | Use |
|---|---|---|
| `--night` | `#0B1730` | Page background |
| `--dusk` | `#13233F` | Panels, cards, alternate section bands |
| `--starlight` | `#E6ECF5` | Headings and main text |
| `--haze` | `#9FB0CA` | Secondary text: captions, dates, descriptions |
| `--clear` | `#8FB8E8` | Links and focus rings |
| `--amber` | `#F2B880` | The main button only, with `--night` text on it |
| `--rule` | `#24375A` | Thin borders and dividers |
| `--midnight` | `#070F22` | The sticky header bar only: darker than the page for depth |

Contrast (WCAG), checked 27 Dec 2026:

| Text colour | on Night navy | on Dusk navy |
|---|---|---|
| Starlight | 15.0 | 13.2 |
| Haze | 8.1 | 7.1 |
| Clear blue | 8.6 | 7.6 |
| Lamp amber | 10.1 | 8.9 |

On the Midnight header, Starlight text is 16.1:1 and Clear blue is 9.3:1.

Night navy text on an amber button is 10.1. Every pair passes WCAG AAA (7.0) for body text.

```css
:root{
  color-scheme:dark;
  --night:#0B1730;
  --dusk:#13233F;
  --starlight:#E6ECF5;
  --haze:#9FB0CA;
  --clear:#8FB8E8;
  --amber:#F2B880;
  --rule:#24375A;
  --midnight:#070F22;
}
body{background:var(--night);color:var(--starlight)}
a{color:var(--clear)}
a:focus-visible,button:focus-visible{outline:3px solid var(--clear);outline-offset:3px}
.btn-primary{background:var(--amber);color:var(--night)}
.btn-secondary{border:1px solid var(--rule);color:var(--starlight)}
```

## Colour rules

- Two themes, dark and light. Without a saved choice the site follows the device setting (`prefers-color-scheme`). The header's sun or moon button switches theme and remembers the choice in `localStorage` under `theme`. The choice is applied by setting `data-theme` on `<html>` in a small script in `<head>`, so the page doesn't flash.
- Amber appears once per screen at most: the main call to action. Never use it for text, headings or decoration.
- Use only the tokens in this file. No gradients and no extra accent colours. Pure white appears only as the light theme's panel and header colour.
- Text on the amber button always uses `--on-amber` (`#0B1730`) in both themes.
- Alternate sections between night and dusk bands that run full width. Bands are slightly see-through so the fluid shows faintly behind them: night bands `rgba(11,23,48,.88)`, dusk bands `rgba(19,35,63,.92)`, the sticky nav is solid `--midnight` (darker than the page, with a 1px `--rule` line and a soft shadow) so it stands out and text never shows through it. The hero band is fully transparent.

## Light theme

| Token | Light value | Use |
|---|---|---|
| `--night` | `#F4F6FA` (Mist) | Page background |
| `--dusk` | `#FFFFFF` (Cloud) | Panels and cards |
| `--starlight` | `#0B1730` | Headings and main text |
| `--haze` | `#3E4B63` | Secondary text |
| `--clear` | `#174A8C` | Links and focus rings |
| `--amber` | `#F2B880` | Main button only, unchanged |
| `--rule` | `#D3DBE7` | Borders and dividers |
| `--midnight` | `#FFFFFF` | Header bar, with a soft shadow |

Band backgrounds: night bands `rgba(244,246,250,.88)` and dusk bands `rgba(233,238,246,.92)`.

Contrast, light theme: main text 15.3 to 17.8, secondary text 7.5 to 8.8, links 7.5 to 8.8 (on mist, alternate band and white). Every pair is at 7:1 or better.

## Fluid animation

A soft evening-sky fluid moves behind the whole page and swirls as people browse.

- What it is: a small stable-fluids simulation (Jos Stam method) on an 80 x 80 grid, drawn into a fixed, full-screen `<canvas id="fluid">` behind the page (`z-index:0`, `pointer-events:none`, `aria-hidden`). The browser upscales it, which keeps it soft and cheap on phones.
- Colour: one dye only, `#8FB8E8`, mixed into the page background. The cap is 22% in the dark theme and 25% in the light theme, so main text over the open hero stays at 9.6:1 (dark) or 14.2:1 (light). Do not raise the caps, and do not add other dye colours (never amber). The animation redraws in the new colours when the theme changes.
- What moves it:
  - Pointer and touch movement push the fluid and leave a trail of dye.
  - Scrolling sends a gentle current up or down from the screen edge.
  - A slow wandering source keeps it alive when nobody is interacting.
- Where it shows: clearly in the transparent hero, and faintly through the other bands. Body text always sits on a band, never straight on the fluid.
- Performance: it pauses when the tab is hidden. Keep the grid at 80 or smaller and the solver at 12 iterations, with no CSS filters or blend modes on the canvas.
- Reduced motion: with `prefers-reduced-motion: reduce`, it runs a fixed number of steps once, draws a still frame and listens to nothing.
- The hero carries one quiet hint in Haze: "Move your pointer, or scroll, to stir the evening sky."

## Typography

| Role | Font | Size | Notes |
|---|---|---|---|
| Headings | Libre Caslon Text 400 | h1 38 to 54px, h2 28 to 38px, h3 20px | line-height 1.1, Starlight |
| Body | Inter 400 | 17px | line-height 1.6, max 66 characters a line |
| Labels and meta | Inter 500 | 14 to 15px | Haze, sentence case |

Load both from Google Fonts with fallbacks: `Georgia, serif` for headings, `system-ui, sans-serif` for body. Nothing below 13px. Sentence case everywhere, with no all-caps labels.

## Layout

- Content width up to 1080px, with side gutters of at least 16px (`max(5vw,16px)`).
- Section padding: `clamp(40px, 6vw, 80px)` top and bottom.
- Two-column sections use a 1:2 grid (heading left, content right) and stack below 820px.
- Cards: `--dusk` background on `--night` bands (or `--night` on `--dusk` bands), a 1px `--rule` border, 10px radius, 24px padding.
- Project cards sit in a 2-column grid (1 column below 700px), so there are no gaps. "What I do" areas are full-width rows: title left, description and tags right.
- On phones the nav keeps all links in one sideways-scrolling row; never hide them.
- Include a "Skip to content" link and the NG monogram favicon.
- Contact is a 2x2 grid of icon tiles (one column below 560px): LinkedIn, GitHub, Blog and X (@ninadgawad). Email is left out for now. Each tile is a whole-card link with a round outlined line icon in `--clear`, the name, the handle in `--haze` and an arrow. Icons are simple line icons in the site's tokens, never brand colours. The location sits under the grid as a small line with a pin icon.
- Skill tags are pills: 1px `--rule` border, 999px radius, Haze text.
- The page must work at 360px wide with no sideways scroll.

## Content rules

- Profile only. No employer names in body copy, and no employer projects, metrics, clients, systems or vendors.
- No views on markets, products, rates or regulation.
- Not a resume: no job-by-job history or education list. Sections are About, What I do, Personal projects, Blog, Things I like and Contact.
- The footer always reads: "Views are my own and do not represent my employer."
- Write in the first person, plainly, with short sentences.

## Accessibility

- Keep every text pair at 7:1 or higher. Recheck if you add a colour.
- Give every link and button a visible focus ring in `--clear`.
- Turn off smooth scrolling and the fluid's motion under `prefers-reduced-motion` (see Fluid animation).
- Give the headshot meaningful alt text.
