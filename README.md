# Fioritura

**Fioritura** is a classical vocal practice companion for Android (Android 8.0 / API 26+). It combines synthesized piano-accompanied vocalises, real-time pitch tracking, a vocal studio toolkit, and public-domain sheet music in one private, offline-first app.

## Download & Install

1. Download the latest APK from **[Fioritura Releases](https://github.com/Xentimus/Fioritura-releases/releases/latest)**.
2. Open the APK on your Android device and allow installing from your browser/files app if prompted.
3. **In-app updates:** Release builds check for updates automatically on launch (or manually from **Settings → Updates**) and install new versions in one tap. On the first update, Android will ask you to allow *Install unknown apps* for Fioritura.

> **Tip:** Wear headphones when using pitch tracking or self-recording so the microphone hears your voice instead of the piano.

---

## Features

### Exercises & Live Practice
- **24 built-in classical vocalises** across six categories (*Breathing*, *Onset & resonance*, *Scales*, *Arpeggios*, *Agility*, and *Legato & dynamics*), including classic conservatory pedagogy from **Vaccai, Marchesi, Concone, and Panofka** — each with technique instructions, focus cues, and an interactive piano-roll view.
- **Voice-adapted synthesized accompaniment:** Choose your voice type (*Soprano, Mezzo-soprano, Contralto, Tenor, Baritone, Bass*) and customize your low/top range, tempo, A4 tuning (`440–443 Hz`), key step (half-step or whole-step), melody guide (full pattern or chord + starting note only), and **accompaniment sound** (*Grand Piano, Warm Piano, Harpsichord,* or *Strings*). All audio is synthesized on-device with no large audio downloads.
- **Vocal example preview:** Tap *Hear an example* to preview a pass sung by the built-in formant voice synthesizer.
- **Real-time pitch tracking & scoring:** Live pitch trace against the target melody (~60–1500 Hz) with an intonation score showing the share of sung time within ±30 cents.
- **Focused practice & playback controls:** Pause/resume (in-app and from the playback notification), automatic pause on calls or headphone unplug, step or repeat keys, set an A–B phrase loop, star favorites, jot down teacher cues per exercise, and record yourself to review or share WAV takes.
- **Custom exercises:** Write your own patterns using scale-degree notation (`1 3 5 8:2`, `#4`, `b7`), configure per-note or pitch-based vocal sounds, and import/share exercises as JSON files.

### Routines & Smart Warm-Up
- **5 curated routines:** *Daily warm-up*, *Quick pre-lesson*, *Agility focus*, *Legato & line*, and *Bel canto classics*.
- **Smart Warm-Up:** Generates a balanced session on the fly for 5, 10, or 15 minutes tailored to your goal (*Morning gentle*, *Pre-performance*, *Agility*, or *High notes*).
- **Custom routines:** Build, reorder, and share your own practice sequences mixing built-in and custom exercises.

### Scores, Repertoire & Music-Stand Mode
- **Public-domain sheet music:** Browse and download scores from **IMSLP** (with curated classical vocal starter chips) and **CPDL**, or import PDF, MIDI, MusicXML (`.musicxml` / `.mxl`), and audio files directly from your phone (or via Android's *Open with / Share* menu).
- **Tablet & music-stand PDF viewer:** Two-page side-by-side spreads (auto-enabled on landscape tablets, with optional solo cover page), adaptive navigation rail on wide screens, Bluetooth page-turner pedal support, auto-scroll, and direct PDF markup (freehand pen, highlights, breath marks, and text notes).
- **Score playback, offline PDF note reader & accompaniments:**
  - **Docked Score Audio Player:** Play any linked or same-work **MIDI** or **MusicXML** score right underneath your open PDF pages with **6 audio sounds** (*Grand Piano, Warm Piano, Pipe Organ, Choir Voices, Strings, Harpsichord*), **Full score** or **Selected voices / Solo line** mixing, tempo, transposition, and A–B phrase loops.
  - **Offline PDF Note Reader (OMR), Detected Notes Overlay & Interactive Note Fixer:** No MIDI or MusicXML file? Tap **Read this page** or **Read all pages** to scan sheet music directly from the PDF completely offline (1800 px scan resolution, adaptive binarization, micro-deskew, clef/key/time-signature skipping, cross-page multi-voice alignment, filled/hollow noteheads, stems, beams, barlines, and chords). Follow along with a smooth-gliding PDF playhead, automatic system-level scrolling, tap-to-seek on any staff, and a bar-aware progress bar with measure ticks and prev/next bar stepping. Toggle **Show notes** to inspect color-coded detected notes directly on the page, adjust key signature and per-staff clefs (*Treble / Bass / Alto*), or **tap any note to fix it** (pitch ±1 semitone with instant audio preview, `♭ / ♮ / ♯`, duration & dot, voice assignment, delete, or add missing notes by tapping a staff) — with all edits saved automatically.
  - Link audio recordings (with key shift, tempo, and loop controls), YouTube performances, and your own recorded vocal takes to any score.
  - Practice **MIDI & MusicXML** scores full-screen with a live piano roll, per-part mixer (*All voices* / *Only this voice* solo / custom lines), 6 audio sounds, transposition, tempo control, and live pitch scoring.
  - Open the docked **Rehearsal Piano** directly from the PDF viewer top bar (bottom-docked underneath the score with 5-octave scrub bar, 1-row / 2-row layout, Sustain, chord readout, voice-range markers, key sizes, and 4 acoustic timbres) to play phrases or check harmonies while reading your sheet music.

### Studio (Instruments & Voice Lab)
- **Rehearsal Piano:** Low-latency stereo multi-touch polyphonic keyboard with a rich multi-string grand piano engine, ergonomic **2-row stacked** / **1-row wide** layouts, full-height landscape mode, adaptive Wide/Medium/Compact key sizes, 5-octave scrub bar, **My range** snap, Sustain pedal, 4 timbres (*Grand Piano, Warm Piano, Harpsichord, Strings*), note/solfège labels, live chord & note readout, and optional live mic pitch monitor.
- **Vocal Recorder, Noise Reduction & Recordings Library:** A two-tab (**Record | Library**) studio recorder capturing 44.1 kHz 16-bit WAV takes (up to 60 minutes) on a high-priority audio engine with unprocessed raw mic mode, live adjustable mic gain (`-6` to `+12 dB`) with soft-clip protection, transparent 28 Hz DC/sub-sonic filtering, live dBFS VU meter & clip indicator, count-in, pause/resume, live timestamped markers, and optional live pitch monitor. Includes **music-safe STFT spectral noise reduction** (*Off / Gentle / Moderate / Strong*) that removes room hiss and fan hum without dulling singing voice, vibrato, or piano resonance, plus a full **Recordings Library** (search, custom folders, favorites/stars, sorting, persistent scrubbing mini-player with speed/loop/markers, rename, duplicate, score linking, and A/B take comparison) and **Studio Editor** (waveform scrubbing, precision trim, before/after original compare, 80 Hz rumble cut, auto-normalize, *Dry / Room / Hall* reverb, and WAV sharing).
- **Pitch Tuner & Vibrato Analyzer:** Note readout, cents gauge, 6-second pitch trace, and live vibrato rate/extent readout.
- **Pitch Pipe & Drone:** Play reference pitches or hold a sustained root / root+fifth drone alongside a mini keyboard.
- **Metronome:** Adjustable BPM, time signatures, and tap tempo.
- **Ear Training:** Interval, melody, and chord drills adapted to your comfortable vocal range.
- **Range Finder:** Measure and log your comfortable vocal range over time.
- **Breath Timer:** Time sustained breaths or notes and track your personal best.

### History, Trends & Privacy
- **Practice insights & trends:** Daily goal ring, streak counter, weekly minutes, 7-day chart, filterable **Intonation Trend** chart (by time window and exercise with smoothed trendline), **Range Timeline**, session log, and CSV export.
- **Recordings Library & A/B Comparison:** Search and organize recordings into folders and starred favorites, scrub with speed/loop/marker controls in the docked mini-player, open any take in the Studio Editor for trimming/noise cleanup/reverb, link recordings to scores, add study notes, and compare any two takes side-by-side (*Play A*, *Play B*, *A → B*, and intonation delta).
- **Home screen widget & daily reminders:** Glance at today's progress and jump straight into practice.
- **Private & offline-first:** Everything stays on your device — no accounts, no analytics, no cloud lock-in. Export or restore a full **ZIP backup** (settings, history, custom exercises/routines, scores, and optionally saved vocal takes) anytime from **Settings**.

### Personalization & Languages
- **Languages:** Full **English** and **Greek** support (switchable in-app or via Android 13+ per-app language settings).
- **Appearance:** 12 color themes (including classical palettes *Opera, Manuscript, Baroque, Nocturne, Stradivari, Grand Piano, Bel Canto*, plus *Dynamic* Material You on Android 12+), Light / Dark / Pure Black modes, optional classic serif headings, and 6 selectable classical app icons.

---

## Development

### Build
Requires JDK 17 or 21 (Gradle 9.6.0 wrapper, AGP 9.5.3, Kotlin 2.2.10).

```bash
./gradlew assembleDebug                                  # debug APK
./gradlew installDebug                                   # build and install on a connected device
./gradlew testDebugUnitTest                              # JVM unit tests
./gradlew assembleRelease -PfiorituraVersion=2.0.0       # minified release APK
```

Without `-PfiorituraVersion`, builds default to `0.0.0-dev`. Release builds are signed when a keystore is configured via a gitignored `keystore.properties` in the repo root (`storeFile`, `storePassword`, `keyAlias`, `keyPassword`) or `FIORITURA_KEYSTORE*` / `FIORITURA_KEY_*` environment variables; otherwise Gradle outputs `app-release-unsigned.apk`.

### Releasing
Releases are built and published locally (no CI). Each version segment must be `0..99`:

```bash
scripts/release.sh 2.0.0 "What's new in this version"
```

The script verifies a clean working tree and new tag, builds the signed APK, publishes it to the public **[Xentimus/Fioritura-releases](https://github.com/Xentimus/Fioritura-releases)** repo using a scoped fine-grained token (`githubToken=...` in `keystore.properties` or `FIORITURA_RELEASE_TOKEN`), and tags `vX.Y.Z` in this repo. Release notes are shown inside the app.

One-time release repo setup:
1. Create the public repo: `gh repo create Xentimus/Fioritura-releases --public --add-readme`.
2. Create a fine-grained GitHub token scoped only to `Xentimus/Fioritura-releases` with **Contents: Read and write**.
3. Save it as `githubToken=github_pat_...` in `keystore.properties` (or export `FIORITURA_RELEASE_TOKEN`).

> Keep a safe backup of your release keystore and password—every release must be signed with the same key for in-app updates to install cleanly. Uninstall any debug build before installing a release build.

### Adding a Built-in Exercise
Append an `Exercise(...)` to `ExerciseLibrary.all` in [Exercise.kt](app/src/main/java/com/xentimus/fioritura/data/Exercise.kt) and add its Greek localization in [ExerciseTexts.kt](app/src/main/java/com/xentimus/fioritura/data/ExerciseTexts.kt). Patterns are written by major-scale degree, e.g. `n(1.0, 1, 3, 5, 8, 5, 3) + hold(1, 2.0)`. To include it in a built-in routine, add its `id` in [Routine.kt](app/src/main/java/com/xentimus/fioritura/data/Routine.kt).
