# FM Synthesis

A browser-based FM (Frequency Modulation) synthesiser built as a single-file HTML application using the Web Audio API.

## Features

### Two Synthesis Modes

**2-Operator (Chowning-style)**
- Carrier and modulator oscillators with adjustable frequency ratios
- Modulation index control (0-20)
- 12 preset C:M ratio buttons (1:1, 1:2, 1:3, 2:1, 3:1, 1:1.41, etc.)

**4-Operator (DX7-style)**
- Four independent operators, each with frequency ratio, level, detune, and feedback controls
- Per-operator ADSR envelope with visual editor and draggable breakpoints
- 8 classic algorithm topologies displayed as interactive SVG diagrams:
  1. Serial chain (4-3-2-1)
  2. Branch (3-2-1 + 4-1)
  3. Y-Mix (4-3-1 + 2-1)
  4. Stack (4,3-2-1)
  5. Twin pairs (4-3, 2-1)
  6. Hub (4 modulates 1,2,3)
  7. Dual (3-1, 4-2)
  8. Parallel (all additive)

### Presets (22 total)

Electric Piano, FM Brass, Bell, Tubular Bell, FM Bass, Slap Bass, Organ, Strings Pad, Marimba, Vibraphone, Clavinet, Harmonica, Synth Lead, Choir/Voice, Kalimba, Steel Drum, Glockenspiel, Koto, Pluck, Wobble Bass, Crystal, Metallic.

### Keyboard

- 3-octave on-screen piano keyboard (C3-B5) with velocity sensitivity (click position)
- Computer keyboard mapping: Z-M for lower octave, Q-P for upper octave
- 8-voice polyphony

### Visualisation

- Real-time oscilloscope (time domain waveform)
- Real-time FFT spectrum analyser

## Usage

Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari). Click anywhere or press a key to initialise the audio engine.

## Technical Details

- Pure vanilla JavaScript, HTML5, and CSS
- Web Audio API for synthesis (OscillatorNode-based FM)
- HTML5 Canvas for oscilloscope and spectrum visualisation
- SVG for algorithm routing diagrams
- No external dependencies (except Google Fonts: DM Sans + JetBrains Mono)
