# Speech-to-Text Transcription using Whisper

A Python-based Speech-to-Text (STT) project that uses OpenAI Whisper to convert speech from audio files into text. The project demonstrates audio transcription using the Whisper Base model, batch processing with the LibriSpeech dataset, and word-level timestamps.

## Features

* Convert audio speech into text
* OpenAI Whisper Base model
* LibriSpeech `dev-clean` dataset
* Detect and process WAV, MP3, and FLAC files
* Batch transcription of multiple audio files
* Word/segment-level timestamps
* Save transcriptions to a text file
* Support for multilingual transcription through Whisper

## Technologies Used

* Python
* OpenAI Whisper
* LibriSpeech Dataset
* Jupyter Notebook

## Installation

Install the required Whisper package:

```bash
pip install openai-whisper
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/speech-to-text-transcription.git
```

2. Open the notebook:

```text
speech_to_transcript.ipynb
```

3. Run the notebook cells in order.

4. The project loads the Whisper Base model and downloads the LibriSpeech `dev-clean` sample dataset.

5. Audio files can be transcribed individually or in batches.

## Transcribe Your Own Audio

Place your audio file in the working directory and update the file path:

```python
your_audio_file = "your_audio.wav"

result = model.transcribe(your_audio_file, fp16=False)

print(result["text"])
```

Supported formats include:

* `.wav`
* `.mp3`
* `.flac`

## Word-Level Timestamps

The project also demonstrates timestamp-based transcription:

```python
result = model.transcribe(
    sample_file,
    word_timestamps=True,
    fp16=False
)
```

The output provides the corresponding time ranges along with the recognized speech.

## Output

Batch transcription results are saved to:

```text
transcriptions.txt
```

## Project Pipeline

```text
Audio Files
     ↓
LibriSpeech / Custom Audio
     ↓
Whisper Base Model
     ↓
Speech Recognition
     ↓
Text Transcription
     ↓
transcriptions.txt
```

## Future Improvements

* Add a web interface for uploading audio
* Support real-time speech transcription
* Add automatic language detection
* Add subtitle generation
* Support larger Whisper models for improved accuracy

## Project

Speech-to-Text Transcription using OpenAI Whisper

Built with Python and OpenAI Whisper for automatic speech recognition.
