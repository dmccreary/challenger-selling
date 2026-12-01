# AI Agent Instructions — Challenger Selling

Welcome, Agent. You have been asked to generate, edit, or validate content for
the **Challenger Selling** intelligent textbook.

This file is the entry point for *every* coding agent working in this repo.
`CLAUDE.md` contains only `@AGENTS.md`, so Claude Code, Codex, Cursor, and any
other agent that looks for `AGENTS.md` all read the same instructions. Keep the
rules here — never fork them into `CLAUDE.md`.

These rules ride **on top of** the author's global agent rules
(`~/.claude/CLAUDE.md` for Claude Code). Where the two disagree, the global
rules win.

## Read this before generating content

Before you write or edit any student-facing markdown — chapters, quizzes, FAQ
entries, glossary prose, lesson plans — you **MUST** read and follow:

```
CONTENT-GENERATION-GUIDE.md
```

It defines the concept-depth and word-count targets, the anti-padding and
writing-style rules, the MicroSim expectations, and the Markdown formatting
rules for this book. Content that ignores it produces broken layouts and an
inconsistent student experience.

## Project facts

|| |
|---|---|
| Book title | Challenger Selling |
| Published site | https://dmccreary.github.io/challenger-selling/ |
| Repository | https://github.com/dmccreary/challenger-selling |
| Site generator | MkDocs Material |

Where things live:

```
mkdocs.yml                  site config and nav (the single source of nav truth)
CONTENT-GENERATION-GUIDE.md content rules — read before generating
overrides/main.html         og:/twitter: meta-tag theme override (replaces
                             the old plugins/social_override.py hook — works
                             on both MkDocs and Zensical)
hooks/mkdocs_serve_warning.py  MkDocs-only guard: warns on `mkdocs serve`
                             (Zensical never loads it)
docs/chapters/              chapter content, one directory per chapter
docs/learning-graph/        concept list, taxonomy, dependency graph, metrics
docs/sims/                  MicroSims, one directory per sim
docs/css/extra.css          custom CSS (status indicators, iframe styles)
docs/img/                   cover image, license badge, mascot poses
```

## Build and serve rules

- This book is built and **deployed with Zensical** (`zensical build`,
  the Rust-based successor to MkDocs from the Material team) via
  `.github/workflows/docs.yml`, not `mkdocs gh-deploy`. It reads the same
  `mkdocs.yml`, so keep changes compatible with both builders.
  `theme.custom_dir: overrides` holds `overrides/main.html`, a Jinja
  template override that injects per-page `og:image`/`twitter:image`
  social-preview tags from each page's `image:` frontmatter — this works
  on both builders and replaced an older `plugins/social_override.py`
  MkDocs-only hook that Zensical can't load. **Never start or kill
  `zensical serve`**, for the same reason as `mkdocs serve` below.
- **Never start or kill `mkdocs serve`.** The author runs it in their own
  terminal so they can watch the console for rebuild errors. Starting a second
  server silently binds a different port and produces confusing results.
  Note that MkDocs does not rewrite relative `<iframe src>` paths on
  top-level pages the way Zensical does — `hooks/mkdocs_serve_warning.py`
  warns about this automatically when `mkdocs serve` runs.
- To check your work, use `mkdocs build --strict` (the authoritative check
  — still catches nav/link breaks Zensical doesn't flag) **and**
  `zensical build -s` (faster for quick iteration). Strict mode turns
  broken nav links and missing files into errors instead of warnings.
- Every new page must be added to the `nav:` block in `mkdocs.yml`. A page that
  exists on disk but not in `nav:` is invisible to readers and trips
  `--strict`.
- **Never add `navigation.tabs`** (or `navigation.tabs.sticky`) to
  `mkdocs.yml`. This book uses side navigation optimized for wide landscape
  screens; top tabs waste vertical space. If you find that line, remove it and
  tell the author.

## MicroSim rules

MicroSims are the interactive core of an intelligent textbook. If a concept is
complex, it needs a MicroSim — do not settle for a wall of text.

- Each MicroSim lives in its own directory under `docs/sims/<sim-id>/` with a
  kebab-case id, a `main.html` that can be embedded via `iframe`, and an
  `index.md` lesson page.
- The published lesson URL is
  `https://dmccreary.github.io/challenger-selling/sims/<sim-id>/`. Always
  include the repo name in the path when you reference a sim.
- Every `docs/sims/<sim-id>/index.md` needs a `status:` value in its
  frontmatter, which paints a colored dot in the left nav:

  | Status | Color | Meaning |
  |---|---|---|
  | `scaffold` | red | Spec exists; no implementation yet. |
  | `built` | orange | Implemented; awaiting author review. |
  | `approved` | green | Author tested it and approved it for learners. |

  New sims are born `scaffold`. Bump to `built` when you write a real
  implementation. **Never auto-advance a sim to `approved`** — only the human
  author does that, after exercising the controls.

### p5.js specifics

- Call `updateCanvasSize()` as the **first** statement in `setup()` so the
  sketch picks up the container width before the canvas is created.
- Parent the canvas with `canvas.parent(document.querySelector('main'));`.
  The deployed HTML uses the p5.js-editor-standard bare `<main></main>` so
  teachers can paste the JavaScript straight into the p5.js editor. **Never add
  `id="main"`** to the `<main>` tag.
- Use p5.js **built-in** controls — `createButton`, `createSlider`,
  `createCheckbox`, `createSelect`, `createInput`. Never hand-draw a control.
- Create all controls in `setup()` *before* calling any function that positions
  them; positioning an undefined control throws and leaves a blank canvas.

## Quality assurance

Do not assume your first draft is correctly formatted. After generating a
chapter or a sim, verify it rather than declaring success:

1. Run `mkdocs build --strict` and confirm it exits clean.
2. Check that every file you created is reachable from `nav:`.
3. Run any validation scripts the book provides under `scripts/`.
4. Report honestly. If a check fails or you skipped a step, say so plainly.

### MicroSim verification

A 100/A score from `validate-sims.py` only checks that files and sections
exist. It did not catch TODO-placeholder lesson pages, broken reference links,
or a sim whose chips rendered blank and whose grading could never succeed.
Before calling a sim done:

- Use the `mkdocs` conda env's Python for Playwright
  (`/usr/local/Caskroom/miniforge/base/envs/mkdocs/bin/python3`); system
  `python3` does not have it.
- Run `test-iframe-heights.py --sims-dir docs/sims` from the microsim-utils
  skill. It uses a 700px viewport, so two-column layouts must still fit there.
- Play each sim through to its summary in headless Chromium and scan the page
  text for `undefined`, `NaN`, and `[object Object]`, not just console errors.
- `grep -l TODO docs/sims/*/index.md` must return nothing.
- Check every reference URL returns HTTP 200.
- Numbers shown to learners must come from a cited source. The CEB
  star-performer figures in `sales-profiles-comparison` come from "The End of
  Solution Sales," HBR, July-August 2012.

Text-based sims in this book share three engines, each copied into the sim's
own `.js` so the sim stays self-contained: a step-through scenario quiz, an
all-at-once design-and-review form, and a reveal-then-quiz card explorer. All
use the shared `style.css` with a fixed-height `.app` panel that scrolls
internally, because chapter iframes use `scrolling="no"`.

## Content pipeline

This book is built by the intelligent-textbook skill chain, roughly in order:

```
course-description-analyzer   validate docs/course-description.md
learning-graph-generator      enumerate concepts + dependency DAG
book-chapter-generator        design the chapter structure
chapter-content-generator     write the chapters
microsim-generator            build the interactive sims
glossary-generator            ISO 11179 glossary
faq-generator                 FAQ
quiz-generator                per-chapter quizzes
reference-generator           per-chapter references
book-installer                site features (mascot, graph viewer, analytics)
```

`docs/course-description.md` is the seed for everything downstream. If it is
still the scaffold template, fill it in before running the generators.
