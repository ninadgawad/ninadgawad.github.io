# ninadgawad.com

Personal profile website for Ninad Gawad, served by GitHub Pages from this repository (`main` branch, root) at https://ninadgawad.com.

## Always follow the design system

Read `DESIGN.md` before any change to the site, and build every page with it:

- Use only the colour tokens in DESIGN.md (evening-sky navy palette, dark and light themes). No other colours. Every change must work in both themes.
- Use the typography and layout rules there.
- Follow the content rules: profile only, nothing about any employer's work or finance, not a resume, and keep the "Views are my own and do not represent my employer." footer.

If a request conflicts with DESIGN.md, point out the conflict and ask before going against it. When the design itself changes, update DESIGN.md in the same change.

## Site structure

- `index.html`: the whole site in one self-contained file (inline CSS and JS, Google Fonts only).
- `CNAME`: keeps the custom domain `ninadgawad.com`. Do not remove it.
- `_config.yml`: stops GitHub Pages from publishing these markdown notes.

## Before pushing

- Check that the page has no sideways scroll at 360px wide.
- Check both themes, and that the theme switch still works.
- Check that no placeholder text is left on the live page.
- Keep changes in plain HTML and CSS. No build step and no framework.
