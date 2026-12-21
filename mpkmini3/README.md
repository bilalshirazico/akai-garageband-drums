# Akai MPK Mini MK3 - GarageBand Drum Presets (macOS & iPadOS)

Two ready-to-send presets for the MPK Mini MK3's 8 pads in GarageBand on Mac and iPad:

- **`GarageBandDrums.mpkmini3`** (Program 1, `GB DRUMS`): acoustic kits such as SoCal, Classic Studio Kit and Classic Rock.
- **`GarageBandBeats.mpkmini3`** (Program 2, `GB BEATS`): drum-machine kits such as Classic Drum Machine (808), Trap Door and House.

Switch on the device: hold **Favorites** and press **Pad 1** (GB Drums) or **Pad 2** (GB Beats).

Both presets share the bottom row with the [MPD218 presets](../mpd218/), so the same fingers play the same drums on both controllers.

![GB Drums on the MPK Mini](mpk_mini_gb_drums.png)

Open `pad-map.html` in a browser for the interactive version: tap a drum, a pad or a key to hear it, switch between the two presets, and play along with eight classic beats.

Direct downloads (right-click, Save Link As): [GarageBandDrums.mpkmini3](https://raw.githubusercontent.com/bilalshirazico/akai-garageband-drums/main/mpkmini3/GarageBandDrums.mpkmini3), [GarageBandBeats.mpkmini3](https://raw.githubusercontent.com/bilalshirazico/akai-garageband-drums/main/mpkmini3/GarageBandBeats.mpkmini3)

---

## Pad layout (Bank A)

Laid out as the pads sit on the device (top row first):

| Preset | | Left | | | Right |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **GB Drums** | **Top (5-8)** | Low Tom (41) | High Tom (48) | Crash (49) | Ride (51) |
| | **Bottom (1-4)** | **Kick (36)** | **Snare (38)** | **Closed Hi-Hat (42)** | **Open Hi-Hat (46)** |
| **GB Beats** | **Top (5-8)** | Side Stick (37) | Hand Clap (39) | Cowbell (56) | High Tom (50) |
| | **Bottom (1-4)** | **Kick (36)** | **Snare (38)** | **Closed Hi-Hat (42)** | **Open Hi-Hat (46)** |

![GB Beats on the MPK Mini](mpk_mini_gb_beats.png)

## The keys play the rest of the kit

Press **Octave Down** once (`OCT -1`). The lowest octave then plays the General MIDI drums in order:

| Key | C | C# | D | D# | E | F | F# | G | G# | A | A# | B |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Drum** | Kick | Side Stick | Snare | Clap | Snare 2 | Low Tom | Closed HH | Floor Tom 2 | Pedal HH | Mid Tom | Open HH | Low-Mid Tom |
| **Note** | 36 | 37 | 38 | 39 | 40 | 41 | 42 | 43 | 44 | 45 | 46 | 47 |

---

## The problem this solves

The factory preset splits the kit across two pad banks: the kick, snare and closed hi-hat sit on Bank B, while Bank A (the default) holds only toms and extras. You can't play a basic beat without switching banks. These presets put everything for a groove on Bank A.

The factory Bank B pad 1 also sends note 35, which GarageBand's kits leave silent; the kick is note 36 only. Both presets use 36.

---

## How to load it

1. Close GarageBand (it holds the USB MIDI port).
2. Open the **MPK Mini 3 Program Editor** on your Mac.
3. **File → Open → `GarageBandDrums.mpkmini3`**, select the Program 1 slot, then **File → Send Program**.
4. Repeat with `GarageBandBeats.mpkmini3` into Program 2.
5. On the controller, hold **Favorites** and press **Pad 1** or **Pad 2**.

To undo, send `Garageband.mpkmini3` (the factory preset) back.

## Tips

- **Crash also plays a kick:** in GarageBand acoustic kits, go to **Track Settings → Recording** and turn off **Bass Drum with Cymbal**.
- **No sound on the pads:** check the right program is active (Favorites + Pad 1 or 2) and that the Bank A/B button shows Bank A.

## Finger-drummer notes

Kick and snare sit bottom-left under the left hand and the hats bottom-right under the right hand, the usual finger-drumming layout. Eight pads can't hold a full kit, so the top row trades fills against accents and the keys carry the remaining toms, the pedal hat and the clap.

---

## Files

| File | What it is |
| :--- | :--- |
| `GarageBandDrums.mpkmini3` | Acoustic preset (Program 1: `GB DRUMS`) |
| `GarageBandBeats.mpkmini3` | Drum-machine preset (Program 2: `GB BEATS`) |
| `Garageband.mpkmini3` | Factory preset (backup) |
| `Untitled.mpkmini3` | Original raw device export (backup) |
| `pad-map.html` | Interactive pad and key map with playable beats |
| `mpk_mini_gb_drums.png`, `mpk_mini_gb_beats.png` | Pictures of each preset on the kit |
| `MPK-mini-Quickstart-Guide-v1_3.pdf` | Akai's quick start guide |

## References

- [General MIDI percussion map](https://en.wikipedia.org/wiki/General_MIDI#Percussion) - Wikipedia
- [Play the drums in GarageBand for iPad](https://support.apple.com/en-euro/guide/garageband-ipad/chs392830c2/ipados) - Apple Support
- [How to program Akai MPK for GarageBand drums](https://www.youtube.com/watch?v=FZTibkal8d4) - Dark Roast Recording
- [GarageBand drum mapping](https://jamstik.com/blogs/jamstik/garageband-drum-mapping-and-jamstik-midi-mapping) - Jamstik
