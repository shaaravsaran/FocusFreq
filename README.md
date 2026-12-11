# FocusFreq — Guided Acoustic Sanctuary

A calm, single-file psychoacoustic sound and brainwave studio built with the browser's **Web Audio API**, custom **SVG** artwork, and an interactive **HTML5 `<canvas>`** field—running completely in the browser with zero external audio files or backend servers.

## What It Does

* **Goal-First Acoustic States & Hovering Marquee:** Switch between six curated states (*Calm Deep Focus*, *Creative Flow*, *Unwind & De-Stress*, *Deep Rest & Sleep*, *Morning Clarity*, and *Sensory Reset*) via a continuous horizontal scrolling marquee with scenic SVG artwork behind each card. Hovering pauses and elevates a card, while mouse-wheel scrolling, click-and-drag panning, **Pause/Resume Scroll**, and **← Prev / Next →** buttons let you navigate effortlessly.
* **Pleasant, Low-Fatigue Sound Synthesis:** Built around warm soundscapes rather than harsh tones:
  * Cello-register carrier frequencies (`136–216 Hz`) with subtle binaural beat differentials or speaker-friendly gentle isochronic swells.
  * Seamless 12-second overlap-add **Brown**, **Pink**, and **Soft White** noise layers.
  * Soft rain droplets, gentle LFO-modulated breeze, and a slow-breathing 3-voice harmonic fifth pad.
  * A procedural **2.4-second stereo room reverb** and **Master Velvet** filtering/compression chain with smooth gain ramping (`setTargetAtTime`) so sliders and state switches don't pop or jar.
* **Guided Visuals, Focus Timer & Saved Mixes:** Includes an interactive breathing halo (*Acoustic Sync*, *4-7-8*, and *Box Focus*), a session timer with a synthesized chime, a cursor- and audio-reactive ambient background field (toggleable on/off), plain-English coaching on what each parameter helps with, and local `localStorage` saving for custom mixes and Light/Dark themes.

## How to Run

1. Save the single-file app as `index.html`.
2. Open `index.html` directly in any modern desktop or mobile browser (Chrome, Safari, Firefox, Edge)—no build step or local server required.
3. Put on headphones if you want to experience the stereo binaural beat separation, or use speakers with gentle isochronic/ambient layers.

## Tech Stack

* **HTML5, CSS3 & Vanilla JavaScript** (single-file architecture)
* **Web Audio API** (`AudioContext`, `ConvolverNode` impulse response, `BiquadFilterNode`, `DynamicsCompressorNode`, `GainNode`, `OscillatorNode`, `StereoPannerNode`)
* **SVG & HTML5 `<canvas>`** for the state marquee artwork, breathing visualizer, and reactive ambient field
* **Google Fonts** (*Cormorant Garamond*, *Cinzel*, *Plus Jakarta Sans*, *JetBrains Mono*) with `localStorage` persistence for theme and saved mixes
