# Chordwave 🎹✨

**Chordwave** is a boutique-inspired, polyphonic virtual analog synthesizer built for the web. Featuring a cream-and-walnut hardware aesthetic, real-time Web Audio synthesis, interactive CSS rotary knobs & ADSR faders, live oscilloscope visualization, chord/arpeggiator modes, and full mobile responsiveness.

---

## Features
1. **Boutique Analog Design:** Cream-colored hardware chassis (`#F4F0EA`), dark walnut side panels (`#5C3A21`), matte black control panels, and a glowing orange power LED.
2. **Dual-Octave Precision Keybed:** Fully playable via mouse, touchscreens, and computer QWERTY keyboard shortcuts with dynamic octave shifting (`-` / `+`).
3. **Web Audio Polyphonic Engine:** Zero-latency audio synthesis supporting multiple simultaneous voices.
4. **Waveform Selectors:** Instant switching between **Saw**, **Square**, **Triangle**, and **Sine** waveforms.
5. **Interactive Rotary Knobs & ADSR Faders:**
   - **Filter Cutoff & Resonance (Q):** Shape tonal warmth and harmonic bite.
   - **ADSR Envelope (Attack, Decay, Sustain, Release):** Sculpt volume dynamics from snappy plucks to lush pads.
   - **Delay & Reverb:** Add spatial depth and convolution ambience.
6. **Play Modes:**
   - **Poly:** Standard polyphonic playing.
   - **Chord:** Single-key chord generation (`Major`, `Minor`, `7th`, `Sus4`).
   - **Arp:** Tempo-synced arpeggiator.
7. **Live Oscilloscope Visualizer:** OLED-style canvas oscilloscope driven by a Web Audio `AnalyserNode`.
8. **State Persistence:** Automatically saves your knob settings, waveforms, and play modes to browser `localStorage` across page refreshes.

---

## Running Locally
Simply clone or download this repository and open `index.html` in any modern web browser:
```bash
# Open index.html directly
start index.html
```

---

## Publishing with GitHub Pages

To publish Chordwave live on the web for free using GitHub Pages, follow these exact steps:

1. **Initialize Git Repository (if not already done):**
   ```bash
   git init
   git add index.html README.md
   git commit -m "Initial Chordwave synth release"
   ```

2. **Create a GitHub Repository:**
   - Go to [GitHub](https://github.com) and create a new public repository named `chordwave`.

3. **Push to GitHub:**
   ```bash
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/chordwave.git
   git push -u origin main
   ```

4. **Enable GitHub Pages:**
   - Go to your repository on GitHub -> **Settings** -> **Pages**.
   - Under **Build and deployment**, set **Source** to **Deploy from a branch**.
   - Select `main` branch and `/ (root)` folder, then click **Save**.
   - Your live synthesizer will be published at `https://YOUR_USERNAME.github.io/chordwave/` within a minute!

---

## 3-Minute Demo Script

### [0:00 - 0:45] Introduction & Visual Aesthetic
- **Action:** Open the webpage. Click the "Initialize Audio" banner.
- **Talking Points:** 
  > "Welcome to **Chordwave**, a boutique analog synthesizer designed entirely for the web. Notice the high-end hardware aesthetic—the warm cream chassis, genuine walnut wood side panels, and the glowing orange power LED. It looks and feels like physical studio gear."

### [0:45 - 1:45] Sound Design: Waveforms, Filter & ADSR
- **Action:** Switch waveforms between Saw and Square. Drag the Filter Cutoff and Resonance knobs. Adjust the ADSR faders (increase Attack for a pad, increase Release for a long tail).
- **Talking Points:**
  > "Under the hood, Chordwave runs on a custom Web Audio API engine. We can switch waveforms instantly, shape the lowpass filter cutoff and resonance for warmth, and use our vertical ADSR faders to sculpt the volume envelope—turning a sharp synth pluck into an ambient atmospheric swell."

### [1:45 - 2:30] Advanced Play Modes & Oscilloscope
- **Action:** Switch Play Mode to **Chord** (select 7th chord) and play a key. Switch to **Arp** and hold down a few keys. Point out the live OLED oscilloscope screen reacting to the audio.
- **Talking Points:**
  > "Chordwave goes beyond a simple keyboard. With **Chord Mode**, every single key plays a lush 7th or minor chord. Switch to **Arp Mode**, and holding keys triggers a tempo-synced arpeggiator. Watch the real-time OLED oscilloscope at the top—driven by an AnalyserNode, it renders our live audio waveform instantly."

### [2:30 - 3:00] Persistence & Closing
- **Action:** Refresh the page to demonstrate that state is preserved via `localStorage`. Play a final riff.
- **Talking Points:**
  > "Everything you adjust—from your favorite filter cutoff to your active arpeggiator mode—is automatically saved in your browser's local storage, ensuring your patch survives a page refresh. Chordwave brings professional tactile synthesis right to your browser. Thank you!"
