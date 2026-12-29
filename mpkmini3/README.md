# MPK Mini MK3 presets for GarageBand

The MPK Mini's factory drum layout has one big problem: the kick, snare and hi-hat live on Bank B, while Bank A (the one it starts on) only has toms. You can't play a basic beat without switching banks halfway through. On top of that, one of the factory pads sends a note GarageBand doesn't play at all.

These two presets put everything you need for a groove on Bank A:

- **GB Drums** (`GarageBandDrums.mpkmini3`): for acoustic kits like SoCal, Classic Studio Kit and Classic Rock. Goes in Program 1.
- **GB Beats** (`GarageBandBeats.mpkmini3`): for drum-machine kits like the 808, Trap Door and House. Goes in Program 2.

To switch between them, hold **Favorites** and tap **pad 1** or **pad 2**.

**[Open the interactive map →](https://bilalshirazico.github.io/akai-garageband-drums/mpkmini3/pad-map.html)** Tap a pad or a key to hear it and play along with eight beats.

![GB Drums on the MPK Mini](mpk_mini_gb_drums.png)

## The pads

Both presets share the bottom row: kick, snare, closed hi-hat, open hi-hat. That's the same as the MPD218 presets in this repo, so your fingers know where to go on either one.

The top row changes depending on the kit:

| | Pad 5 | Pad 6 | Pad 7 | Pad 8 |
| :--- | :---: | :---: | :---: | :---: |
| **GB Drums** | Low tom | High tom | Crash | Ride |
| **GB Beats** | Side stick | Clap | Cowbell | High tom |

![GB Beats on the MPK Mini](mpk_mini_gb_beats.png)

## The keys play the rest of the kit

Eight pads can't hold a whole drum kit, so the keys pick up the rest. Press **Octave Down** once, and the lowest octave plays the drums in order:

| C | C# | D | D# | E | F | F# | G | G# | A | A# | B |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Kick | Side stick | Snare | Clap | Snare 2 | Low tom | Closed hat | Floor tom | Pedal hat | Mid tom | Open hat | Low-mid tom |

## Putting it on your MPK Mini

1. Close GarageBand, because it holds on to the USB connection.
2. Open the **MPK Mini 3 Program Editor** (free from Akai).
3. Open `GarageBandDrums.mpkmini3`, pick Program 1, and choose **File → Send Program**.
4. Do the same with `GarageBandBeats.mpkmini3` into Program 2.
5. On the controller, hold **Favorites** and tap **pad 1** or **pad 2**.

You can also download the presets directly: [GarageBandDrums.mpkmini3](https://raw.githubusercontent.com/bilalshirazico/akai-garageband-drums/main/mpkmini3/GarageBandDrums.mpkmini3) and [GarageBandBeats.mpkmini3](https://raw.githubusercontent.com/bilalshirazico/akai-garageband-drums/main/mpkmini3/GarageBandBeats.mpkmini3) (right-click, Save Link As).

### Want the factory layout back?

The MPK Mini 3 Program Editor comes with all the factory programs:

1. Close GarageBand and open the editor.
2. Choose **File → Open Program** and go to `Documents/Akai Professional/MPK Mini III Program Editor`.
3. Open `Program 1 PGM-MPC.mpkmini3` and send it to Program 1.
4. Open `Program 2 PGM-AbletonLive.mpkmini3` and send it to Program 2.

Akai's own GarageBand program is in the same folder, as `Program 5 PGM-Garageband.mpkmini3`. Akai has [the full steps](https://support.akaipro.com/en/support/solutions/articles/69000858651-akai-pro-mpk-mini-series-how-to-restore-factory-presets) too.

## If something sounds off

- **Hitting the crash also plays a kick.** That's a GarageBand setting on the acoustic kits. Go to **Track Settings → Recording** and turn off **Bass Drum with Cymbal**.
- **The pads make no sound.** Check the right program is loaded (Favorites + pad 1 or 2) and that you're on Bank A.
- **Why the factory kick pad was silent:** it sent note 35, and GarageBand's kits only play the kick on note 36. Both presets use 36.

## Files

- `GarageBandDrums.mpkmini3` and `GarageBandBeats.mpkmini3`: the two presets.
- `pad-map.html`: the interactive map (also [online](https://bilalshirazico.github.io/akai-garageband-drums/mpkmini3/pad-map.html)).
- `mpk_mini_gb_drums.png` and `mpk_mini_gb_beats.png`: the pictures above.

## Helpful links

- [MPK mini quick start guide](https://cdn.inmusicbrands.com/akai/mpk3mini/MPK-mini-Quickstart-Guide-v1_3.pdf) (PDF) from Akai
- [The General MIDI drum map](https://en.wikipedia.org/wiki/General_MIDI#Percussion) on Wikipedia
- [Playing drums in GarageBand for iPad](https://support.apple.com/en-euro/guide/garageband-ipad/chs392830c2/ipados) from Apple
- [How to program an Akai MPK for GarageBand drums](https://www.youtube.com/watch?v=FZTibkal8d4) by Dark Roast Recording
