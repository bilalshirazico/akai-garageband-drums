# Akai MPD218 - GarageBand Drum Preset (macOS & iPadOS)

A ready-to-send preset (`GB-Drums.mpd218`) that lays out the MPD218's 16 pads for GarageBand's drum kits, acoustic and electronic, on both Mac and iPad. The bottom row matches the MPK Mini MK3 presets in this repository, so the same fingers play the same drums on both controllers.

![MPD218 pad map](mpd218_pad_map.png)

Open `pad-map.html` in a browser for the interactive version: tap a drum or a pad to hear it, switch between the factory and the new layout, and play along with eight classic beats.

---

## Bank A layout (`GB Drums`)

Laid out as the pads sit on the device (top row first):

| | Left | | | Right |
| :--- | :---: | :---: | :---: | :---: |
| **Top (13-16)** | Crash (49) | Crash 2 (57) | Ride (51) | Ride Bell (53) |
| **Row 3 (9-12)** | Floor Tom (41) | Low Tom (45) | Low-Mid Tom (47) | Hi-Mid Tom (48) |
| **Row 2 (5-8)** | Side Stick (37) | Hand Clap (39) | Pedal Hi-Hat (44) | Snare 2 (40) |
| **Bottom (1-4)** | **Kick (36)** | **Snare (38)** | **Closed Hi-Hat (42)** | **Open Hi-Hat (46)** |

## Bank B (extra percussion)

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

The factory preset (`chroma10`) sends notes 36 to 51 in order. Every pad plays a General MIDI drum, but the beat is scattered: the snare sits on pad 3, the closed hi-hat on pad 7 and the open hi-hat on pad 11, and there is no ride bell or second crash. This preset puts kick, snare and both hi-hats across the bottom row, the toms across the middle and the cymbals on top.

GarageBand's kits follow the General MIDI percussion map on MIDI channel 10, so one preset covers the acoustic kits (SoCal, Classic Studio Kit) and the electronic kits (Boutique 808, 808 Flex).

---

## How to load it

1. Close GarageBand (it holds the USB MIDI port).
2. Open the **MPD218 Editor** and choose **File → Open → `GB-Drums.mpd218`**.
3. Check the window title shows `GB Drums` and pad 1 shows `NOTE:36`.
4. Send the preset to the hardware into **Preset Slot 1**.
5. On the MPD218, hold **Prog Select** and press **Pad 1**.

To undo, open `chroma10-factory-backup.mpd218` and send it back to Slot 1.

### iPad

Plug the MPD218 into the iPad's USB-C port. If it does not power on, hold **Note Repeat** while plugging it in, then release (from Akai's user guide). Open GarageBand → **Drums**.

---

## Tested (December 2026)

| Test | Result |
| :--- | :--- |
| Pads 1-4 and 16 send 36, 38, 42, 46, 53 (read from the device with CoreMIDI) | Pass |
| Mac: SoCal | Pass |
| Mac: Boutique 808 | Pass |
| iPad: Classic Studio Kit | Pass |
| iPad: 808 Flex | Pass |

Notes **56 (Cowbell)** and **50 (High Tom)** were silent on the iPad kits, so pads 8 and 12 use 40 (Snare 2) and 48 (Hi-Mid Tom) instead.

---

## Files

| File | Description |
| :--- | :--- |
| `GB-Drums.mpd218` | The preset (`GB Drums`) |
| `chroma10-factory-backup.mpd218` | The factory preset, exported from the device |
| `pad-map.html` | Interactive pad map with playable beats |
| `mpd218_pad_map.png` | Screenshot of the pad map |

The `.mpd218` file is a single MIDI SysEx message. Each of the 48 pads takes 8 bytes starting at offset `0x14`, with the note number at byte 2 of each record. The preset name is 8 ASCII bytes at offset `0x08`.
