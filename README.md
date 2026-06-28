# Urdu Audio Corpus

Single-annotator Urdu speech corpus with multi-tier ELAN annotation.

## Current Corpus
- 1 clip | BBC Urdu broadcast | ~9 minutes | 77 transcription segments
- Tiers: transcription, disfluency, prosody, code-switch

## Annotation Stack
- Auto-transcription: Whisper small
- Correction + annotation: ELAN 7.1
- Schema: custom 4-tier (see docs/annotation_guidelines.md)

## Loading
```python
import pandas as pd
df = pd.read_json("annotations/master_manifest.jsonl", lines=True)
```

## Structure
```
corpus/online-sourced/broadcast/
├── audio/          # .wav (not tracked in git)
├── raw/            # original downloads (not tracked)
├── transcripts/    # Whisper .srt
└── annotations/elan/  # corrected .eaf files
annotations/        # master manifest + merged CSV
docs/               # annotation guidelines
metadata/           # corpus stats
model/              # Whisper fine-tune notebook
```