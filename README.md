# Akai + GarageBand drum presets

I bought an Akai pad controller, plugged it into GarageBand, and the drums were all over the place. The snare was on a random pad, the hi-hats were split up, and on the iPad some pads didn't play anything at all.

So I fixed it. These presets make an **Akai MPD218** and an **Akai MPK Mini MK3** play GarageBand's drum kits the way you'd expect, on the Mac and the iPad, with both the acoustic kits and the 808s. Every pad on every kit was checked by hitting it and listening.

**Try it in your browser:** [bilalshirazico.github.io/akai-garageband-drums](https://bilalshirazico.github.io/akai-garageband-drums/). Tap the pads and hear what each one plays. If your controller is plugged in, the page hears it too.

## Pick your controller

**[MPD218 (16 pads) →](mpd218/)**
Two presets: one for acoustic kits like SoCal, one for the 808 kits.

![MPD218 pad map](mpd218/mpd218_pad_map.png)

**[MPK Mini MK3 (8 pads + keys) →](mpkmini3/)**
Two presets: GB Drums and GB Beats. The keys fill in the rest of the kit.

![MPK Mini pad map](mpkmini3/mpk_mini_gb_drums.png)

## Why this works

GarageBand follows a standard called General MIDI, where each drum has a fixed number: 36 is the kick, 38 the snare, 42 the closed hi-hat, and so on. Akai's factory presets count up through those numbers in order, so the kit ends up scattered. These presets put each number on the pad where a drummer would reach for it: kick and snare under your left hand, hi-hats under your right, toms in the middle and cymbals on top.

Both controllers use the same bottom row, so you can switch between them without relearning anything.

## How release notes work

Every release says what's new and what's fixed in plain words, so you can try each change yourself. Read them on the [Releases page](https://github.com/bilalshirazico/akai-garageband-drums/releases), or in `CHANGELOG.md`, which shows up with the first release.

1. A change lands on `main` with a title that starts with `feat:` (listed under **New**) or `fix:` (listed under **Fixed**). `perf:` (**Faster**) and `revert:` (**Undone**) are listed too. A title that starts with anything else is left out of the notes, so check it before you squash and merge.
2. GitHub keeps one release pull request open and adds each new change to its notes.
3. Merging that pull request is what publishes them: it updates `CHANGELOG.md`, tags the version and creates the GitHub Release.

A release is cut when a build goes to a device or to TestFlight. Here, that means when new preset files go onto a controller. Merging the release pull request doesn't build or upload anything.
