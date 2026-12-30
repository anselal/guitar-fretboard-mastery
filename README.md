# Fretboard Master Studio

An all-in-one, offline-ready interactive guitar learning studio packed into a single HTML file—zero frameworks, zero build step, and zero backend. Built for both English note names (`C–B`) and Greek solfège (`Ντο–Σι`), with synthesized Web Audio playback and private local progress tracking.

**Live App:** [anselal.github.io/guitar-fretboard-mastery](https://anselal.github.io/guitar-fretboard-mastery/)

---

## Key Features

### 1. Dashboard & Daily Routine
- **10-Minute Practice Routine Timer** split into three phases: Tune & Warm Up (2 min), Fretboard Note Drill (4 min), and 1-Minute Chord Changes (4 min).
- **Live Progress Overview:** Practice streak, quiz accuracy/best streak/60s sprint PB, 1-minute chord change PB, ear training accuracy, guides completed (`12/12`), and learning path percentage.
- **One-Click Backups:** Export/import all progress as JSON (`fretboard-studio-backup.json`) or reset local data.

### 2. Interactive Fretboard (12 or 19 Frets)
- **5 Tunings:** Standard (`E–A–D–G–B–E`), Drop D, Half-Step Down (`E♭`), Open G, and DADGAD.
- **Display & Accessibility:** Natural notes only, sharps (`#`), or flats (`♭`); EN + GR labels, EN only, or Greek solfège only; left-handed mirror mode; Dark/Light theme; 3 neck wood finishes (Rosewood, Roasted Maple, Abalone Ebony).
- **Audio & Visual Helpers:** Toggleable Acoustic/Electric Karplus-Strong Web Audio guitar synth, color-coded notes, **Blind Peek** mode (hides notes under `?`), **Heat Map** overlay (highlights missed frets from quizzes), string mute toggles, and a printable **Fret Sequence Cheatsheet** (strings `6 → 1`).
- **Live Mini-TAB Strip:** Automatically tracks up to 14 clicked notes (or displays the active Chord Finder voicing) with playback.
- **5 Sub-Modes:**
  - **Explore:** Filter individual notes (or press keys `1–7`), click frets to hear pitches, and click string headers to mute/unmute strings or pluck open notes.
  - **Scales & Chords:** 12 root keys × 8 scales/arpeggios (Major, Natural Minor, Minor Pentatonic, Major Pentatonic, Minor Blues, Major Triad, Minor Triad, Dominant 7th), **Position Box 1–5** shading, **String Set isolation** (`1–3`, `2–4`, `3–5`, `4–6`), interval degree badges (`1–7`), audio scale playback, and an interactive **Diatonic Chords** bar that dims non-chord notes while strumming.
  - **Octave Finder:** Click any fret to lock an anchor and illuminate matching Unisons (teal), ±1 Octaves (brass), and ±2 Octaves (sky)—visually demonstrating the B-string +1 fret shift.
  - **Chord Finder (Reverse Builder):** Place up to 1 note per string (including open strings via the headstock) to identify chord names and slash inversions across 18 formulas (`maj`, `m`, `5`, `sus2`, `sus4`, `dim`, `aug`, `7`, `maj7`, `m7`, `m7b5`, `6`, `m6`, `add9`, `madd9`, `9`, `maj9`, `dim7`).
  - **Quiz & 60s Sprint:** Two drill types (*Find the Note on Neck* / *Name the Highlighted Fret*), fret ranges (`1–5`, `1–12`, `1–19`), **Adaptive Weak Spots** weighting, pitch hints, and a timed **60s Sprint**. The cheatsheet automatically blurs during quizzes with a 4-second peek option.

### 3. Chromatic Tuner & Smart Metronome
- **Chromatic Mic Tuner:** Real-time Web Audio autocorrelation pitch detection (`60–1200 Hz`) with a `-50¢` to `+50¢` dial, `±4¢` in-tune sweet spot, tuning-UP guidance, tuning presets, Auto String detection, and a **Reference Tone Pitch Pipe** (click to hear; double-click to lock target string).
- **Smart Metronome & Speed Trainer:** Drift-free lookahead clock (`40–240 BPM`) with Tap Tempo, time signatures (`4/4`, `3/4`, `6/8`, `5/4`, `2/4`), subdivisions (Quarter, 8th, Triplets, 16th), **Auto-Tempo Ramp** (raise BPM automatically every *N* bars up to a max), and **Gap / Mute Trainer** (alternates audible and silent bars to test internal timing).

### 4. Chords, Capo & Progression Builder
- **38-Chord Library:** Searchable SVG diagrams with finger numbers (`1–4`) and barre bars across Open Major, Open Minor, 7ths, Sus/Add9, Barre, and Power (`5`) chords—each with **Strum** audio and **On Neck** (loads the shape directly into the Fretboard Chord Finder).
- **Capo Transposer:** Enter space-separated chords (e.g., `Eb Bb Cm Ab`) and pick a capo fret (`0–11`) or a target open-shape key (`C`, `G`, `D`, `A`, `E`) to see playable shapes. Click any transposed card to hear the sounding chord.
- **Backing Groove & Progression Builder:** Choose a key, Major/Minor mode, BPM (`72`, `90`, `110`, `128`), and one of 6 presets (`I–V–vi–IV`, `I–IV–V`, `I–vi–IV–V`, `ii–V–I`, 12-Bar Blues, `i–VI–III–VII`), customize by clicking diatonic chords, loop in 3 styles (Acoustic Strum, Bass Pulse + Click, Slow Arpeggio), and jump straight into the matching scale via **Jam on Fretboard →**.

### 5. Circle of Fifths & Ear Training Lab
- **Interactive Circle of Fifths:** Click any major key wedge to highlight its relative minor, `IV`/`V` neighbors, key signature, and clickable diatonic chords—plus **Open Key on Neck →**.
- **Ear Training Mini-Lab:** Four modes (*Higher vs. Lower*, *Basic Intervals*, *All 12 Semitones*, *Chord Quality*) with replay audio, optional song-mnemonic hints, and score/streak tracking.

### 6. Practice Lab & Analytics
- **1-Minute Chord Change Tracker:** Pick any pair of chords (quick presets: `G↔D`, `C↔Am`, `Em↔G`), view side-by-side diagrams, run the 60s timer, and tap or press `Space` per clean change. Logs Personal Bests and plots an SVG progress trend chart against a `30 changes/min` benchmark.
- **Weak-Spot Heat Map & Accuracy:** Per-string accuracy bars and your top 6 most-missed frets, linked straight to Adaptive Quiz, Heat Map view, and 60s Sprint.

### 7. Beginner Guides, Learning Path & Glossary
- **3-Stage Learning Path:** 12 actionable checkpoints across *Week 1 Survival*, *Core Chords & Rhythm*, and *Fretboard Fluency & Keys* (three auto-check automatically when you reach 25+ chord changes, 10 quiz hits, and 5 ear hits).
- **12 Guides & Interactive Glossary:** Searchable, category-filtered articles covering buzzing chords, finger pain vs. tendon strain, guitar setup/action, tuning UP, the `B–C`/`E–F` half-steps, the B-string shift, fret landmarks, the Major scale code (`2-2-1-2-2-2-1` and `1-4-5 / 2-3-6`), F barre leverage, strumming rhythm, reading TAB/chord boxes, and smart practice. Includes clickable inline definitions for 12 core terms and direct action buttons into the app's tools.

---

## Quick-Start Guide

### Exploring Scales & Chords
1. Open the **Fretboard** tab and select the **Scales & Chords** sub-tab.
2. Pick a root key (e.g., `A`), choose **Minor Pentatonic**, and switch **Position Box** from *Full Neck* to *Box 1*.
3. Use **String Set** (`1–3`, `2–4`, etc.) to isolate triad/scale shapes, or click any chord chip in **Chords in Key** to highlight its chord tones while muting non-chord notes visually.
4. Click **Play Scale** to hear the interval sequence ascending.

### Identifying a Mystery Chord
1. Open **Fretboard → Chord Finder**.
2. Click up to one fret per string (click the string name on the headstock for an open string; click an active note again to remove it).
3. Read the matched chord names, slash inversions, lowest bass note, and pitch classes—then hit **Strum Voicing** or read the shape in the **Live Mini-TAB** strip below.

### Building Internal Rhythm with the Metronome
1. Go to **Tuner & Tempo → Smart Metronome**.
2. Enable **Auto-Tempo Ramp** (e.g., `+4 BPM` every `4` bars up to `160 BPM`) to smoothly drill speed without sacrificing cleanliness.
3. Enable **Gap / Mute Trainer** (e.g., `3` audible bars, `1` muted bar) to check whether you land squarely back on beat 1 of the next bar.

### Sharing a Specific Setup
Click **Share** in the top bar to copy a URL with your current view, fretboard mode, tuning, scale root, scale type, and box encoded in the URL hash (`#v=...&m=...&t=...&r=...&s=...&b=...`).

### Backing Up Your Progress
Open the **Dashboard** and scroll to **Local Progress & Backups**:
- **Export JSON Backup** downloads `fretboard-studio-backup.json`.
- **Import JSON** restores stats, heat maps, chord PBs, streaks, and completed guides on another browser or device.

---

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `D` | Toggle Dark / Light theme |
| `L` | Toggle Left-Handed fretboard mirror |
| `F` | Toggle 12 / 19 frets |
| `C` | Toggle Color-Coded note badges |
| `B` | Toggle Blind Peek mode |
| `1` – `7` | Toggle natural notes `C` – `B` *(Explore mode)* |
| `Space` | Log +1 clean chord change *(Practice tab, timer running)* |
| `Esc` | Close glossary popover |

---

## Running Locally & Microphone Access

1. Download or clone the repository:
   ```bash
   git clone [https://github.com/anselal/guitar-fretboard-mastery.git](https://github.com/anselal/guitar-fretboard-mastery.git)
   ```
2. Open the HTML file directly in any modern browser—everything except the microphone tuner works offline via `file://`.
3. **For the live Microphone Tuner:** Browsers restrict microphone access (`getUserMedia`) to HTTPS or `localhost`. Either use the hosted GitHub Pages link, or serve the folder locally:
   ```bash
   python3 -m http.server 8000
   # then visit http://localhost:8000
   ```
   When mic access isn't available, click any string in the **Reference Tone Pitch Pipe** to tune by ear.

---

## Privacy & Local Storage

All data stays strictly in your browser with no external requests, analytics, or accounts. The app stores:
- `fretboard-studio-v2` — quiz stats, weak-spot heat map counts, ear lab score, 1-minute chord change history, practice streak, read guides, and learning path checkpoints.
- `fretboard-theme` — selected Light/Dark theme.
- `fretboard-wood` — selected fretboard wood finish.

---

## License

Released under the [GNU General Public License v3.0 (GPL-3.0)](LICENSE).
