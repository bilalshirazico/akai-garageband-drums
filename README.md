# Akai MPK Mini MK3 - GarageBand Drum Preset Mapping (macOS & iPadOS)

Custom, ready-to-import program presets (`.mpkmini3`) for the Akai MPK Mini MK3 that map the 8 pads ergonomically to work seamlessly with GarageBand's default drum kits on **both iPadOS (iOS) and macOS**.

> [!NOTE]
> GarageBand uses the exact same MIDI sound sampler engine on both Mac and iPad. Once these presets are uploaded to your MPK Mini MK3 controller, it works plug-and-play across both platforms!

---

## 💾 Download Preset Files

This repository provides **two distinct presets** tailored to the two main drum kit types. You can download them directly below:

1.  👉 **[Download GarageBandDrums.mpkmini3 (Acoustic Kit Preset)](https://raw.githubusercontent.com/bilalshirazi/akai-mpk-mini-garageband-drums/main/GarageBandDrums.mpkmini3)** (Right-click -> *Save Link As...*)
    *   *Best for: Acoustic kits like SoCal, Classic Rock, etc.*
    *   *Saves to: **Program Slot 1** (`GB DRUMS`)*
2.  👉 **[Download GarageBandBeats.mpkmini3 (Drum Machine Preset)](https://raw.githubusercontent.com/bilalshirazi/akai-mpk-mini-garageband-drums/main/GarageBandBeats.mpkmini3)** (Right-click -> *Save Link As...*)
    *   *Best for: Electronic kits like Classic Drum Machine (808), Trap Door, House, etc.*
    *   *Saves to: **Program Slot 2** (`GB BEATS`)*

*To switch between them in real-time, press and hold the physical **`Favorites`** button on your controller, then press **`Pad 1`** or **`Pad 2`**.*

---

## 🎨 Visual Drum Maps (Pads & Keys)

### 1. Acoustic Drum Kit Layout (GB DRUMS - Program 1)
*Optimized for acoustic playing, putting Kick, Snare, Closed Hat, and Open Hat on the bottom row, and Toms/Crash/Clap on the top row.*

![Akai MPK Mini MK3 Labeled Drum Map](mpk_mini_drum_map.png)

### 2. Electronic Drum Machine Layout (GB BEATS - Program 2)
*Optimized for electronic drum machines, putting Kick, Snare, Closed Hat, and Open Hat on the bottom row, and Rimshot, Clap, Cowbell, and Maracas on the top row.*

![iPad Drum Machine Map](mpk_mini_ipad_grid_map.png)

---

## 🛠️ The Problem

By default, the factory presets on the Akai MPK Mini MK3 split the drum kit across two pad banks (Bank A and Bank B):
- **Bank B** contained the lower drum elements (Kick, Snare, Closed Hi-Hat).
- **Bank A** (which is active by default when the controller powers on) only contained auxiliary elements (Toms, Crash, open hat, etc.).

This made playing standard beats impossible without constantly toggling between Bank A and Bank B. Having a dual-preset setup allows you to play either acoustic or electronic kits fully on a single bank without toggling.

---

## 🥁 Pad Layout Details

### Acoustic Preset (`GB DRUMS`) Layout:
- **Pad 1**: Kick (36) | **Pad 2**: Snare (38) | **Pad 3**: Closed Hat (42) | **Pad 4**: Open Hat (46)
- **Pad 5**: Floor Tom (41) | **Pad 6**: Hi-Mid Tom (48) | **Pad 7**: Crash Cymbal (49) | **Pad 8**: Clap (39)

### Drum Machine Preset (`GB BEATS`) Layout:
- **Pad 1**: Kick (36) | **Pad 2**: Snare (38) | **Pad 3**: Closed Hat (42) | **Pad 4**: Open Hat (46)
- **Pad 5**: Rimshot (37) | **Pad 6**: Hand Clap (39) | **Pad 7**: Cowbell (56) | **Pad 8**: Maracas (50)

---

## 🎹 Using the Keyboard Keys for Drums

To play drum parts using the actual keys on your keyboard, you must transpose the keyboard down so the keys fall into the drum range (MIDI Octave 2).
- **Setup**: Press the **`Octave Down`** button on your controller **once** (so that it lights or indicates **`OCT -1`**).

### How to Find the Keys on Your Keyboard
If you aren't familiar with musical note names (C, D, E, F, G, A, B), here is a simple way to find them on your MPK Mini's physical keys (starting from the far left):

*   **Key 1 (C)**: The far-left white key (located immediately to the left of the group of **2 black keys**).
*   **Key 2 (D)**: The white key directly between the group of **2 black keys**.
*   **Key 3 (E)**: The white key immediately to the right of the group of **2 black keys**.
*   **Key 4 (F)**: The white key immediately to the left of the group of **3 black keys**.
*   **Key 5 (G)**: The white key between the 1st and 2nd black keys in the group of **3 black keys**.
*   **Key 6 (A)**: The white key between the 2nd and 3rd black keys in the group of **3 black keys**.
*   **Key 7 (B)**: The white key immediately to the right of the group of **3 black keys**.

### Keyboard Key to Drum Map
- **The White Keys** (from left to right) will trigger:
  1. **Key 1 (C)**: Kick (36)
  2. **Key 2 (D)**: Snare (38)
  3. **Key 3 (E)**: Electric Snare (40)
  4. **Key 4 (F)**: Low Floor Tom (41)
  5. **Key 5 (G)**: Mid Floor Tom (43)
  6. **Key 6 (A)**: High Floor Tom (45)
  7. **Key 7 (B)**: Low-Mid Tom (47)
- **The Black Keys** (from left to right) will trigger:
  - **Key C# (between 1 & 2)**: Side Stick / Rimshot (37)
  - **Key D# (between 2 & 3)**: Hand Clap (39)
  - **Key F# (between 4 & 5)**: Closed Hi-Hat (42)
  - **Key G# (between 5 & 6)**: Pedal Hi-Hat (44)
  - **Key A# (between 6 & 7)**: Open Hi-Hat (46)

---

## 🎶 Classic Beats Practice Guide

Here is how to play 4 classic beats on your pads or keys.

### 1. The Classic Rock Backbeat (4/4)
- **Tempo**: 100 - 120 BPM
- **Instruments**: Kick, Snare, Closed Hi-Hat

| Count | 1 | & | 2 | & | 3 | & | 4 | & |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hi-Hat (Pad 3 / Key F#)** | X | X | X | X | X | X | X | X |
| **Snare (Pad 2 / Key 2)** | | | X | | | | X | |
| **Kick (Pad 1 / Key 1)** | X | | | | X | | | |

*   **How to play**: Keep a steady "tick-tick-tick" on the Hi-Hat. Tap the Kick on beats 1 and 3, and hit the Snare on beats 2 and 4.

---

### 2. Boom-Bap Hip-Hop Groove
- **Tempo**: 85 - 95 BPM
- **Instruments**: Kick, Snare, Closed Hi-Hat, Open Hi-Hat

| Count | 1 | & | 2 | & | 3 | & | 4 | & |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hi-Hats** | Closed | Closed | Closed | Closed | Closed | Closed | Closed | Open |
| **Snare (Pad 2 / Key 2)** | | | X | | | | X | |
| **Kick (Pad 1 / Key 1)** | X | X | | | | X | | |

*   **How to play**: Notice the double Kick hit at the beginning ("boom-boom-bap"). The Open Hi-Hat on the "&" of 4 creates a nice breathing effect leading back to the start.

---

### 3. Reggae "One Drop" Beat
- **Tempo**: 75 - 80 BPM
- **Instruments**: Kick, Rimshot (Key C# or Bank B Pad 3), Closed Hi-Hat

| Count | 1 | & | 2 | & | 3 | & | 4 | & |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hi-Hat (Pad 3 / Key F#)** | | X | | X | | X | | X |
| **Rimshot (Key C#)** | | | | | X | | | |
| **Kick (Pad 1 / Key 1)** | | | | | X | | | |

*   **How to play**: Play the Hi-Hat strictly on the offbeats (the "&" counts). Let beat 1 go by in silence, and land a heavy, unified strike on the Kick and Rimshot together on beat 3.

---

### 4. Drum & Bass / Jungle Beat
- **Tempo**: 160 - 175 BPM
- **Instruments**: Kick, Snare, Closed Hi-Hat, Open Hi-Hat

| Count | 1 | & | 2 | & | 3 | & | 4 | & |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hi-Hats** | Closed | | Closed | | Closed | | Closed | Open |
| **Snare (Pad 2 / Key 2)** | | | X | | | | X | (Ghost) |
| **Kick (Pad 1 / Key 1)** | X | | | X | | X | | |

*   **How to play**: Start slow! Once you get the syncopated kicks on the "&" of 2 and 3 down, speed it up to get that rolling jungle feel.

---

## 💡 Troubleshooting & Performance Tips

*   **Why Note 35 (B1) is Silent**: In the General MIDI specification, Note 35 is "Acoustic Bass Drum" and Note 36 is "Bass Drum 1". However, **GarageBand drum kits (both acoustic like SoCal and electronic like Classic Drum Machine) leave Note 35 completely unassigned/silent** and map the main Kick sound strictly to **Note 36 (C2)**! Akai's factory default preset had Bank B Pad 1 mapped to Note 35, which is why hitting it produced no sound. We have updated Bank B Pad 1 in both presets to **Note 36** so that Pad 1 triggers the Kick drum on both Bank A and Bank B.
*   **Bass Drum Triggering with Crash**: By default in GarageBand acoustic kits (like *SoCal*), hitting the Crash Cymbal (Pad 7 / note 49) will automatically trigger a Kick Drum (Bass Drum) sound at the same time to make the crash hit sound fuller. If you want the Crash Cymbal to play completely on its own, open **Track Settings > Recording** in GarageBand and toggle **"Bass Drum with Cymbal"** off.
*   **No Sound on Pads**: Double-check that you have loaded the program preset and selected it on your device. Press and hold the **`Favorites`** button and strike **`Pad 1`** (for Acoustic) or **`Pad 2`** (for Electronic) to activate the preset program slot. Also, verify that the **`Bank A/B`** button is glowing **Red** (Bank A).

---

## 📥 How to Import the Program Presets

1. **Close GarageBand** (to release the USB MIDI port).
2. Open the **MPK Mini 3 Program Editor** on your Mac.
3. Import **Program 1 (Acoustic Kit)**:
   * Select **File > Open Program...** and choose `GarageBandDrums.mpkmini3`.
   * In the program editor, select **Program 1** slot.
   * Click **File > Send Program...** (or click the **S** icon next to Program 1) to send it to the hardware.
4. Import **Program 2 (Drum Machine)**:
   * Select **File > Open Program...** and choose `GarageBandBeats.mpkmini3`.
   * In the program editor, select **Program 2** slot.
   * Click **File > Send Program...** (or click the **S** icon next to Program 2) to send it to the hardware.
5. On your keyboard: Hold **`Favorites`** and press **`Pad 1`** to play Acoustic drums, or **`Pad 2`** to play Electronic beats.

---

## 📂 Files in this Repository

*   **`GarageBandDrums.mpkmini3`**: The customized preset file for acoustic kits.
*   **`GarageBandBeats.mpkmini3`**: The customized preset file for electronic drum machines.
*   **`Garageband.mpkmini3`**: The original, unaltered factory default preset (kept for backup).
*   **`Untitled.mpkmini3`**: The original raw device program export.
*   **`mpk_mini_drum_map.png`**: Visual drum mapping schematic diagram for pads and keys (Acoustic).
*   **`mpk_mini_ipad_grid_map.png`**: Visual drum mapping diagram specifically for the iPad's 12-pad grid (Electronic).

---

## 📚 References & Learning Resources

- **YouTube Video Tutorial**: [How to Program Akai MPK for GarageBand Drums on iOS](https://www.youtube.com/watch?v=FZTibkal8d4) by Dark Roast Recording.
- **Jamstik Setup Guide**: [How To Make Beats in GarageBand](https://jamstik.com/blogs/jamstik/garageband-drum-mapping-and-jamstik-midi-mapping).
- **Wikipedia Reference**: [General MIDI Specification](https://en.wikipedia.org/wiki/General_MIDI#Percussion).
- **Apple Support Guide**: [Play the Drums in GarageBand for iPad](https://support.apple.com/en-euro/guide/garageband-ipad/chs392830c2/ipados).
