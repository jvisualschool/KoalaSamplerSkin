# Koala Sampler Skins for 13-inch iPad

Five hardware-inspired backgrounds for Koala Sampler. Designed for the **13-inch iPad Pro (M4)** in **full-screen portrait**, each skin is a **2064 × 2752 px PNG**.

**[Download all five skins (.zip)](https://github.com/jvisualschool/KoalaSamplerSkin/releases/latest/download/Koala-Sampler-Skins-iPad-13.zip)** | [한국어 README](README.ko.md)

![Five portrait skins, from the gray and orange EP-133 to the silver Syntakt e25](images/five-ipad-skins.jpg)

## Choose a skin

The skins appear from left to right in the same order as the table.

| Instrument | Details to look for | Original PNG |
| --- | --- | --- |
| Teenage Engineering EP-133 K.O. II | Gray case, orange controls and a segmented display | [EP-133](https://raw.githubusercontent.com/jvisualschool/KoalaSamplerSkin/main/skins/EP-133.png) |
| Akai MPC Sample | Ivory faceplate, speaker grille and a waveform display | [MPC Sample](https://raw.githubusercontent.com/jvisualschool/KoalaSamplerSkin/main/skins/MPC-Sample.png) |
| Akai MPC One+ | Red enclosure and black pads with white numbers | [MPC One+](https://raw.githubusercontent.com/jvisualschool/KoalaSamplerSkin/main/skins/MPC-One-Plus.png) |
| Torso Electronics S-4 | Charcoal panel, silver-gray controls and color-coded pad lights | [Torso S-4](https://raw.githubusercontent.com/jvisualschool/KoalaSamplerSkin/main/skins/Torso-S4.png) |
| Elektron Syntakt e25 Remix Edition | Brushed silver panel, gray keycaps and red accents | [Syntakt e25](https://raw.githubusercontent.com/jvisualschool/KoalaSamplerSkin/main/skins/Syntakt-e25.png) |

## How to use a skin

1. On your iPad, open one of the original PNGs above and save it to **Photos**. If you downloaded the ZIP, tap it in **Files** to unpack it, open the PNG you want, then tap **Share → Save Image**.
2. Hold the iPad in portrait and open Koala full screen. Go to **Menu → Settings → Extras → Background → Choose** and select the image.
3. Set **Background Effect → None** to keep the artwork aligned. Open **Sample** or **Sequence** to play the 4 × 4 pad grid.

The knobs, LEDs and small hardware displays are part of the artwork. Koala draws its own controls, sample waveforms and effects over the background. [Koala’s tablet settings guide](https://manual.koalasampler.com/tablet/8-settings/)

## What is Koala Sampler?

Koala Sampler is a music app by Elf Audio. Record a sound through the microphone or import a clip, trim it, and play it from a pad. You can record the order of your pad hits as a beat, then add effects while it plays. [Koala Sampler](https://koalasampler.com/)

## Why I made these

I wanted to open Koala on my iPad and recognize the hardware before playing a single pad. The orange knob on the EP-133 and the finish on the silver Syntakt do a lot of that work. I kept those details and moved the hardware controls around Koala’s playing surface, so a beat can be played in the same place on all five skins.

## How I made them

### From the hardware to a portrait layout

I modeled each instrument from front-panel photos in Blender, then built a second layout around Koala’s screen. In the EP-133 study below, the hardware model is on the left. On the right, the speaker and display still identify the instrument, while the lower half now fits Koala’s sixteen pads. [See all five hardware models](images/hardware-fronts.jpg)

![Two Blender models of the EP-133 side by side, showing the original front-panel layout and the portrait adaptation](images/ep-133-blender-study.jpg)

### Making the pads readable

I drew the numbers 1–16 and the little play triangles as curves in Blender. Each number sits at the upper right of its keycap and each triangle at the lower left. I rendered the finished panels straight on with an orthographic camera so the rows stay parallel to Koala’s pad grid.

![The numbered MPC One+ grid and close-ups of the printed pad markings on the other four finishes](images/numbered-pads.jpg)

### Checking the fit against Koala

I overlaid captures of **Sample**, **Sequence** and **Perform** on each render to check the pad centers, the eight sequence slots and the effects area. The rows below show those three overlays in order.

![A fit study with Koala’s Sample, Sequence and Perform screens in three rows across all five skins](images/koala-fit-study.jpg)
