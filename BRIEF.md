---
workflow: slideshow
flow: automation
storyboard: no
message: "Life at every scale runs on one shared instruction set"
destination: presentation
aspect: 16:9
language: en
audience: "General / classroom — a demo deck showing off HyperFrames motion"
angle: "Zoom outward through biology's scales: molecule → cell → division → energy → lineage"
---

# Biology demo deck

## Intent

A demonstration slideshow that shows what a HyperFrames deck can do: every slide
carries real, continuous motion (a rotating double helix, a living cell, a
travelling RNA polymerase, chromosomes splitting, photons streaming into a
chloroplast, a phylogenetic tree drawing itself) rather than static bullets.

## Customizations

- Fragment reveals on every content slide, so the presenter drives each beat.
- One hotspot branch off the DNA slide — "How does a cell copy this?" — leading
  to a two-slide DNA-replication sequence, to demonstrate branching navigation.
- Speaker notes on every slide for presenter mode.

## Notes

- Deliverable is a navigable deck served by `hyperframes present`, not an MP4.
- Deck-level motion is deterministic and seek-safe: index-seeded values and
  single `ease: "none"` drivers whose `onUpdate` is a pure function of time.
