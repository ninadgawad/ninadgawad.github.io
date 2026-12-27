# Design system: ninadgawad.com

The site's look, written down so every change keeps the same design. The theme is the evening sky: a deep night navy, soft starlight text and one warm lamp-amber accent.

## Colour palette

| Token | Hex | Use |
|---|---|---|
| `--night` | `#0B1730` | Page background |
| `--dusk` | `#13233F` | Panels, cards, alternate section bands |
| `--starlight` | `#E6ECF5` | Headings and main text |
| `--haze` | `#9FB0CA` | Secondary text: captions, dates, descriptions |
| `--clear` | `#8FB8E8` | Links and focus rings |
| `--amber` | `#F2B880` | The main button only, with `--night` text on it |
| `--rule` | `#24375A` | Thin borders and dividers |

Contrast (WCAG), checked 27 Dec 2026:

| Text colour | on Night navy | on Dusk navy |
|---|---|---|
| Starlight | 15.0 | 13.2 |
| Haze | 8.1 | 7.1 |
| Clear blue | 8.6 | 7.6 |
| Lamp amber | 10.1 | 8.9 |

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
}
body{background:var(--night);color:var(--starlight)}
a{color:var(--clear)}
a:focus-visible,button:focus-visible{outline:3px solid var(--clear);outline-offset:3px}
.btn-primary{background:var(--amber);color:var(--night)}
.btn-secondary{border:1px solid var(--rule);color:var(--starlight)}
```

## Colour rules

- The site is dark in every theme. Do not add a light mode or a theme switch.
- Amber appears once per screen at most: the main call to action. Never use it for text, headings or decoration.
- Use only the tokens above. No gradients, no extra accent colours, no pure black or pure white.
- Alternate sections between `--night` and `--dusk` bands that run full width.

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
- Turn off smooth scrolling and motion under `prefers-reduced-motion`.
- Give the headshot meaningful alt text.
