<div align="center">

# Cam-men

**Webcam studio for Windows: light, filters and background replacement, without sending your image to anyone.**

<sub>[Português](README.md) · **English**</sub>

<img src="docs/img/fundo.webp" alt="Cam-men window: presets on the left, the image in the center with a room background and, on the right, background and green screen controls" width="100%">

<sub>Illustrated character, used in place of a person. The interface is in Portuguese.</sub>

</div>

## What it does

- **Background:** blur it, or replace it with an image or a color, with or without a green screen. The cutout runs on your PC.
- **Image:** exposure, color, sharpness, noise reduction, skin and virtual light.
- **Presets:** Natural, Meeting, Studio, Cinema, Night, Retro and Black and white, plus the ones you save.
- **Framing:** zoom, position and an option to follow your face.
- **Output:** photo, video, a clean window to share and a virtual camera on Windows 11.

<details>
<summary><b>Filters previewed on your own image</b></summary>

<img src="docs/img/filtros.webp" alt="Color filter panel, each with a preview, and the Cinema look applied" width="100%">

</details>

<details>
<summary><b>Before and after</b></summary>

<img src="docs/img/antes.webp" alt="Image split in the middle: green screen on the left and studio background on the right" width="100%">

</details>

## Measurements

On a Radeon RX 580, at 720p, with a simulated camera:

| Feature | Time per frame |
| --- | --- |
| Adjustments and filters | 1.3 to 1.6 ms |
| Green screen | 1.8 ms |
| Cutout without a green screen | 23 ms |
| Everything on | 24 ms |

## What is still missing

- Testing with real cameras and inside Meet, Teams, Discord and OBS.
- Without a green screen, loose hair and spread fingers are the weak spot of the cutout.

## Privacy

The image is processed on your computer, and the app blocks its own connections to the internet. The camera only turns on when you click **Ligar** (Turn on).

## Availability

In development, with no public download. The source code is private. For your voice, see its sibling: [Vozen](https://github.com/yStaruck/vozen).
