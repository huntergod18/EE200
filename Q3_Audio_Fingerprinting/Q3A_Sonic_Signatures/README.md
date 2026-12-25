# Q3A — Sonic Signatures: Magical Mystery Tune

## Overview

Sonic Signatures is an audio fingerprinting and music recognition project developed as part of EE200.

The project explores how distinctive characteristics of audio signals can be extracted and represented as compact fingerprints, enabling music identification through signal processing and hash-based matching.

## Objectives

- Extract distinctive features from audio recordings.
- Generate fingerprints using spectral peak detection.
- Identify matching audio recordings using hash-based comparison.
- Analyse the robustness of audio fingerprints under different signal transformations.
- Evaluate recognition performance under noisy conditions.

## Methodology

The system uses the following concepts:

1. **Short-Time Fourier Transform (STFT):** Converts audio signals into time-frequency representations.
2. **Spectrogram Analysis:** Visualises the frequency content of audio over time.
3. **Spectral Peak Detection:** Identifies prominent frequency components.
4. **Constellation Mapping:** Represents selected spectral peaks as distinctive patterns.
5. **Hash-Based Matching:** Uses fingerprints to compare and identify audio recordings.

## Experimental Analysis

The implementation explores the behaviour of audio fingerprints under:

- Additive noise.
- Pitch shifting.
- Time scaling.
- Different matching conditions.

Visualisations and experimental plots are available in the `report_plots/` directory.

## Repository Structure

| File / Directory | Purpose |
|---|---|
| `app.py` | Audio matching application |
| `audio_processor.py` | Audio processing and fingerprint matching |
| `build_db.py` | Reference fingerprint database generation |
| `run_batch.py` | Batch processing |
| `generate_report_plots.py` | Generation of analysis plots |
| `requirements.txt` | Python dependencies |
| `report_plots/` | Experimental visualisations |
| `README.md` | Project documentation |
| `REPORT.md` | Detailed project report |

## Technologies

- Python
- NumPy
- SciPy
- Librosa
- Streamlit
- Matplotlib

## Project Context

Q3A is the audio fingerprinting and recognition component of the EE200 project. It demonstrates the application of digital signal processing techniques to practical music identification problems.

---

**Course:** EE200  
**Project:** Audio Fingerprinting  
**Component:** Q3A — Sonic Signatures
