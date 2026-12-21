# Fiber Optic LED Lamp with WS2812B and Arduino Pro Mini

![Photo of the finished fiber optic lamp: a square printed frame on its base, with glowing side-glow fiber strands crossing the opening](images/cover.jpg)

A square lamp you print, with 32 addressable LEDs hidden in the frame and 16 strands of side-glow optical fiber that cross the opening and glow along their length. An Arduino Pro Mini runs the light: one button switches between solid colors (with an optional slow breathing effect), moving color palettes and animated effects. A long press saves your choice and puts the lamp to sleep; the next press wakes it.

Remix of [Fiber Optic LED Lamp](https://www.instructables.com/Fiber-Optic-LED-Lamp/) by andrei.erdei, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The sketch the guide loads is the author's, unchanged, in `source/upstream/github/` (four files: `Fiber_Optic_LED_Lamp.ino`, `effect_mode.h`, `palette_mode.h`, `solid_color_mode.h`). It compiles for the Arduino Pro Mini (ATmega328P, 5 V, 16 MHz) with FastLED 3.6.0 and MultiButton 1.3.0, but Hawkridge has not yet run it on a physical build. The 4 print files are in `print-files/`. The original files are in `source/upstream/`: the STL files in `files/`, the sketch in `github/` and the author's step photos in `images/`.

This is a square bedside lamp. Four short pieces of WS2812B LED strip (8 LEDs each, 32 in total) sit inside the printed
frame, one piece per side. Each LED shines into a small hole, and 16 strands of side-glow optical fiber run from hole to
hole across the opening, so the whole strand glows in the color of the LEDs at its ends. An Arduino Pro Mini in the base
runs the light and one push button controls it.

Plan a weekend: most of the time is printing. You need a 3D printer with a bed of at least 220 x 220 mm (the frame is
200 x 216.5 mm), basic soldering and a computer with the Arduino IDE.

### What you need

- The printed parts (section 2): about 260 g of PLA. A dark frame hides light leaks best.
- Everything in the Bill of Material: 3 mm side-glow fiber (5 m), a 1 m WS2812B strip with 60 LEDs per meter (bare
  IP30 type, no silicone sleeve), an Arduino Pro Mini 5 V / 16 MHz, an FT232RL USB to serial adapter for uploading, a
  12 x 12 x 7.3 mm push button, a female 5.5 x 2.1 mm DC lead, a 5 V plug-in adapter with a 5.5 x 2.1 mm plug, thin
  silicone wire, heat shrink and PLA.
- Tools: soldering iron, mini hot glue gun, wire stripper and flush cutters.

The original build used a 5.5 x 2.5 mm plug and lead. This guide uses 5.5 x 2.1 mm for both, which is the common US
size; the only rule is that the lead and the adapter plug match.

### 1. Load the sketch onto the Pro Mini

The Pro Mini has no USB port, so it is programmed through the FT232RL adapter. Do this on the bench before anything is
glued in.

1. Install the Arduino IDE. In Boards Manager install "Arduino AVR Boards". In Library Manager install **FastLED
   version 3.6.0** (choose the version in the drop-down) and **MultiButton version 1.3.0** by Martin Poelstra (it
   provides `PinButton.h`). The sketch does not compile with current FastLED 3.10; 3.6.0 works.
2. From this repository (folder `source/upstream/github/`) download the four sketch files (`Fiber_Optic_LED_Lamp.ino`, `effect_mode.h`,
   `palette_mode.h`, `solid_color_mode.h`) into one folder named `Fiber_Optic_LED_Lamp`.
3. Solder the 6-pin header to the programming end of the Pro Mini (pins GND, GND, VCC, RXI, TXO, DTR).
4. Set the adapter's jumper to **5 V**. Connect adapter to Pro Mini: GND to GND, VCC to VCC, TX to RXI, RX to TXO,
   DTR to DTR. On most adapters the pins line up when the two boards face each other.
5. In the IDE choose board "Arduino Pro or Pro Mini", processor "ATmega328P (5V, 16 MHz)" and the adapter's port.

**First upload (sets up the memory).** A new Pro Mini has blank memory, and the sketch reads its saved mode and colors
from that memory at start. Open `Fiber_Optic_LED_Lamp.ino` and find the four lines in `setup()` that begin with
`//	EEPROM.update(` (the first one ends with "at first run uncomment this for lines for initializing the eeprom data").
Remove the `//` at the start of those four lines and upload.

**Second upload (normal use).** Put the `//` back on the same four lines and upload again. Without this second upload
the lamp would reset its settings to the first mode every time it powers up.

### 2. Print the parts

PLA, 0.2 mm layers, 3 walls, 15-20 % infill. The file names are the ones in the download.

| File | Print | Notes |
|---|---|---|
| Body - Fiber Optic LED Lamp.stl | 1 | Square frame with the LED channel and 32 fiber holes. Needs a 220 mm bed. |
| Cover - Fiber Optic LED Lamp.stl | 1 | Flat square ring that closes the open side of the LED channel |
| Support - Fiber Optic LED Lamp.stl | 1 | Base: holds the frame, the Pro Mini and the button |
| Pin - Fiber Optic LED Lamp.stl | 1 | Push pin between the base wall and the button |

The original lamp has a dark frame and a light grey base; any colors work.

### 3. Prepare the LED strip

1. Cut four pieces of 8 LEDs from the strip. Cut only across the copper pads between two LEDs.
2. Note the arrows on the strip: data flows in the direction of the arrows. Each piece has a DIN end and a DOUT end.
3. Lay the four pieces out in the order they will sit in the frame (one per side, going round the square). Join them
   with short lengths of the 26 AWG wire: 5 V to 5 V, GND to GND, and DOUT of one piece to DIN of the next. Leave
   the DIN end of the first piece free; this is where the Pro Mini connects. Cover every joint with heat shrink.
4. Make the links long enough to turn the corners of the frame. Lay the chain in the frame before you solder the last
   link to check the lengths.
5. Test the chain before it goes in: connect it to the Pro Mini as in section 5 and power it. All 32 LEDs should light.

### 4. Fit the strip and the fiber

1. The frame has a narrow channel (about 3.5 mm wide) behind the inner wall, with 8 small holes through the inner wall
   on each side. Each LED has to sit right behind one hole, facing it. This is why the strip must be the bare IP30
   type: a silicone-sleeved strip does not fit the channel.
2. Push a few short ends of fiber through the holes from the inside of the frame. They act as guides.
3. Peel the backing of one strip piece a little at a time and press the strip onto the channel wall, LEDs facing the
   holes, using the fiber guides to line up each LED with its hole. Do the same for the other three pieces, so the
   chain runs round the frame. Bring the free DIN end and the power wires out at the bottom, where the frame meets the
   base.
4. Cut the fiber with the flush cutters (or a sharp blade) as square as you can; a square end takes the most light.
5. Each strand joins two holes that sit at the same distance from the frame corner: 8 strands run between the top and
   bottom rows and 8 between the left and right rows, curving and crossing as in the original article's photos. Cut each strand a few
   centimeters longer than the gap, push both ends into their holes until they touch the LED, and trim if a strand
   bows too much. Plan for about 5 m of fiber in total.
6. When all 16 strands are in, put a small dot of hot glue at any hole where a strand is loose. Then fit the cover (a
   flat square ring) over the open side of the channel and fix it with a few dots of hot glue.

### 5. Wire the electronics

The circuit has no other parts: the strip, the button and the power lead connect straight to the Pro Mini.

| From | To | Notes |
|---|---|---|
| Strip DIN (first piece) | Pro Mini D5 | Data. Use the 26 AWG wire. |
| Strip 5 V | Pro Mini VCC | Also to the red wire of the DC lead |
| Strip GND | Pro Mini GND | Also to the black wire of the DC lead |
| Button, one leg | Pro Mini D2 | Use two diagonal legs of the button |
| Button, diagonal leg | Pro Mini GND | No resistor needed: the sketch uses the internal pull-up |
| DC lead + | Pro Mini VCC | 5 V in. Do not use the RAW pin. |
| DC lead - | Pro Mini GND | |

Check the polarity of the DC lead with the adapter plugged in before you connect it (most leads use red or a white
stripe for +, the center pin of the plug). The lamp runs only on 5 V: never connect a 9 V or 12 V adapter.

### 6. Assemble the base

The base is open underneath; all of the following is done with the base upside down.

1. Push the printed pin through the small hole (4.2 mm) in the front wall of the base from the outside. Glue the button
   in the small holder behind it so the pin presses the button. Test that the button clicks when you push the pin.
2. Place the Pro Mini on the floor of the base, over its rectangular pocket, and fix it with a little hot glue.
3. Set the frame in the slot on top of the base and fix its two legs inside the base with plenty of hot glue; the frame
   is heavy at the top.
4. Run the DC lead out under the back edge of the base and put a blob of hot glue on it inside, so a pull on the lead
   does not reach the solder joints.

### 7. Use the lamp

Plug in the adapter. The lamp starts in the mode it last saved.

| Button | What it does |
|---|---|
| Single click | Next color (solid mode), next palette (palette mode) or next effect (effects mode) |
| Double click | Next mode: solid colors, then palettes, then effects |
| Long press | Saves the mode and settings, turns the LEDs off and puts the lamp to sleep |
| Press while asleep | Wakes the lamp |

Solid mode has 9 colors, each in a steady and a slow "breathing" version (they alternate as you click). The lamp draws
up to about 0.4 A when lit and about 30 mA asleep, as measured by the original builder, so a 1 A or larger adapter is
plenty. The settings are saved only on a long press.

### Troubleshooting

- **Upload fails ("not in sync").** Check that the board is set to ATmega328P 5 V 16 MHz, that TX goes to RXI and RX
  to TXO, and that DTR is connected (it resets the board for the upload).
- **Compile errors about `CRGB`.** A newer FastLED is installed. Install version 3.6.0 in the Library Manager.
- **Nothing lights, or the effects mode shows nothing after a fresh upload.** The first upload with the memory lines
  enabled was skipped. Do the two uploads in section 1.
- **Only the first piece lights.** A link between pieces is broken or joins DOUT to DOUT. Check the arrows.
- **Wrong colors (red and green swapped).** The strip is not a GRB WS2812B type. Use the strip in the Bill of Material.
- **A strand is dim.** Its end is cut at an angle or does not reach the LED. Re-cut square and push it in fully.
- **The button does nothing.** Use two diagonal legs of the button; two legs on the same side are always connected.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-fiber-optic-led-lamp/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=fiber-optic-led-lamp)
- [Bill of Material (PDF)](docs/Fiber%20Optic%20LED%20Lamp%20with%20WS2812B%20and%20Arduino%20Pro%20Mini%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Fiber%20Optic%20LED%20Lamp%20with%20WS2812B%20and%20Arduino%20Pro%20Mini%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 4 print files (STL): lamp body, cover, support (base) and button pin, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructables, published 2021-01-28, last modified 2023-01-27`): the STL files in `files/` and the author's step photos in `images/`; and in `github/` the author's Arduino sketch from https://github.com/ancalex/Fiber-Optic-LED-Lamp at commit ced0ddc, unchanged, with its GPL-3.0 `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifests with hashes, the Instructable record and the licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: andrei.erdei, Fiber Optic LED Lamp - https://www.instructables.com/Fiber-Optic-LED-Lamp/ (`Instructables, published 2021-01-28, last modified 2023-01-27`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, Fiber Optic LED Lamp, with its print files and photos, was published by andrei.erdei under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt` and `docs/upstream-instructable.json`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms. The Arduino sketch in `source/upstream/github/` is mirrored unchanged from https://github.com/ancalex/Fiber-Optic-LED-Lamp under its own licence, GPL-3.0.

Changes in this repository: pinned library versions that still compile (FastLED 3.6.0, MultiButton 1.3.0), a two-step first upload that sets up the settings memory, the button functions as the sketch implements them, a Bill of Material with US-available parts and a rewritten build guide. Print files and sketch unchanged.
