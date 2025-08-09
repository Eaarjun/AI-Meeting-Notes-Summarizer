# AI Meeting Notes Summarizer

A GenAI-powered application that transcribes meetings and generates concise summaries with clear action items using local speech-to-text (faster-whisper) and Gemini Pro for natural language processing.

## 🚀 Features
- **Speech-to-Text**: Offline transcription using [faster-whisper](https://github.com/guillaumekln/faster-whisper) for privacy and speed.
- **GenAI Summarization**: Uses Gemini Pro to create structured meeting summaries and extract action items.
- **Real-Time Interface**: Built with Gradio for instant upload, transcription, and summarization.
- **API Ready**: FastAPI backend for easy integration into other tools and workflows.

## 🛠️ Tech Stack
- **Backend**: FastAPI (Python)
- **AI Models**: faster-whisper (speech-to-text), Gemini Pro (summarization)
- **Frontend**: Gradio
- **Language**: Python 3.10+

