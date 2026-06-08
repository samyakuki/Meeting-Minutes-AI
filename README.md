# AI Meeting Minutes Generator

## Overview

This project converts meeting audio recordings into structured meeting minutes using AI. It transcribes speech from an audio file and generates a concise report containing summaries, discussion points, takeaways, and action items.

## Features

* Speech-to-text transcription using Whisper
* Automatic meeting summarization
* Key discussion point extraction
* Action item identification
* Markdown report generation

## Tech Stack

* Python
* Hugging Face Transformers
* Whisper
* Llama 3.1
* Google Colab
* PyTorch

## Recommended Environment

Google Colab is recommended because the notebook was developed and tested using a T4 GPU runtime.

Recommended runtime:

* GPU: NVIDIA T4 or better
* Python 3.11+

The notebook can also be opened in VS Code using the Jupyter extension.

## Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd ai-meeting-minutes-generator
```

### 2. Install Dependencies

```bash
pip install -U bitsandbytes accelerate transformers==4.57.6
```

### 3. Configure Hugging Face

Create a Hugging Face account , generate an access token and then place it in place of HF_TOKEN

You must also have access to:

* Llama 3.1 models
* Whisper models

### 4. Add an Audio File

You may use:

* Your own meeting recording (.mp3)
* The sample Denver City Council meeting extract used in the course

Sample file:

https://drive.google.com/file/d/1N_kpSojRR5RYzupz6nqM8hMSoEF_R7pU/view?usp=sharing
Update the notebook path:

```python
audio_filename = "your_audio_file.mp3"
```

or use a Google Drive path when running in Colab.

## Workflow

Audio File → Whisper Transcription → LLM Analysis → Meeting Minutes

## Example Output

The generated report includes:

* Meeting Summary
* Discussion Points
* Key Takeaways
* Action Items
* Owners (when identifiable)

## Notes

This project was created while learning LLM Engineering concepts and demonstrates:

* Automatic Speech Recognition (ASR)
* Prompt Engineering
* LLM-based Summarization
* End-to-End AI Pipelines

