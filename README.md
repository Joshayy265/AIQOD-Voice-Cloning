# Voice Cloning with Mood Control

Upload a short recording of a voice, type some text, pick an emotional tone, and
get back speech in that voice. Built on Coqui XTTS-v2, which clones a speaker
from a few seconds of reference audio without any per-speaker training.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Coqui TTS](https://img.shields.io/badge/Coqui-XTTS--v2-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Demo

📹 **[Watch the demo video](../../releases/latest)** — download `VoiceClone.mp4`
from the latest release.

---

## What makes this interesting

Traditional text-to-speech needs hours of studio recordings per voice and a
training run to match. XTTS-v2 does **zero-shot** cloning: it encodes the
reference clip into a speaker embedding at inference time and conditions
generation on it, so a 6-second sample is enough and there is no training step
at all.

The project sits on top of that with a second idea — **mood as a parameter**.
XTTS exposes speaking rate but no emotion control, so mood is approximated by
post-processing the generated waveform:

```python
mood_settings = {
    "Neutral": {"speed": 1.0,  "pitch": 1.0, "energy": 1.0},
    "Happy":   {"speed": 1.1,  "pitch": 1.2, "energy": 1.2},
    "Sad":     {"speed": 0.9,  "pitch": 0.8, "energy": 0.8},
    "Angry":   {"speed": 1.2,  "pitch": 1.1, "energy": 1.5},
    "Calm":    {"speed": 0.95, "pitch": 0.9, "energy": 0.9},
    "Excited": {"speed": 1.3,  "pitch": 1.3, "energy": 1.4},
}
```

`speed` is passed into synthesis; `energy` becomes a gain adjustment and `pitch`
a tempo adjustment applied afterwards with pydub. It is a heuristic, not learned
emotional prosody — see [Known limitations](#known-limitations) for where that
approximation breaks down.

---

## Pipeline

```
WAV upload (reference voice)
        │
        ▼
  XTTS-v2 speaker encoder      →  speaker embedding (no training)
        │
        ▼
  tts_to_file(text, speaker_wav, speed)
        │                          conditioned generation
        ▼
  pydub post-processing        →  gain (energy), tempo (pitch)
        │
        ▼
  Export WAV / MP3 / OGG       →  in-browser player + download buttons
```

| Component | Role |
|---|---|
| **Streamlit** | File upload, mood selector, speed slider, text area, audio players |
| **Coqui XTTS-v2** | Multilingual zero-shot voice cloning and synthesis |
| **PyTorch** | Model runtime; detects CUDA availability |
| **pydub / ffmpeg** | Gain, tempo, and format conversion to MP3/OGG |

---

## Running it locally

**Prerequisites:** Python 3.10+, [ffmpeg](https://ffmpeg.org/download.html) on
your `PATH` (pydub needs it for MP3/OGG export).

```bash
git clone https://github.com/Joshayy265/AIQOD-Voice-Cloning.git
cd AIQOD-Voice-Cloning
pip install -r requirements.txt
streamlit run main6.py
```

The first run downloads XTTS-v2 (~1.8 GB) from the Coqui model hub. The app sets
`COQUI_TOS_AGREED=1`, which accepts the [Coqui Public Model License](https://coqui.ai/cpml)
on your behalf — read it before using this for anything beyond experimentation.

### Using it

1. Upload a clean WAV sample (6–30 seconds, one speaker, minimal background noise)
2. Pick a mood and a speed
3. Type the text to synthesise
4. **Generate Voice** — then play or download as WAV, MP3 or OGG

---

## Project structure

```
AIQOD-Voice-Cloning/
├── main6.py           # Entire app: UI, synthesis, post-processing, export
├── requirements.txt
├── LICENSE
└── README.md
```

---

## Known limitations

- **Runs on CPU regardless of GPU.** Line 17 detects CUDA into a `device`
  variable, but line 22 hardcodes `.to("cpu")`, so `device` is never used.
  Synthesis takes tens of seconds per clip as a result.
- **"Pitch" does not change pitch.** It is implemented with
  `AudioSegment.speedup()`, which changes tempo and leaves the fundamental
  frequency alone. Real pitch shifting needs resampling with a fixed frame rate,
  or a phase vocoder.
- **The mood heuristic is not prosody.** Gain and tempo are global multipliers;
  genuine emotional speech varies stress, pauses and intonation contour within a
  sentence. Angry and Excited are the least convincing as a result.
- **Two identical download buttons.** WAV download is rendered twice with the
  same label, which raises a `DuplicateWidgetID` error in recent Streamlit
  versions.
- **In-browser recording is not wired up.** `streamlit_webrtc` and a
  `process_audio` frame handler are imported and defined, but no
  `webrtc_streamer` is ever mounted — upload is the only working input path.
- **Generated files are written to the working directory** with fixed names and
  never cleaned up, so concurrent users would overwrite each other.

### Ethics

Voice cloning is straightforwardly abusable for impersonation and fraud. Only
clone a voice you own or have explicit permission to use.

---

## License

MIT for the application code — see [LICENSE](LICENSE). The XTTS-v2 model itself
is licensed separately under the [Coqui Public Model License](https://coqui.ai/cpml).
