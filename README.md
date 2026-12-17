# Persian-Voice-Translator
A Python-based voice translator that converts Persian speech into English text and reads the translated text aloud using Text-to-Speech.

# Persian Voice Translator 

A Python-based voice translation application that converts Persian speech into English text and reads the translated result aloud.

## 📌 About the Project

This project allows users to speak in Persian and automatically receive an English translation with voice output.

It combines Speech Recognition, Machine Translation, and Text-to-Speech technologies to create a simple voice translation system.

## ⚙️ How It Works

The application follows four main steps:

1. **Speech Recognition:** Captures Persian speech through a microphone and converts it into text.
2. **Machine Translation:** Translates the recognized Persian text into English using Google Translate through the `deep-translator` library.
3. **Text-to-Speech:** Converts the English translation into spoken audio using `pyttsx3`.
4. **Output:** Displays both the original Persian text and its English translation.

## Technologies & Libraries

- Python
- SpeechRecognition
- Deep Translator
- Google Translate
- pyttsx3

## Installation

Install the required libraries:

```bash
pip install SpeechRecognition
pip install deep-translator
pip install pyttsx3
pip install PyAudio
```

Note: PyAudio is required for microphone input and may need additional system-specific installation steps.

## Usage

Run the Python application:

```bash
python main.py
```

Speak in Persian when prompted.

The application will:
- Record your voice.
- Convert Persian speech into text.
- Translate the text into English.
- Display the translation.
- Read the English translation aloud.

## 💡 Example

**Persian Speech:**

سلام، من می‌خواهم برنامه‌نویسی یاد بگیرم.

**Recognized Persian Text:**

سلام، من می‌خواهم برنامه‌نویسی یاد بگیرم.

**English Translation:**

Hello, I want to learn programming.

**Audio Output:**

The translated English sentence is spoken aloud.

## Features

- Persian speech recognition
- Automatic Persian-to-English translation
- English text-to-speech
- Microphone-based input
- Simple and interactive workflow

## Future Improvements

- Add support for more languages.
- Improve speech recognition accuracy.
- Add a graphical user interface.
- Support continuous voice translation.
- Add an option to save translated text.
