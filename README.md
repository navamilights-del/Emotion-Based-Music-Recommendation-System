# Emotion-Based-Music-Recommendation-System

A real-time facial emotion detection system that recommends Spotify playlists based on your mood.

---

## Project Structure

```
moodwave/
├── app.py               ← Flask backend (video stream + API)
├── emotion_engine.py    ← DeepFace emotion logic & stabilization
├── requirements.txt     ← Python dependencies
└── templates/
    └── index.html       ← Frontend UI
```

---

## Setup & Run

### 1. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

> **Note**: `deepface` will auto-download the facial recognition models (~50 MB) on first run.

### 3. Start the server

```bash
python app.py
```

### 4. Open your browser

```
http://127.0.0.1:5000
```

---

## How It Works

### Emotion Detection Pipeline

```
Webcam Frame
    │
    ▼
Gamma Correction (low-light fix)
    │
    ▼
DeepFace Analysis (CNN, every 5th frame)
    │
    ▼
Softmax Confidence Extraction
    │
    ▼
Moving Average Smoothing (8 frames)
    │
    ▼
Emotion Grouping (fear→Sad, disgust→Angry, etc.)
    │
    ▼
Temporal Majority Vote (5-second window)
    │
    ▼
Stable Emotion → /emotion API
```

### Emotion → Playlist Mapping

| Detected Emotion | Group   | Playlist Style      |
|-----------------|---------|---------------------|
| happy, surprise  | Happy   | Upbeat / Pop        |
| sad, fear        | Sad     | Calming / Acoustic  |
| angry, disgust   | Angry   | Relaxing / Ambient  |
| neutral          | Neutral | Lo-fi / Chill       |

### User-Controlled Music Switching

- Music does **NOT** change automatically
- When a new stable emotion is detected, a popup appears:  
  *"Your emotion changed to [X]. Switch playlist?"*
- User clicks **Yes** or **No**
- Only one popup at a time — no spam

---

## Key Design Decisions

| Feature | Implementation |
|---|---|
| Video Stream | Flask MJPEG `/video` endpoint |
| Emotion API | JSON `/emotion` endpoint polled every 2s |
| Stability | 5s majority vote window |
| Smoothing | 8-frame moving average on confidence |
| Low-light | Gamma correction (γ = 1.4) |
| Music | Spotify embed iframes (no OAuth needed) |
| UI popup | JS state machine with pending flag |

---

## Troubleshooting

**No webcam detected**: Ensure camera is connected and not in use by another app.  
**DeepFace slow on first run**: Models are downloading — normal, subsequent runs are fast.  
**Low FPS**: DeepFace runs every 5th frame to preserve performance; annotations appear on all frames.  
**No face detected**: System holds the last known stable emotion gracefully.
