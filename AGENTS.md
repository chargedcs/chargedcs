# Profile repository instructions

- Keep `README.md` (Canadian English, `en-CA`) and `README.fr-CA.md` (Canadian French, `fr-CA`) in sync. When editing either, make the equivalent update in the other as part of the same change, including switcher links, badges, dynamic SVG/card URLs and `locale` params, headings, copy, and `alt` text.
- Preserve proper nouns, handles, repo URLs, model codenames, host names (`surge`, `volt`), and artist names verbatim across both READMEs.
- Follow `fr-CA` typography in `README.fr-CA.md` (space before `:`, no space before `;`, `?`, or `!`, typographic apostrophe `’`).
- The default branch is `master`.
- Before committing, confirm relative links and local assets exist (`assets/openai.svg`, `UNLICENSE`, `README.md`, `README.fr-CA.md`), check any changed dynamic image URLs return HTTP `200` with `<svg>` content, and review `git diff`.
- Keep original work in the public domain under `UNLICENSE`.
