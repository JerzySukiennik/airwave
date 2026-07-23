# Airwave

Camera-controlled theremin for the browser — play music with your hands, mouth and eyes. No touch, no MIDI, just a webcam.

**Live:** https://jerzysukiennik.github.io/airwave

## Controls

| Gesture | Effect |
|---|---|
| Right hand height | Pitch (snapped to pentatonic scale) |
| Right hand fist closure | Tone morph (soft → hard waveform) |
| Pinch (thumb + index) | Vibrato depth |
| Left hand height | Volume |
| Left hand fingers 1–5 | Octave |
| Thumb out sideways, hold 1s | Next instrument preset |
| Open mouth | Wah filter sweep |
| Long deliberate blink | Echo/reverb burst |
| Keys 1–4 / preset bar | Switch preset directly |

Presets: **Dream** (pad + reverb), **Theremin** (sci-fi sine), **Organ**, **Bass**.

## Tech

Single-file HTML, no build. MediaPipe Tasks Vision (HandLandmarker + FaceLandmarker blendshapes) for tracking, Tone.js for synthesis. Desktop only.

Run locally: open `index.html` in a browser (or any static server) and allow camera access.
