# MPD218 presets for GarageBand

Out of the box, the MPD218 plays GarageBand's drums, but the layout makes no sense for playing. The snare sits on pad 3, the closed hi-hat on pad 7 and the open hi-hat on pad 11. You end up hunting for the beat instead of playing it.

Here are two presets that fix that:

- **GB Drums** (`GB-Drums.mpd218`): for acoustic kits like SoCal and the Classic Studio Kit. Goes in Preset Slot 1.
- **GB Beats** (`GB-Beats.mpd218`): for 808 kits. The pads match the 808 Flex screen on the iPad, so what you see is where it is. Goes in Preset Slot 2.

To switch between them, hold **Prog Select** and tap **pad 1** or **pad 2**.

**[Open the interactive pad map →](https://bilalshirazico.github.io/akai-garageband-drums/mpd218/pad-map.html)** Tap any drum to hear it, flip between the old layout and the new one, and play along with eight classic beats.

![GB Drums on the MPD218](mpd218_pad_map.png)

## GB Drums

Here's how it sits on the device, top row first:

| | | | | |
| :--- | :---: | :---: | :---: | :---: |
| **Top** | Crash | Crash | Ride | Ride bell |
| **Row 3** | High tom | Mid tom | Low tom | Rim shot |
| **Row 2** | Side stick | Clap | Pedal hi-hat | Closed hi-hat |
| **Bottom** | **Kick** | **Snare** | **Closed hi-hat** | **Open hi-hat** |

Your left hand rests on the kick and snare and your right on the hats, so you can play a groove without moving. The toms run high to low from left to right, like a real kit from the drum stool, so fills roll the way your hands expect.

A couple of pads are doubled on purpose. Pad 8 is a second closed hi-hat, so you can alternate two fingers on fast 16ths. Pad 14 is a second crash, because the iPad's Classic Studio Kit only has one.

Before the change, it looked like this:

![MPD218 factory layout](mpd218_factory_layout.png)

## GB Beats

The 808 Flex kit on the iPad has 12 sounds laid out in a grid, four across and three down. GB Beats copies that grid onto the bottom three rows of pads, so the bottom three rows below are exactly what you see on the iPad. The top row holds a few extras that other 808 kits use.

| | | | | |
| :--- | :---: | :---: | :---: | :---: |
| **Top (extras)** | Rim | Pedal hi-hat | Cowbell | FX 2 |
| **Row 3** | Crash | High tom | Zone FX | Ride |
| **Row 2** | Sub kick | Shaker | Closed hi-hat | Open hi-hat |
| **Bottom** | Kick | Snare | Clap | Snare 2 |

Pad 11 is each kit's own FX sound, so it sounds different on the Boutique 808 on the Mac. That's expected.

## Putting it on your MPD218

1. Close GarageBand, because it holds on to the USB connection.
2. Open the **MPD218 Editor** (free from Akai) and open `GB-Drums.mpd218`.
3. Send it to the device, into **Preset Slot 1**.
4. Do the same with `GB-Beats.mpd218`, into **Slot 2**.
5. On the MPD218, hold **Prog Select** and tap **pad 1** or **pad 2**.

On the iPad, plug the MPD218 into the USB-C port and open GarageBand's drums. If it won't power on, hold **Note Repeat** while you plug it in.

### Want the factory layout back?

The factory layout in Slot 1 just counts up from note 36, one pad at a time, so the MPD218 Editor can rebuild it for you:

1. Open `GB-Drums.mpd218` in the MPD218 Editor.
2. Choose **Tools → Auto Populate Tool**. Under **Pads**, tick **Type** and pick **Note**, then tick **Scale** and pick **Chromatic**.
3. Set **Start** to 36, select only bank **A**, and click **Apply**.
4. Do the same for bank **B** with Start at 52, and bank **C** with Start at 68.
5. Click **Send to Hardware**, pick preset 1, and click **Send**.

That covers Slot 1. If you want to keep what's in Slot 2, save it before you send GB Beats: choose **File → Load From Hardware**, click **Get** next to preset 2, then **File → Save As**.

## What the knobs and buttons do

- **Pads** play the drums, softer or louder depending on how hard you hit.
- **Prog Select + a pad** loads the preset in that slot.
- **Pad Bank** switches to banks B and C. Bank B has extra percussion like bongos, congas, a tambourine and woodblocks. I haven't tested Bank B on every kit yet.
- **Full Level** makes every hit full volume. Keep it off if you want soft notes to stay soft.
- **Note Repeat** is the fun one. Hold it with a pad and the pad keeps playing in time, which gives you instant hi-hat rolls.
- **NR Config + a pad** sets how Note Repeat behaves:
  - pads 1-8 set the speed (1/4 to 1/32 notes, with triplets on 5-8)
  - pads 9-14 add swing
  - leave pad 15 (Ext Clock) off
  - tap pad 16 three times to set the tempo
- **The six knobs** don't do anything in GarageBand on their own, because GarageBand has no way to learn them. A small controller script could link them to GarageBand's Smart Controls on the Mac, and someone has [already done this for the MPK mini](https://github.com/anttikekki/akai-mpk-mini-mk2-garageband-midi-controller-script). It isn't built for the MPD218 yet.

## How I tested it

I hit every pad on four kits and listened: SoCal and Boutique 808 on the Mac, and the Classic Studio Kit and 808 Flex on the iPad. A small listener program also read the notes straight off the MPD218 to make sure each pad sends what it should. Every pad plays something on every kit.

A few things I learned along the way:

- **Not every kit has every drum.** The iPad's Classic Studio Kit has no clap or cowbell, so the clap pad plays a rim shot there. An early version of these presets had three pads that were silent on that kit, which is why they're laid out the way they are now.
- **Some notes play the same drum.** On SoCal, 48 and 50 both play the high tom. On 808 Flex, the high tom only answers to 50.
- **808 kits have no ride bell.** Pad 16 plays a tom-like sound there instead.

## Files

- `GB-Drums.mpd218` and `GB-Beats.mpd218`: the two presets.
- `pad-map.html`: the interactive pad map (also [online](https://bilalshirazico.github.io/akai-garageband-drums/mpd218/pad-map.html)).
- `mpd218_pad_map.png` and `mpd218_factory_layout.png`: the pictures above.

For the curious: a `.mpd218` file is a single MIDI SysEx message. Each of the 48 pads takes 8 bytes starting at offset `0x14`, with the note number in the third byte. The preset name is 8 characters at offset `0x08`.
