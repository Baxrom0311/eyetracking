# GazeSpeak

Desktop assistive-communication app: a plain webcam tracks where the user is
looking, the gaze is mapped onto on-screen keys, and the chosen text is spoken
aloud. Built for people who cannot use a keyboard or a mouse.

[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](eyetracking1/requirements.txt)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-face%20mesh-00A3A3?logo=google&logoColor=white)](eyetracking1/face_tracker.py)
[![PySide6](https://img.shields.io/badge/PySide6-Qt-41CD52?logo=qt&logoColor=white)](eyetracking1/desktop_app.py)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

## How it works

```
camera.py  ──frames──>  face_tracker.py  ──landmarks──>  gaze_mapper.py  ──>  desktop_app.py
                         (MediaPipe)                     (screen point)        (PySide6 UI)
                                                                                    │
calibration.py  ──per-user mapping──────────────────────────────────────────────────┘
                                                              tts_engine.py  ──speech──>
```

- **`calibration.py`** — the user looks at a handful of known points; the mapping is
  fitted per user, because head position and eye geometry differ too much for a
  fixed transform to work.
- **`tts_engine.py`** — speaks through `edge-tts` when online and falls back to
  `pyttsx3` offline, so the app still talks with no network.
- **No special hardware** — any webcam, no IR illuminator or eye tracker.

## Run

```bash
cd eyetracking1
pip install -r requirements.txt
python desktop_app.py
```

## Windows installer

```bash
pip install -r requirements-build.txt
python packaging/build_release.py        # PyInstaller via gazespeak.spec
```

`packaging/windows/gazespeak.iss` then builds an Inno Setup installer.
`.github/workflows/build-release.yml` does this on every tag.

## License

Apache-2.0 — see [LICENSE](LICENSE).
