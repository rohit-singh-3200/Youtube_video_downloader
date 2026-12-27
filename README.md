# YouTube video CLI

[The script](Youtube_downloader/main.py) reads a video link, displays its title and view count, then asks pytube for the highest-resolution progressive stream.

```mermaid
flowchart TD
    A[Video URL] --> B[pytube metadata]
    B --> C[Title and views]
    B --> D[Progressive stream]
    D --> E[Local video file]
```

## Local use

Use only your own videos or material you have permission to download, where the service allows it.

Run these commands from the repository root in a fresh Python virtual environment. Create one with `python -m venv .venv` and activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash.

```bash
python -m pip install pytube
python Youtube_downloader/main.py
```

Paste a permitted video URL at the prompt. Check the current directory for the saved file and play a short sample to verify the audio and video.

## Limitations

The stream selector looks for combined audio and video. Higher-resolution video-only tracks require separate processing. Metadata or stream errors can occur if the provider changes its player or the video requires sign-in.
