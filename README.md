# hyperframes

A [HyperFrames](https://hyperframes.heygen.com) composition project — write HTML, render deterministic video.

It currently holds **"Biology — a HyperFrames deck"**: an eight-slide animated
presentation (rotating double helix, a living cell, the central dogma, mitosis,
photosynthesis, the tree of life) plus a two-slide DNA-replication branch you
reach by clicking the hotspot on the base-pairing slide.

```bash
npm run present     # then click Present, or press P, for the audience tab
```

Every content slide has fragment reveals, so `→` / `Space` walks the slide one
beat at a time; `←` steps back. Speaker notes for all ten slides live in the
JSON island and show up in presenter mode.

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
npm run present  # serve the deck in presenter mode  ← start here
npm run dev      # Studio preview / timeline editor (long-running — background it)
npm run check    # lint + runtime + layout + motion + contrast
npm run publish  # publish and get a shareable link
```

`npm run render` exists but **must not be pointed at this deck**: a slideshow is
authored as several top-level scene compositions with no master root, so
`render` resolves only the first one and writes a silently truncated MP4. The
supported outputs are the live `present` deck and per-slide `snapshot` stills.

`npx hyperframes docs <topic>` gives offline reference docs
(`data-attributes`, `gsap`, `compositions`, `rendering`, `examples`,
`troubleshooting`).

## Layout

| Path                 | What it is                                                       |
| -------------------- | ---------------------------------------------------------------- |
| `index.html`         | The biology deck — 10 scene compositions + the slideshow island  |
| `BRIEF.md`           | The confirmed intent this deck was built from                    |
| `assets/gsap.min.js` | Vendored GSAP, so no render-time network fetch is needed         |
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

## How the deck is put together

Worth knowing before editing `index.html`:

- **One root composition.** `#root` (`data-composition-id="root"`,
  `data-duration="132"`) wraps ten scene divs. Each scene is a `class="clip"`
  child with its own `data-composition-id`, `data-start`, `data-duration` and
  `data-track-index`, so the engine gates scenes by their time window.
- **One master timeline.** All ~150 tweens live on a single paused GSAP
  timeline registered as `window.__timelines["root"]`, positioned in absolute
  deck time. Each scene's code routes its calls through a small `mkScene()`
  shim purely for readability. The bare slideshow player that `present` serves
  has no clip machinery, so the master timeline also hard-gates every scene's
  children with zero-duration `autoAlpha` sets at the exact scene boundaries.
- **Slide windows are pinned.** Every entry in the JSON island carries explicit
  `startTime`/`endTime` alongside its `sceneId`, so navigation never depends on
  runtime scene discovery.
- **Fragments are settled frames.** The controller *seeks* between fragments
  rather than playing, so each fragment time sits at the end of that beat's
  animation. Motion plays back in Studio and in a linear scrub; at a fragment
  hold you see the finished state of that beat.
- **Determinism.** No `Math.random`, no clocks. The continuous motion — helix
  rotation, organelle drift, photon stream, the replication fork — runs off
  single `ease: "none"` driver tweens whose `onUpdate` is a pure function of
  progress, with index-seeded pseudo-random values.

## Environment note

GSAP is vendored at `assets/gsap.min.js` rather than pulled from a CDN, so
`check`, `snapshot`, and `present` all work in sandboxes with no outbound
network access.

## Upstream

HyperFrames is Apache-2.0 and lives at
[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes).
