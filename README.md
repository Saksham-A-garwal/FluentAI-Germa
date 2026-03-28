# 🇩🇪 Whisper German Translator Suite

A full-stack AI-powered language learning platform that combines **English-to-German translation**, **pronunciation evaluation**, and **real-time fluency analysis**.

This project integrates state-of-the-art speech recognition with a custom-trained translation model to create an **interactive and intelligent language learning experience**.

---

## 🚀 Overview

The Whisper German Translator Suite is designed to go beyond simple translation tools by providing:

* 🧠 AI-based translation (custom Transformer model)
* 🎙️ Speech recognition using Whisper
* 🗣️ Pronunciation and fluency feedback
* ⚡ Real-time speech analysis with WebSockets

---

## ✨ Key Features

### 🗣️ 1. English → German Translation

* **Dual Input Support**: Enter text or upload/record audio
* **Custom Transformer Model**: Uses `GerTran.keras` for translation
* **IPA Transcription**: Displays phonetic representation using `epitran`
* **Text-to-Speech Output**: German audio playback via `gTTS`

---

### 🎙️ 2. Pronunciation Practice

* Record and compare your speech with the target German output

**Detailed Metrics:**

* ✅ Pronunciation Score (accuracy %)
* 📊 WER (Word Error Rate)
* 🔤 PER (Phone Error Rate)

**Visual Feedback:**

* Transcribed speech vs expected text
* IPA comparison for phonetic learning

---

### ⚡ 3. Live Fluency Analysis

* Real-time speech evaluation via WebSockets

**Fluency Metrics:**

* 🏃 Words Per Minute (WPM)
* 🗯️ Filler Word Detection ("um", "uh", etc.)
* 📈 Fluency Score (0–100)
* ⚠️ Mispronunciation Detection (low-confidence words highlighted)

---

## 🏗️ Tech Stack

### 🔹 Frontend

* Streamlit
* HTML / CSS / JavaScript

### 🔹 Backend

* FastAPI
* WebSockets

### 🔹 AI / ML

* OpenAI Whisper (Speech Recognition)
* TensorFlow / Keras (Translation Model)
* Epitran (Grapheme-to-Phoneme Conversion)

### 🔹 Audio Processing

* FFmpeg
* gTTS
* Pydub

---

## 🛠️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Whisper-German-Translator.git
cd Whisper-German-Translator
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. FFmpeg Setup

* A local FFmpeg binary is included in `ffmpeg_bin/`
* The application automatically configures it at runtime

---

## ▶️ Usage

### Run the Full Suite

#### Option 1: Using Batch Script (Recommended)

```bash
run_suite.bat
```

#### Option 2: Manual Run

```bash
# Start backend
python live_server.py

# Start frontend
streamlit run app.py
```

---

### 🌐 Access the Applications

* **Main UI (Streamlit):** http://localhost:8501
* **Live Fluency App:** http://localhost:8000

---

## 📂 Project Structure

```
├── app.py                  # Streamlit frontend
├── live_server.py          # FastAPI backend (real-time processing)
├── model_utils.py          # Model loading and inference
├── GerTran.keras           # Pre-trained translation model
├── run_suite.bat           # One-click startup script
├── templates/
│   └── live.html           # Live fluency UI
├── ffmpeg_bin/             # Local FFmpeg binary
└── requirements.txt
```

---

## 📊 How It Works

1. 🎤 User inputs speech/text
2. 🧠 Whisper transcribes audio
3. 🔁 Transformer model translates to German
4. 🔤 IPA generated using Epitran
5. 🎧 Audio generated via gTTS
6. 📈 Evaluation metrics computed (WER, PER, Fluency Score)

---

## 📌 Future Improvements

* 🌍 Support for multiple languages
* 📱 Mobile-friendly UI
* 🎯 Accent-specific pronunciation feedback
* ☁️ Deployment on cloud (AWS / GCP)

---

## 👤 Author

**Saksham Agarwal**

---

## ⭐ Show Your Support

If you found this project useful:

* ⭐ Star the repository
* 🍴 Fork it
* 🧠 Contribute improvements

---

## 📬 Contact

Feel free to reach out for collaboration or feedback!
