# Gesture Studio

**Live → [hubarahman2001-lab.github.io/gesture-studio](https://hubarahman2001-lab.github.io/gesture-studio/)**

More of my work → [hubarahman2001-lab.github.io/portfolio](https://hubarahman2001-lab.github.io/portfolio/)

Eleven small spells you cast with your hands, in one page. Open it, pick one, allow the camera and hold your hand up.

| Mode | How it works |
| --- | --- |
| **The Tree** | A glowing tree made of tiny characters, built step by step: show your palm to grow it, draw circles with one finger to light it row by row, show a peace sign for the star (again for ornaments), show both palms for rainbow lights and a present, make a heart for a reindeer, wave for sparkles. A Start over button clears it. The camera sits in a small window in the corner. |
| **Fog Mirror** | Your camera becomes a bathroom mirror. Blow into the microphone (or hold the Breathe button / space bar) to fog it up, wipe it clear with an open palm, write with one finger. Drips run down where you wipe. |
| **Spirit Orb** | Hold both palms up, facing each other, and a spinning orb of light forms between them. Move your hands apart to make it bigger, close your fists or clap to release it in a burst. Three colour themes. |
| **Finger Garden** | Hold your fingers up and a flower blooms on every extended fingertip. Bend a finger and its flower lets go, falls to the ground, lands with a soft bell note and grows a stem and leaves. Make a fist to clear the garden in a burst of petals. Butterflies drift to the blooms. No camera: hold the mouse to bloom, then drag down. |
| **Air Drawing Wall** | Point one finger and write on a glowing wall. Four brushes: neon, rainbow, chalk and ember. Snap to switch brush, make a fist to wipe the wall clean. No camera: drag the mouse, right-click to wipe. |
| **Mood Effects** | Your hand changes the scene around you, like the webcam effect reels. Fist: a glass of lemonade and lemons raining down. Open palm: soft clouds drift around your hand. Peace sign: a burst of sparkles from your fingertips. One finger: light snow. No camera: hold the mouse button and tap the pill to switch effect. |
| **Liquid Hands** | Glowing liquid that follows your hands. Open palm: pour and stir. Point: a steady stream from your fingertip. Fist: pull it into a ball, open your hand to burst it. The pill switches colours (Ocean, Ember, Aurora). |
| **Flying Swords** | A storm of 33 detailed glowing swords circles your hand in three tilted rings. Flick your hand fast to throw them all in a fan; point and they stream out one by one; squeeze a fist to pull them into a tight spinning ball, open it to blow them apart. They fly back on their own. The pill switches the glow (Ice, Gold, Rose, Violet). |
| **Hologram Hand** | Your hand becomes a see-through hologram: glowing bones, hex joints, colour-split edges, scan lines, a projector at the wrist and a live readout panel. Open palm sweeps a radar, point locks on with a reticle, a fist raises a hex shield. The pill switches colour (Cyan, Amber, Magenta). |
| **Koi Pond** | A lotus pond with seven different koi (each with its own size, pattern and temper), frogs that croak and hop between pads, a dragonfly, floating petals and moving light on the water. Bold koi follow an open palm and shy ones keep away; point to drop food (point at a frog and it croaks); make a fist to splash and scatter them. Your camera picture is hidden; the camera button shows it in a corner. |
| **Ink Water** | Black, indigo and red ink floating on wet paper. Point to draw (the ink stays in sharp lines, so you can draw a face), touch the water with an open hand to swirl it, make a fist to splash a drop, show a peace sign to change ink. Mouse: drag, right-click, double-click. |
| **Shadow Play** | Step out of the picture so it learns the room, step back in and you become a paper-cut shadow on a lamp-lit screen. Glowing lanterns fall, bounce off you and ride on your arms; make a fist for a burst. No AI: it compares the live picture with the empty room. Mouse: your cursor is the shadow, click for a burst. |
| **Light Painting** | Point a finger and draw glowing light in the air, like a long-exposure photo. The trail changes colour, glows and slowly fades. Open palm: sparks. Fist: flash and clear. Peace sign: change the colours. Mouse: hold the button and move. |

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
