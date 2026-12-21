# Akai MPD218 - GarageBand Drum Presets (macOS & iPadOS)

Two ready-to-send presets for the MPD218's 16 pads in GarageBand on Mac and iPad:

- **`GB-Drums.mpd218`** (Preset Slot 1): acoustic kits such as SoCal and Classic Studio Kit.
- **`GB-Beats.mpd218`** (Preset Slot 2): 808 kits, laid out like the iPad's 808 Flex screen.

Switch on the device: hold **Prog Select** and press **Pad 1** (GB Drums) or **Pad 2** (GB Beats).

The GB Drums bottom row matches the MPK Mini MK3 presets in this repository, so the same fingers play the same drums on both controllers.

![MPD218 pad map](mpd218_pad_map.png)

Open `pad-map.html` in a browser for the interactive version: tap a drum or a pad to hear it, switch between the factory and the new layout, and play along with eight classic beats.

---

## Bank A layout (`GB Drums`)

Laid out as the pads sit on the device (top row first):

| | Left | | | Right |
| :--- | :---: | :---: | :---: | :---: |
| **Top (13-16)** | Crash (49) | Crash (49) | Ride (51) | Ride Bell (53) |
| **Row 3 (9-12)** | High Tom (48) | Mid Tom (45) | Low Tom (41) | Rim Shot (40) |
| **Row 2 (5-8)** | Side Stick (37) | Hand Clap (39) | Pedal Hi-Hat (44) | Closed Hi-Hat (42) |
| **Bottom (1-4)** | **Kick (36)** | **Snare (38)** | **Closed Hi-Hat (42)** | **Open Hi-Hat (46)** |

Every note is one that GarageBand's kits play. Two doubles are deliberate: pad 8 is a second closed hi-hat so fast hats can alternate fingers, and pad 14 repeats the crash because the Classic Studio Kit has only one. The toms run high to low, left to right, as on a real kit.

## GB Beats layout (Preset Slot 2)

808 Flex on the iPad shows 12 sounds in a 4 x 3 grid. GB Beats puts the bottom three rows of pads in the same places as that screen, so the pad you hit sits where its sound sits on screen. The top row holds extras for other 808 kits.

![808 Flex on iPad](ipad_808_flex_screen.png)

| | Left | | | Right |
| :--- | :---: | :---: | :---: | :---: |
| **Top (13-16), extras** | Rim (37) | Pedal Hi-Hat (44) | Cowbell (56) | FX 2 (57) |
| **Row 3 (9-12)** | Crash (49) | High Tom (50) | Zone FX (55) | Ride (51) |
| **Row 2 (5-8)** | Sub Kick (53) | Shaker (54) | Closed Hi-Hat (42) | Open Hi-Hat (46) |
| **Bottom (1-4)** | Kick (36) | Snare (38) | Clap (39) | Snare 2 (40) |

Note 55 is a per-kit FX slot: Zone FX on 808 Flex, a different sound on Boutique 808. On 808 Flex, High Tom answers 50, not 48.

## Bank B (extra percussion, both presets)

| | Left | | | Right |
| :--- | :---: | :---: | :---: | :---: |
| **Top (13-16)** | China (52) | Splash (55) | Cabasa (69) | Shaker (82) |
| **Row 3 (9-12)** | High Bongo (60) | Low Bongo (61) | Open High Conga (63) | Low Conga (64) |
| **Row 2 (5-8)** | Claves (75) | High Wood Block (76) | Low Wood Block (77) | Maracas (70) |
| **Bottom (1-4)** | Snare 2 (40) | Floor Tom 2 (43) | Low-Mid Tom (47) | Tambourine (54) |

Many GarageBand kits leave some Bank B notes silent; Bank B has not been tested kit by kit.

Bank C is unchanged from the factory preset.

---

## The problem this solves

Before, with the factory layout:

![MPD218 factory layout](mpd218_factory_layout.png)

The factory preset (`chroma10`) sends notes 36 to 51 in order. Every pad plays a General MIDI drum, but the beat is scattered: the snare sits on pad 3, the closed hi-hat on pad 7 and the open hi-hat on pad 11, and there is no ride bell or second crash. This preset puts kick, snare and both hi-hats across the bottom row, the toms across the middle and the cymbals on top.

GarageBand's kits follow the General MIDI percussion map on MIDI channel 10, so one preset covers the acoustic kits (SoCal, Classic Studio Kit) and the electronic kits (Boutique 808, 808 Flex).

---

## How to load it

1. Close GarageBand (it holds the USB MIDI port).
2. Open the **MPD218 Editor** and choose **File → Open → `GB-Drums.mpd218`**.
3. Check the window title shows `GB Drums` and pad 1 shows `NOTE:36`.
4. Send the preset to the hardware into **Preset Slot 1**.
5. Repeat with `GB-Beats.mpd218` into **Preset Slot 2** (this replaces the factory `CMajPads` preset in that slot).
6. On the MPD218, hold **Prog Select** and press **Pad 1** or **Pad 2**.

To undo, open `chroma10-factory-backup.mpd218` and send it back to Slot 1.

### iPad

Plug the MPD218 into the iPad's USB-C port. If it does not power on, hold **Note Repeat** while plugging it in, then release (from Akai's user guide). Open GarageBand → **Drums**.

---

## Tested (December 2026)

| Test | Result |
| :--- | :--- |
| All 16 pads send the planned notes (read from the device with CoreMIDI) | Pass |
| Mac: SoCal, every pad sounds, each its own sound | Pass |
| Mac: Boutique 808, every pad sounds | Pass |
| iPad: Classic Studio Kit, every pad sounds | Pass |
| iPad: 808 Flex, every pad sounds | Pass |
| GB Drums on SoCal (Mac and iPad): every pad matches its on-screen drum | Pass |
| GB Beats on iPad 808 Flex: every pad matches the screen | Pass |
| GB Beats on Mac Boutique 808: every pad sounds | Pass |

### What we learned about GarageBand's kits

- **Kits have different drums.** The iPad Classic Studio Kit has 13 sounds: crash, ride, ride bell, closed, open and pedal hi-hat, high, mid and low tom, kick, snare, rim shot and side stick. It has no cowbell (56), no second crash (57) and no hand clap; on that kit note 39 plays the rim shot.
- **A tom can answer two notes.** On SoCal, 48 and 50 both play the same high tom, so putting both on pads just doubles one drum. The other tom pairs (45/47, 41/43) likely work the same way but were not tested.
- **The 808 kits have no ride bell.** Note 53 plays a tom-like sound there.

An earlier version used 56, 50 and 57 on pads 8, 12 and 14, which were silent on the Classic Studio Kit.

---

## Files

| File | Description |
| :--- | :--- |
| `GB-Drums.mpd218` | Acoustic preset (`GB Drums`, Slot 1) |
| `GB-Beats.mpd218` | 808 preset (`GB Beats`, Slot 2) |
| `ipad_808_flex_screen.png` | The iPad 808 Flex screen GB Beats mirrors |
| `chroma10-factory-backup.mpd218` | The factory preset, exported from the device |
| `pad-map.html` | Interactive pad map with playable beats |
| `mpd218_pad_map.png` | Screenshot of the pad map |

The `.mpd218` file is a single MIDI SysEx message. Each of the 48 pads takes 8 bytes starting at offset `0x14`, with the note number at byte 2 of each record. The preset name is 8 ASCII bytes at offset `0x08`.

## Knobs and buttons in GarageBand

| Control | What it does | In GarageBand |
|---|---|---|
| Pads | Play notes; hit harder for louder | Works on Mac and iPad (tested) |
| Prog Select + pad | Loads the preset in that slot (1 = GB Drums, 2 = GB Beats) | Works (tested) |
| Pad Bank | Switches pads between banks A, B, C | Works; Bank B not tested yet |
| Full Level | Every hit at full velocity (127) | Works; keep off for dynamics |
| Note Repeat | Hold with a pad to retrigger it in time | Works, since it only sends notes |
| NR Config + pad | Pads 1-4 rate 1/4-1/32, 5-8 triplets, 9-14 swing off-62%, 15 Ext Clock, 16 Tap Tempo | Device-side; leave Ext Clock off and tap the song's tempo |
| Knobs 1-6 + Ctrl Bank | Send control change (CC) messages, 3 banks = 18 controls | Do nothing out of the box. GarageBand for Mac has no MIDI learn; a Lua controller script can link knobs to Smart Controls (see [anttikekki's MPK mini mk2 script](https://github.com/anttikekki/akai-mpk-mini-mk2-garageband-midi-controller-script)). Not built for the MPD218 yet |

## Finger-drummer notes

The layout follows the usual finger-drumming setup: kick and snare bottom-left under the left hand, hats bottom-right under the right hand, cymbals on top. Updated 21 December 2026: the toms on pads 9-11 now run high to low like a real kit, and pad 8 is a second closed hat (it was a second kick). All 16 pads were re-read from the device after the change.
