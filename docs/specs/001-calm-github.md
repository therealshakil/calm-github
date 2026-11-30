# Spec — calm-github

**Status:** locked by the person, 2026-11-30 · **Date:** 2026-11-30 · **Tool:** calm-github (full-calm adopter, see `CLAUDE.md`)

GitHub in ink and paper: one user stylesheet that gives github.com calm's look.

## Why

GitHub is where calm itself lives, and it's read most days.
Its default skin is bright, blue-accented and busy with chrome.
A calm skin lets the code and the words carry the page.
Serves Article VI (calm over alarm) and Article XI (made by a hand).

## What it does

- **Happy:** repo pages, files, READMEs, issues and PRs read in calm's faces on calm's paper.
  Chrome (counters, labels, tabs, buttons) fades back to dim ink.
  GitHub stays recognisable; layout and navigation keep their shape.
- **Quiet & empty:** empty states and blank-slate pages just sit on paper; nothing added.
- **When it fails:** GitHub ships new markup often.
  A stale selector or a renamed variable fails safe; that part simply shows GitHub's own look.

## Requirements

- **R1** The skin shall be one CSS file, `calm-github.css`, with no script.
- **R2** The skin shall recolour GitHub mainly by remapping Primer's CSS variables to calm's tokens, using selectors only where a variable doesn't reach.
- **R3** The skin shall use monochrome ink on paper from calm's `tokens.css`.
- **R3a** Links in rendered Markdown and comments shall use the clay accent (scoped exception 1); no other element shall.
- **R3b** State marks (failed checks, closed and merged badges, danger buttons, attention marks) shall use calm's terminal pastels at low saturation (scoped exception 2); none shall render alarm-red.
- **R4** WHEN the OS is set to light or dark, the skin shall follow it, whatever GitHub's own appearance setting says.
- **R4a** Syntax highlighting and diffs shall use calm's terminal pastel palette (identity §1's code-surface exception).
- **R5** Body and UI text shall use Atkinson Hyperlegible, headings in rendered Markdown Yrsa, and code IBM Plex Mono.
- **R5a** Atkinson Hyperlegible and IBM Plex Mono shall be used by name, as installed faces. Yrsa shall be embedded as base64, copied from calm's `calm-fonts.css`.
- **R5b** The hand (Shantell Sans) has no role here (scoped exception 3). GitHub is reading and chrome, and a hand face in the UI would read as stuck on. It passes the hand-made test through the warm paper, the ink and the serif headings.
- **R6** IF a face isn't available, THEN that face alone shall fall back gently to a system face.
- **R7** The skin shall add no motion and honour `prefers-reduced-motion`.
- **R8** Focus outlines shall stay clearly visible in both modes.

## Not this (non-goals)

- No layout changes, hidden features, or decluttering beyond colour, type and weight.
- No other GitHub surfaces (gist, docs.github.com, the mobile app) in the first cut.
- No browser extension; a stylesheet is enough.
- No Stylus support. Firefox's `userContent.css` is the one install path.

## Research

Checked 2026-11-30 against github.com's live headers and stylesheets.

- **Primer's variables.** Colours are set as `--bgColor-*`, `--fgColor-*` and `--borderColor-*` on `[data-color-mode]` selectors on `<html>`. A user sheet's `!important` declarations beat them, so R2 and R4 hold.
- **Fonts.** GitHub's policy is `font-src github.githubassets.com`, which doesn't list embedded (`data:`) fonts. Installed faces used by name never fetch, so R5a uses them for Atkinson and Plex Mono. calm-hackernews embeds Yrsa under a similar policy and works in Firefox; whether it does on GitHub is the first build step.

## How (the plan)

Copy calm-hackernews's shape: an `@-moz-document domain("github.com")` block,
`!important` throughout, installed through Firefox's `userContent.css`.
First a variable map, then a small set of selector patches.
Yrsa's base64 is spliced in once from `calm-fonts.css`; there's no build step.

## Open questions

None left.

Settled 2026-11-30:

- **Embedded Yrsa on GitHub works.** Tested in Firefox through `userContent.css`: README headings rendered in Yrsa, not the Noto Serif fallback, so GitHub's `font-src` doesn't block a user sheet's embedded face. R5a holds.
- **Clay on links** (exception 1), chosen on a mockup.
- **Pastel state marks** (exception 2).
- **No hand** (exception 3).
- **Code and diffs** use calm's terminal pastels.
- **Light or dark** follows the OS only.

## Tasks

To fill in once locked.

## Constitution Check

1. **Serves:** VI (calm over alarm), XI (made by a hand), I (a page you read and leave).
2. **Violates:** none, confirmed against the Articles and Banned patterns; no app Budgets apply. Three scoped departures, all recorded in `CLAUDE.md`: clay on links, pastel state marks, and no hand.
3. **Subtracts:** GitHub's blue accent, alarm-red states, saturated badges and bright chrome; no layout added.
4. **Calm:** no motion, reduced-motion honoured; happy, empty and stale-selector paths specified.
