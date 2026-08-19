# hyperframes

A [HyperFrames](https://hyperframes.heygen.com) composition project — write HTML, render deterministic MP4 video.

This repo is set up to be driven by an AI coding agent. The HyperFrames agent
skills are committed under `.claude/skills/`, so any agent session opened on
this repo picks them up automatically — no per-machine install step.

## Make a video

Open the repo with your coding agent and ask:

> Using `/hyperframes`, create a 15-second intro about <your topic>.

`/hyperframes` is the router skill: it confirms the brief, picks the right
creation workflow (product launch, explainer, captions, recut, PR explainer,
music video, motion graphic, slideshow, or general), installs that workflow on
demand, and drives the production loop.

## Commands

```bash
npm run dev      # preview server (long-running — run it in the background)
npm run check    # lint + runtime + layout + motion + contrast
npm run render   # render to MP4
npm run publish  # publish and get a shareable link
```

`npx hyperframes docs <topic>` gives offline reference docs
(`data-attributes`, `gsap`, `compositions`, `rendering`, `examples`,
`troubleshooting`).

## Layout

| Path                 | What it is                                                       |
| -------------------- | ---------------------------------------------------------------- |
| `index.html`         | The main composition — root timeline, 1920×1080, 10s placeholder |
| `hyperframes.json`   | Project config: registry source, asset paths, media proxying     |
| `meta.json`          | Project id and name                                              |
| `compositions/`      | Sub-compositions, created on demand via `data-composition-src`   |
| `.claude/skills/`    | The 9 committed core HyperFrames skills                          |
| `skills-lock.json`   | Pins the installed skills to their upstream content hashes       |
| `CLAUDE.md`          | Agent instructions (mirrored in `AGENTS.md` for other agents)    |

## Keeping the skills current

```bash
npx hyperframes skills check    # is anything stale?
npx hyperframes skills update   # refresh the core set + anything installed
```

Note that `hyperframes skills update` installs to your **home** directory
(`~/.claude/skills`). To refresh the copies committed here instead, re-run the
project-scoped install and commit the diff:

```bash
npx skills add heygen-com/hyperframes --full-depth --agent claude-code -y \
  --skill hyperframes hyperframes-animation hyperframes-audio hyperframes-cli \
          hyperframes-core hyperframes-creative hyperframes-keyframes \
          hyperframes-registry media-use
```

The creation workflows (`/product-launch-video`, `/faceless-explainer`, …) are
deliberately **not** committed — the router installs each one on demand.

## Environment note

Compositions load GSAP from `cdn.jsdelivr.net`. In sandboxes that block that
host, `npm run check` reports a runtime `request_failed` / `gsap is not
defined` even though lint, layout, motion, and contrast all pass. Allowlist
`cdn.jsdelivr.net` in the sandbox, or run `check` and `render` on a machine
with normal outbound access.

## Upstream

HyperFrames is Apache-2.0 and lives at
[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes).
