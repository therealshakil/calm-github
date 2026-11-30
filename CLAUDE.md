# Working calm — calm-github

calm-github opts in to full calm (calm's Constitution, Amendment 7): it takes calm as law and does
not restate the rules.

Scoped exceptions, chosen by the person on 2026-11-30. Here only; they don't generalise.

1. Links in rendered Markdown and comments carry the clay accent (chosen on a mockup).
2. State marks (failed checks, closed and merged badges, danger buttons) use calm's terminal pastels at low saturation, never alarm-red.
3. The hand (Shantell Sans) has no role; GitHub is reading and chrome, where a hand face would read as stuck on.

Code and diffs use calm's terminal pastels, under identity §1's existing code-surface exception.

## Governing law lives elsewhere

- **github.com/therealshakil/calm** — the source of calm:
  - CONSTITUTION.md — the Articles and banned patterns. Supreme.
  - docs/identity.md — the look: monochrome ink on paper, one clay accent, the locked faces, almost no motion.
  - docs/calm-language.md — the voice.
  - CLAUDE.md — how to be while you build.

When a choice here conflicts with the calm Constitution, the choice loses, except for the exception above.

## How we work here

- Build Gate (Amendment 2): two-way (proceed, report) vs one-way (spec first; the person locks).
- Mechanics: absolute paths and tool dir-flags (git -C), never cd; one operation per command; no command
  substitution, shell variables, or chained commands; push after every commit.

## This project

One stylesheet, `calm-github.css`, skinning github.com.
Spec: `docs/specs/001-calm-github.md`.
Every declaration is `!important`, because a user sheet otherwise loses to GitHub's own CSS.
Yrsa is embedded as base64 copied from calm's `calm-fonts.css`; don't hand-edit it.
