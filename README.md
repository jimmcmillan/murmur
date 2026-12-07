# MURMUR

**A flock of partials that argues itself into harmony.**

MURMUR is a browser instrument with no notes, no scales, no sequencer and no clock. A flock of starlings flies across a dusk sky, and every bird is a harmonic tone. Height is pitch, left and right is stereo position.

**[Play it in your browser](https://jimmcmillan.github.io/murmur/)**

## How it works

**Harmony is a social instinct.** Each bird measures the psychoacoustic roughness (the Plomp-Levelt / Sethares dissonance curve) between itself and every other bird, and steers away from it. Nobody tells the birds about tuning. Just-intonation intervals appear because those are where the roughness is lowest.

**Rhythm is a contagion.** Each bird has its own wingbeat clock. Neighbours pull each other's clocks together (Kuramoto coupling). As the flock falls into step, the tones swell together and the most synchronised birds chirp. Low birds beat at half time, high birds at double.

**Wells are harmonic gravity.** They pull nearby birds towards a pitch and are labelled as just ratios to the root. With **Tide** on, wells wander the harmonic lattice by fifths, thirds and septimal steps, so the harmony drifts by commas and never quite repeats.

## Controls

| Action | What it does |
| --- | --- |
| Click the sky | Add a well (snaps to a just ratio; hold Shift for a free pitch) |
| Drag a well | Move it |
| Double-click or right-click a well | Remove it |
| Hold **H** (or the Hawk tool) | Become a predator: the flock scatters into rough noise and loses its sync |
| Speak box + Enter | Letters become a sequence of wells; vowels are long and high |
| **F** / **R** / **S** / **T** / **C** | Freeze, Roost, Scatter, Tide on/off, Clear wells |
| **P** / **?** | Hide the panel / show help |
| MIDI keyboard | Held keys become wells (Chrome and Edge; Safari has no Web MIDI) |
| Rec | Record the output to an audio file |

Things to try: press **Clear** and let roughness alone find a chord. Turn **kinship** to zero and the sync melts. Turn **wing pulse** to zero for pure drift.

## Running it locally

It is one self-contained HTML file with no build step and no dependencies. Download `index.html` and open it in Chrome, Edge, Firefox or Safari. Click **Wake the flock** to start audio.

## No warranty, no support

MURMUR is shared as is, with no warranty of any kind, express or implied, including fitness for a particular purpose. Use it at your own risk. Mind your speakers and your ears: generative audio can produce sudden loud or high-frequency sounds.

This is a personal project shared for others to enjoy. There is no support: issues, feature requests, questions and pull requests are not accepted or answered. You are welcome to fork it and change it within the terms of the licence.

## Licence

Copyright (C) 2026 John McMillan.

MURMUR is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY. See [LICENSE](LICENSE) for the full text.
