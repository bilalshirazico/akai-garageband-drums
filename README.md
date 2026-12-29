# Akai + GarageBand drum presets

[![Live demo](https://img.shields.io/website?url=https%3A%2F%2Fbilalshirazico.github.io%2Fakai-garageband-drums%2F&label=live%20demo&up_message=online)](https://bilalshirazico.github.io/akai-garageband-drums/)
[![GitHub stars](https://img.shields.io/github/stars/bilalshirazico/akai-garageband-drums?style=flat)](https://github.com/bilalshirazico/akai-garageband-drums/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/bilalshirazico/akai-garageband-drums)](https://github.com/bilalshirazico/akai-garageband-drums/commits/main)
[![Open issues](https://img.shields.io/github/issues/bilalshirazico/akai-garageband-drums)](https://github.com/bilalshirazico/akai-garageband-drums/issues)

[![Akai MPD218](https://img.shields.io/badge/Akai-MPD218-d32f2f)](mpd218/)
[![Akai MPK Mini MK3](https://img.shields.io/badge/Akai-MPK_Mini_MK3-d32f2f)](mpkmini3/)
![GarageBand: Mac and iPad](https://img.shields.io/badge/GarageBand-Mac_%7C_iPad-f57c00)
![General MIDI](https://img.shields.io/badge/MIDI-General_MIDI-5c6bc0)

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
