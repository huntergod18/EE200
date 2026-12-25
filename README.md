# EE200 — Signals, Systems and Networks
### Course Project | Indian Institute of Technology Kanpur

This repository contains the implementations, experiments, analysis and documentation developed as part of the **EE200: Signals, Systems and Networks** course at IIT Kanpur.

The project covers three major areas of signal processing:

1. Image Processing
2. ECG Signal Analysis
3. Audio Fingerprinting and Music Recognition

The repository is organized into independent project directories to make navigation and exploration straightforward.

---

## Project Overview

| Project | Description | Directory |
|---|---|---|
| Q1 — Image Processing | Image processing techniques and computational image analysis. | `Q1_Image_Processing/` |
| Q2 — ECG Arrhythmia | ECG signal analysis and arrhythmia-related signal processing. | `Q2_ECG_Arrhythmia/` |
| Q3 — Audio Fingerprinting | Audio signal processing, fingerprint generation and music recognition. | `Q3_Audio_Fingerprinting/` |

---

## Repository Structure

```text
EE200/
│
├── Q1_Image_Processing/
│   └── Image processing notebooks,
│       experiments and related files
│
├── Q2_ECG_Arrhythmia/
│   └── ECG analysis notebooks,
│       experiments and project documentation
│
├── Q3_Audio_Fingerprinting/
│   │
│   ├── Q3A_Sonic_Signatures/
│   │   ├── report_plots/
│   │   ├── README.md
│   │   ├── REPORT.md
│   │   ├── app.py
│   │   ├── audio_processor.py
│   │   ├── build_db.py
│   │   ├── generate_report_plots.py
│   │   ├── requirements.txt
│   │   └── run_batch.py
│   │
│   ├── Q3B_Signals_to_Softwares/
│   │   └── README.md
│   │
│   └── SONIC SIGNATURES.pdf
│
├── docs/
│   └── Course project reference documents
│
├── .gitignore
├── LICENSE
└── README.md
```

*Note: Refer to the individual directories for their complete contents and supporting files.*

---

## Project Details

### Q1 — Image Processing

**Focus:** Digital image processing and computational analysis.

Navigate to:

[`Q1_Image_Processing/`](Q1_Image_Processing/)

Explore the notebooks and associated project files to understand the implemented image processing techniques and experiments.

### Q2 — ECG Arrhythmia

**Focus:** Biomedical signal processing and ECG analysis.

Navigate to:

[`Q2_ECG_Arrhythmia/`](Q2_ECG_Arrhythmia/)

This section contains the ECG analysis work, associated experiments and project documentation.

### Q3 — Audio Fingerprinting

**Focus:** Audio signal processing and music recognition using audio fingerprints.

Navigate to:

[`Q3_Audio_Fingerprinting/`](Q3_Audio_Fingerprinting/)

This component is divided into two sub-projects:

**Q3A — Sonic Signatures: Magical Mystery Tune**

[`Explore Q3A`](Q3_Audio_Fingerprinting/Q3A_Sonic_Signatures/)

Explores audio fingerprinting through:

- Short-Time Fourier Transform (STFT).
- Spectrogram analysis.
- Spectral peak detection.
- Constellation mapping.
- Hash-based fingerprint matching.
- Robustness evaluation under noisy conditions, pitch shifting and time scaling.

The directory contains the Python implementation, dependencies, analysis plots and detailed project report.

**Q3B — Signals to Softwares**

[`Explore Q3B`](Q3_Audio_Fingerprinting/Q3B_Signals_to_Softwares/)

Focuses on an interactive audio fingerprinting application, including song indexing, query-based recognition, spectrogram visualization, constellation maps, offset histograms and batch processing.

---

## Technologies Used

The projects involve computational tools and techniques including:

- **Python** — Implementation and signal processing.
- **Jupyter Notebook** — Interactive experiments and analysis.
- **NumPy and SciPy** — Numerical computation and signal processing.
- **OpenCV** — Image processing.
- **Librosa** — Audio analysis.
- **Matplotlib** — Data visualization.
- **Streamlit** — Interactive application development.
- **Git and GitHub** — Version control and project organization.

*Technologies are listed collectively; individual project dependencies may differ.*

---

## Documentation and Reports

The repository includes project-specific documentation and supporting material.

- Refer to the `README.md` files inside individual project directories for their respective introductions.
- Refer to the project reports for methodology, analysis and results.
- Explore the `docs/` directory for course-level reference documents.
- Q3A also contains supporting analysis plots and its detailed report.

---

## Exploring the Repository

If you are visiting this repository for the first time, the recommended navigation order is:

1. Start with the project directories to understand the three problem areas.
2. Open the individual README files for project-specific introductions.
3. Explore the notebooks and source code to understand the implementations.
4. Refer to the reports for the methodology and analysis.
5. Explore the supporting plots and documentation wherever available.

---

## Academic Context

**Course:** EE200 — Signals, Systems and Networks  
**Institution:** Indian Institute of Technology Kanpur

This repository is maintained as a public record of the course project work and its associated implementations and documentation.

---

## License

This repository is distributed under the MIT License. Refer to [`LICENSE`](LICENSE) for details.
