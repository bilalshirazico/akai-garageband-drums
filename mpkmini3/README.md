# Akai MPK Mini MK3 — GarageBand Drum Preset Mapping (macOS & iPadOS)

Custom, ready-to-import program presets (`.mpkmini3`) for the Akai MPK Mini MK3 that map the 8 pads ergonomically to work seamlessly with GarageBand's default drum kits on **both iPadOS (iOS) and macOS**.

> [!NOTE]
> GarageBand uses the exact same MIDI drum sampler engine on both Mac and iPad. Once these presets are loaded onto your MPK Mini MK3 hardware, it works plug-and-play on both platforms — no software or configuration needed on the iPad side.

> [!TIP]
> **Also have an Akai MPD218?** See [`mpd218/`](../mpd218/) for two 16-pad GarageBand presets (acoustic, with the same bottom row as these, and 808), an interactive pad map and playable beats.

---

## 💾 Download Preset Files

This project provides **two presets** tailored to the two main drum kit types:

1. 👉 **[Download GarageBandDrums.mpkmini3 (Acoustic Kit)](https://raw.githubusercontent.com/bilalshirazico/akai-garageband-drums/main/mpkmini3/GarageBandDrums.mpkmini3)** — Right-click → *Save Link As...*
   * *Best for: SoCal, Classic Studio Kit, Classic Rock, etc.*
   * *Load into: **Program Slot 1** (`GB DRUMS`)*
2. 👉 **[Download GarageBandBeats.mpkmini3 (Drum Machine)](https://raw.githubusercontent.com/bilalshirazico/akai-garageband-drums/main/mpkmini3/GarageBandBeats.mpkmini3)** — Right-click → *Save Link As...*
   * *Best for: Classic Drum Machine (808), Trap Door, House, etc.*
   * *Load into: **Program Slot 2** (`GB BEATS`)*

To switch between them live: hold **`Favorites`** → press **`Pad 1`** (Acoustic) or **`Pad 2`** (Electronic).

---

## 🎨 Visual Drum Maps

### 1. Acoustic Kit Layout (GB DRUMS — Program 1)

![GB DRUMS Layout](mpk_mini_drum_map.png)

### 2. Drum Machine Layout (GB BEATS — Program 2)

![GB BEATS Layout](mpk_mini_ipad_grid_map.png)

---

## 🛠️ The Problem This Solves

By default, Akai's factory preset splits the drum kit across two pad banks:
- **Bank B** has the lower drum elements (Kick, Snare, Closed Hi-Hat)
- **Bank A** (the default active bank) only has auxiliary elements (Toms, etc.)

This means you can't play a basic beat without constantly toggling banks. Our presets put **all essential sounds on Bank A** so you can play complete grooves on a single bank.

---

## 🥁 Pad Layout Details

Both presets share the **same bottom row** (the core beat), and differ on the **top row** (fills & accents):

### Acoustic Kit (`GB DRUMS`) — Bank A:

| Position | Pad 1 | Pad 2 | Pad 3 | Pad 4 |
| :--- | :---: | :---: | :---: | :---: |
| **Top Row** | Floor Tom (41) | Hi-Mid Tom (48) | Crash (49) | **Ride (51)** |
| **Bottom Row** | Kick (36) | Snare (38) | Closed HH (42) | Open HH (46) |

### Drum Machine (`GB BEATS`) — Bank A:

| Position | Pad 5 | Pad 6 | Pad 7 | Pad 8 |
| :--- | :---: | :---: | :---: | :---: |
| **Top Row** | Rimshot (37) | Hand Clap (39) | Cowbell (56) | **High Tom (50)** |
| **Bottom Row** | Kick (36) | Snare (38) | Closed HH (42) | Open HH (46) |

---

## 🎹 Using the Keyboard Keys for Drums

Press the **`Octave Down`** button **once** (`OCT -1`) to transpose the keys into the drum range.

### How to Find the Keys

| Key | Note Name | Position on Keyboard |
| :--- | :---: | :--- |
| **Key 1** | C | Far-left white key (left of the 2 black keys) |
| **Key 2** | D | White key between the 2 black keys |
| **Key 3** | E | White key right of the 2 black keys |
| **Key 4** | F | White key left of the 3 black keys |
| **Key 5** | G | White key between 1st & 2nd of the 3 black keys |
| **Key 6** | A | White key between 2nd & 3rd of the 3 black keys |
| **Key 7** | B | White key right of the 3 black keys |

### Key-to-Drum Mapping (with OCT -1)

**White Keys:**

| Key 1 (C) | Key 2 (D) | Key 3 (E) | Key 4 (F) | Key 5 (G) | Key 6 (A) | Key 7 (B) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Kick (36) | Snare (38) | Elec Snare (40) | Floor Tom (41) | Mid Tom (43) | High Tom (45) | Low-Mid Tom (47) |

**Black Keys:**

| C# | D# | F# | G# | A# |
| :---: | :---: | :---: | :---: | :---: |
| Rimshot (37) | Hand Clap (39) | Closed HH (42) | Pedal HH (44) | Open HH (46) |

---

## 🎶 Classic Beats Practice Guide

### 1. Rock Backbeat (100–120 BPM)

| Count | 1 | & | 2 | & | 3 | & | 4 | & |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hi-Hat (Pad 3)** | X | X | X | X | X | X | X | X |
| **Snare (Pad 2)** | | | X | | | | X | |
| **Kick (Pad 1)** | X | | | | X | | | |

Steady hi-hats, kick on 1 & 3, snare on 2 & 4.

---

### 2. Boom-Bap Hip-Hop (85–95 BPM)

| Count | 1 | & | 2 | & | 3 | & | 4 | & |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hi-Hats** | Closed | Closed | Closed | Closed | Closed | Closed | Closed | Open |
| **Snare (Pad 2)** | | | X | | | | X | |
| **Kick (Pad 1)** | X | X | | | | X | | |

Double kick at the start. Open hat on the "&" of 4 for the classic breathing effect.

---

### 3. Reggae One Drop (75–80 BPM)

| Count | 1 | & | 2 | & | 3 | & | 4 | & |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hi-Hat (Pad 3)** | | X | | X | | X | | X |
| **Rimshot (Key C#)** | | | | | X | | | |
| **Kick (Pad 1)** | | | | | X | | | |

Hi-hats on offbeats only. Silence on beat 1. Kick + rimshot together on beat 3.

---

### 4. Drum & Bass / Jungle (160–175 BPM)

| Count | 1 | & | 2 | & | 3 | & | 4 | & |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hi-Hats** | Closed | | Closed | | Closed | | Closed | Open |
| **Snare (Pad 2)** | | | X | | | | X | (Ghost) |
| **Kick (Pad 1)** | X | | | X | | X | | |

Syncopated kicks on the "&" of 2 and "&" of 3. Start slow and build up speed.

---

## 💡 Troubleshooting & Tips

* **Why Note 35 (B1) is Silent**: GarageBand drum kits (both acoustic and electronic) leave MIDI Note 35 completely unassigned. The Kick is mapped exclusively to **Note 36 (C2)**. Akai's factory preset had Bank B Pad 1 set to Note 35, which produced no sound. We fixed Bank B Pad 1 to **Note 36** in both presets.
* **Bass Drum with Crash**: By default in GarageBand acoustic kits, hitting the Crash Cymbal also triggers the Kick automatically. To disable this, go to **Track Settings → Recording** and turn off **"Bass Drum with Cymbal"**.
* **No Sound on Pads**: Verify the correct program is active (hold **`Favorites`** → press **`Pad 1`** or **`Pad 2`**). Ensure Bank A/B button is glowing **Red** (Bank A).

---

## 📥 How to Import the Presets

1. **Close GarageBand** (to release the USB MIDI port).
2. Open the **MPK Mini 3 Program Editor** on your Mac.
3. **Program 1 (Acoustic)**: File → Open → `GarageBandDrums.mpkmini3` → select Program 1 slot → File → Send Program.
4. **Program 2 (Electronic)**: File → Open → `GarageBandBeats.mpkmini3` → select Program 2 slot → File → Send Program.
5. On your controller: hold **`Favorites`** → press **`Pad 1`** (Acoustic) or **`Pad 2`** (Electronic).

---

## 📂 Files in this Repository

| File | Description |
| :--- | :--- |
| `GarageBandDrums.mpkmini3` | Acoustic kit preset (Program 1: `GB DRUMS`) |
| `GarageBandBeats.mpkmini3` | Drum machine preset (Program 2: `GB BEATS`) |
| `Garageband.mpkmini3` | Original factory preset (backup) |
| `Untitled.mpkmini3` | Original raw device export (backup) |
| `mpk_mini_drum_map.png` | Visual diagram — acoustic pads & keyboard keys |
| `mpk_mini_ipad_grid_map.png` | Visual diagram — drum machine pads & iPad grid |

---

## 📚 References & Learning Resources

- [How to Program Akai MPK for GarageBand Drums](https://www.youtube.com/watch?v=FZTibkal8d4) — YouTube tutorial by Dark Roast Recording
- [How To Make Beats in GarageBand](https://jamstik.com/blogs/jamstik/garageband-drum-mapping-and-jamstik-midi-mapping) — Jamstik setup guide
- [General MIDI Specification](https://en.wikipedia.org/wiki/General_MIDI#Percussion) — Wikipedia (percussion key map)
- [Play the Drums in GarageBand for iPad](https://support.apple.com/en-euro/guide/garageband-ipad/chs392830c2/ipados) — Apple Support
