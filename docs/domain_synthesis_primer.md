# Interdisciplinary Primer & Glossary: Fractal Genomics, Poetics, and Sonification

## Executive Overview
This document serves as a comprehensive reference manual connecting concepts across molecular genetics, non-linear physics, computational linguistics, and acoustic signal processing.

---

## 1. Molecular Biology & Genomics Dictionary

* **Codon Degeneracy**: The redundancy of the genetic code, where 64 triplet codons specify 20 standard amino acids and 3 termination signals.
* **Open Reading Frame (ORF)**: A contiguous sequence of codons bounded by an initiation (Start: `ATG`) codon and a termination (Stop: `TAA`, `TAG`, `TGA`) codon, capable of being translated into protein.
* **Non-Coding Repetitive DNA**: Genomic regions (satellites, transposons) that do not code for proteins but display distinct self-similar, fractal repeat geometry across megabase scales.
* **Reading Frame Shift**: A genetic mutation or alignment offset that shifts the grouping of nucleotides into codons, drastically altering the downstream translation.

---

## 2. Chaos Theory & Fractal Geometry Glossary

* **Chaos Game Representation (CGR)**: A deterministic iterative mapping technique that translates 1D sequence alphabets into a 2D bounding polygon, preserving sequence memory at all sub-scales.
* **Frequency Chaos Game Representation (FCGR)**: A spatial histogram derived from CGR where pixel intensities reflect $k$-mer frequencies in specific sub-quadrants.
* **Detrended Fluctuation Analysis (DFA)**: A scaling analysis technique used to quantify long-range power-law correlations in non-stationary time series, returning the Hurst exponent ($H$).
* **Hurst Exponent ($H$)**:
  - $H = 0.50$: Uncorrelated random white noise (Brownian motion).
  - $0.50 < H < 1.00$: Persistent long-range correlations (self-similar fractal dynamics).
  - $H < 0.50$: Anti-persistent time series.

---

## 3. Acoustic Signal Processing & Sonification Terminology

* **Parameter-Mapped Sonification**: A data acoustic mapping technique where data dimension values directly control acoustic synthesis parameters (pitch, duration, timbre, volume).
* **Audification**: Direct translation of a data series into audio waveform samples without intermediate synthesis mapping.
* **ADSR Envelope**: Attack, Decay, Sustain, Release—the four time-series stages defining the amplitude shape of a synthesized musical note.

---

## 4. Computational Linguistics & Poetics Primer

* **Degree of Fractality ($D$)**: A mathematical metric measuring the spatial clustering of vocabulary words across a text relative to a randomly shuffled baseline ($D < 1$ indicates strong thematic clustering).
* **Iambic vs. Trochaic Cadence**: Rhythmic patterns of unstressed/stressed syllables in poetic verse, defining the underlying metric frequency envelope.
* **Zipf's Law**: An empirical power-law law stating that word frequency is inversely proportional to its frequency rank ($f(r) \sim 1/r^a$).

---

## 5. Summary Mapping Table

| Genomic Concept | Lyrical / Metric Equivalent | CGR / Fractal Mapping | Sonification Attribute |
| :--- | :--- | :--- | :--- |
| **Nucleotide ($A,C,G,T$)** | Phonetic Syllable | 2D Bounding Vertex $V_{s_k}$ | Pitch / Note Class |
| **Codon Triplet** | Metric Foot (Meter) | $4^3$ Sub-Quadrant Cell | Harmonic Chord / Instrument |
| **Start Codon ($ATG$)** | Strophic Accent / Downbeat | State Transition Anchor | Octave Transposition / Accent |
| **Exon Region** | Content Word Cluster ($D < 1$) | Dense Point Density | Main Melody Channel |
| **Intron Region** | Filler Syllable Noise ($D \approx 1$) | Diffuse Background Density | Muted / Filtered Stream |
