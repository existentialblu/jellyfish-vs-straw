# Jellyfish vs Angry Straw

A teaching toy, no data needed. One slider runs from a floppy, collapsible airway
(the jellyfish snorkel, OSA-ish) to a stiff, narrow one (the angry straw, UARS-ish).
Pick nothing, CPAP or BiPAP and watch who has to work.

Live: https://wobble-analysis-tool.xyz/jellyfish-vs-straw/

## What it shows

- Why steady pressure (CPAP) usually resolves a floppy airway, while a stiff,
  narrow airway tends to want pressure support on every breath.
- Scored events from 10 simulated minutes: obstructive and central apneas,
  hypopneas (arousal rule only, since there's no oximeter), RERAs, AHI, RDI and arousals.
- End-of-exhale collapse with sticky reopening, so for a jellyfish on BiPAP it's
  the EPAP that has to do the work.
- The cost of too much pressure: treatment-emergent centrals when pressure support
  overshoots (with a loop gain slider), pressure-intolerance arousals past a comfort
  limit, and leak above about 16 cmH2O.

## Model

A one-compartment lung (compliance 0.08 L/cmH2O), nasal resistance, and a
Starling-resistor segment whose resistance rises as transmural pressure falls
towards Pcrit. Breathing drive ramps when breaths come in short and recruits
dilator muscles; arousals reset drive and add a burst of airway tone that fades
over about 20 s, on top of a slow drift in baseline tone. A chemoreflex sees
ventilation from three breaths ago and can take drive to zero. Arousal
threshold wobbles breath to breath with seeded randomness, so runs repeat.

Cost: the simulation is a single O(n) pass (60,000 steps) rerun only when a
control changes; scoring is one pass over ~150 breaths; the 10-minute chart is
drawn once to an offscreen canvas and blitted each frame.

It's a toy for building intuition, not a titration tool, and not medical advice.

## Files

`index.html` is the whole thing: no build step, no dependencies beyond Google Fonts.
The copy served on the WAT site lives at `public/jellyfish-vs-straw/index.html`
in [existentialblu/wobble-analysis-tool](https://github.com/existentialblu/wobble-analysis-tool).

MIT licensed.
