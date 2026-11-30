# calm-github

GitHub in ink and paper.
A calm skin for [github.com](https://github.com), one stylesheet, no script.

Part of the [calm suite](https://github.com/therealshakil/calm).

## What it does

The page sits on warm paper in near-black ink, or bone ink on soft black at night.
It follows your OS, whatever GitHub's own appearance setting says.
READMEs take Yrsa headings, and their links carry calm's one clay accent.
Code and diffs keep soft pastels, and so do the open, closed and merged marks; nothing turns alarm-red.
Labels, counters and chrome fade back so the words carry the page.

GitHub stays recognisable.
Layout and navigation are untouched; only colour, type and weight change.

## Install (Firefox)

Firefox reads site styles from `userContent.css` in your profile's `chrome` folder.
It only follows an `@import` to a file inside that folder, so put the sheet there.

1. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Copy or link [`calm-github.css`](./calm-github.css) into `<your-profile>/chrome/`.
3. In `<your-profile>/chrome/userContent.css`, add `@import url("calm-github.css");` above every other rule.
4. Restart Firefox.

Your profile folder is listed in `about:profiles`.

## Fonts

Yrsa is embedded in the sheet.
Atkinson Hyperlegible and IBM Plex Mono are used by name, so install them for the full look.
Without them it falls back gently to your system faces.

## Notes

Variable names were checked against github.com on 30 Nov 2026.
GitHub changes often; a stale name fails safe and that part just shows GitHub's own look.
The spec is [`docs/specs/001-calm-github.md`](./docs/specs/001-calm-github.md).

## Licence

MIT, see [`LICENSE`](./LICENSE).
Yrsa is under the SIL Open Font License, embedded via [Fontsource](https://fontsource.org).
