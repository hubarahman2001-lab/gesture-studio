# Gesture Studio

**Live → [hubarahman2001-lab.github.io/gesture-studio](https://hubarahman2001-lab.github.io/gesture-studio/)**

More of my work → [hubarahman2001-lab.github.io/portfolio](https://hubarahman2001-lab.github.io/portfolio/)

Twelve small spells you cast with your hands, in one page. Open it, pick one, allow the camera and hold your hand up.

| Mode | How it works |
| --- | --- |
| **The Tree** | A glowing tree made of tiny characters, built step by step: show your palm to grow it, draw circles with one finger to light it row by row, snap your fingers for the star (snap again for ornaments), show both palms for rainbow lights and a present, make a heart for a reindeer, wave for sparkles. A Start over button clears it. The camera sits in a small window in the corner. |
| **Fog Mirror** | Your camera becomes a bathroom mirror. Blow into the microphone (or hold the Breathe button / space bar) to fog it up, wipe it clear with an open palm, write with one finger. Drips run down where you wipe. |
| **Spirit Orb** | Hold both palms up, facing each other, and a spinning orb of light forms between them. Move your hands apart to make it bigger, close your fists or clap to release it in a burst. Three colour themes. |
| **Frame Window** | Make a frame with both hands, each hand an L (index finger and thumb out, other fingers curled), one low-left and one high-right. Inside the frame the camera turns into a cartoon face, comic dots, pixels, neon or glitch. Snap to switch look. No camera: drag a box with the mouse. |
| **Air Piano** | A two-octave piano glows along the bottom of the screen. Touch the keys with your fingertips (up to ten at once) to play notes and chords; keys light up with beams, ripples and sparks. Four sounds: Grand, Glass, Pluck, Synth. Snap or tap the sound button to change. No camera: click and drag across the keys. |
| **Finger Garden** | Hold your fingers up and a flower blooms on every extended fingertip, growing a stem from the ground. Pinch to plant a flower that stays; make a fist to clear the garden in a burst of petals. Butterflies drift to the blooms. No camera: hold the mouse to bloom, double-click to plant, right-click to clear. |
| **Air Drawing Wall** | Point one finger and write on a glowing wall. Four brushes: neon, rainbow, chalk and ember. Snap to switch brush, make a fist to wipe the wall clean. No camera: drag the mouse, right-click to wipe. |
| **Mood Effects** | Your hand changes the scene around you, like the webcam effect reels. Fist: a glass of lemonade and lemons raining down. Open palm: soft clouds drift around your hand. Peace sign: a burst of sparkles from your fingertips. One finger: light snow. No camera: hold the mouse button and tap the pill to switch effect. |
| **Liquid Hands** | Glowing liquid that follows your hands. Open palm: pour and stir. Pinch: a steady stream. Fist: pull it into a ball, open your hand to burst it. The pill switches colours (Ocean, Ember, Aurora). |
| **Flying Swords** | Five glowing swords circle your hand. Point, or flick your hand fast, to fire them in a fan; they fly back to you. A fist pulls them in tight and spins them faster. The pill switches the glow (Ice, Gold, Rose). |
| **Hologram Hand** | A sci-fi scanner locks onto your hands: rotating rings, glowing joints and live readouts. Open palm sweeps a radar, pinch locks on, a fist raises a hex shield. The pill switches colour (Cyan, Amber, Magenta). |
| **Koi Pond** | A pond full of koi. They swim up to an open hand and follow it, scatter if you move fast, and gather when you point to drop food. |
| **Ink Water** | Black, indigo and red ink floating on wet paper. Point to draw, wave a palm to stir, make a fist to splash a drop, pinch to change ink. Mouse: drag, right-click, double-click. |

**Scan my hands** (on the first page): hold each gesture for two seconds (open palm, fist, point, snap position, heart) and the tracking tunes itself to your hands. The scan is saved on your device, and every game shows a live "Seeing:" label so you can tell which gesture it reads.

No camera? The mouse stands in for a hand: hold the button to grow the tree, keys L (lights), S (star), P (palms), H (heart), W (wave); hold the button to wipe the mirror or hold the orb.

## Private by design

Hand tracking runs in your browser (MediaPipe Hands). Nothing from the camera or microphone is recorded or sent anywhere.

## Run it

Open `index.html` from any web server (camera access needs `https://` or `localhost`). Plain HTML, CSS and JavaScript, no build step.

## Copyright

© 2026 Huba Rahman. All rights reserved. Do not copy, reuse or sell.

This is not open source. See [LICENSE](LICENSE).

## Fonts
Instrument Serif and JetBrains Mono are bundled in `fonts/` under their own open font licences (see the LICENSE files there); no font is loaded from the internet.

## Design resources used
Checked on 10 Dec 2026 against the free design skills saved in the tool book, read in full: Emil Kowalski's animation review rules (strong ease-out curves, no animation from scale 0, no ease-in on UI, press scale 0.97, reduced motion respected) and Charles' design-principles floors (44px touch targets, 12px minimum text, 16px inputs, hover effects only on real pointers, visible focus, pinch-zoom never locked). Plus the house rules in RULEBOOK.md: drawn SVG icons instead of emoji, self-hosted fonts, its own look.
