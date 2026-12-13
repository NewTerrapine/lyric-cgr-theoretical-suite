# Algorithmic & Transformation Specification: Lyrical Fractal Filter Pipeline

## Executive Architecture Overview
This specification details the mathematical transformations, data structures, and algorithmic execution steps required to ingest DNA/RNA sequence data, construct 2D CGR trajectories, derive lyrical metric filter envelopes via DFA, and output parameter-mapped sonification files.

```
       [ DNA Sequence Input ]             [ Song Lyric / Meter Input ]
                 │                                    │
                 ▼                                    ▼
       [ 2D CGR Trajectory ]              [ Syllabic DFA Hurst Scaling ]
                 │                                    │
                 └──────────────────┬─────────────────┘
                                    ▼
                      [ Cross-Domain Filter Mask ]
                                    │
                                    ▼
                     [ Filtered CGR Coordinate Set ]
                                    │
                                    ▼
                     [ Parameter-Mapped Sonification ]
                                    │
                         ┌──────────┴──────────┐
                         ▼                     ▼
                    [ WAV Audio ]        [ MIDI File ]
```

---

## 1. Algorithmic Modules

### Module 1: Vectorized CGR Generator
```python
def generate_cgr_coordinates(sequence: str) -> np.ndarray:
    vertices = {
        'A': np.array([0.0, 1.0]),
        'C': np.array([1.0, 1.0]),
        'G': np.array([1.0, 0.0]),
        'T': np.array([0.0, 0.0])
    }
    coords = np.zeros((len(sequence), 2), dtype=np.float64)
    curr = np.array([0.5, 0.5])
    for i, base in enumerate(sequence):
        curr = 0.5 * (curr + vertices.get(base, curr))
        coords[i] = curr
    return coords
```

### Module 2: Lyric Rhythmic Envelope & DFA Hurst Estimator
```python
def compute_lyric_hurst_mask(syllable_stresses: list, length: int) -> np.ndarray:
    # Interpolate stress values across target sequence length
    raw_env = np.interp(
        np.linspace(0, len(syllable_stresses) - 1, length),
        np.arange(len(syllable_stresses)),
        syllable_stresses
    )
    # Detrended Fluctuation Analysis (DFA) proxy calculation
    integrated = np.cumsum(raw_env - np.mean(raw_env))
    window_sizes = np.array([4, 8, 16, 32, 64])
    fluctuations = []
    for w in window_sizes:
        num_windows = len(integrated) // w
        if num_windows == 0:
            continue
        reshaped = integrated[:num_windows * w].reshape((num_windows, w))
        x = np.arange(w)
        detrended = np.zeros_like(reshaped)
        for i in range(num_windows):
            poly = np.polyfit(x, reshaped[i], 1)
            detrended[i] = reshaped[i] - np.polyval(poly, x)
        fluctuations.append(np.sqrt(np.mean(detrended**2)))
    
    # Estimate Hurst exponent H from slope of log(w) vs log(F(w))
    if len(fluctuations) > 1:
        H, _ = np.polyfit(np.log(window_sizes[:len(fluctuations)]), np.log(fluctuations), 1)
    else:
        H = 0.70
    
    # Construct normalized sigmoid filter mask
    mask = 1.0 / (1.0 + np.exp(-(raw_env + (H - 0.5) * 2.0)))
    return mask
```

### Module 3: Cross-Domain Convolution & Mask Filtering
```python
def apply_fractal_filter(cgr_coords: np.ndarray, mask: np.ndarray, threshold: float = 0.5):
    retained_indices = np.where(mask >= threshold)[0]
    return cgr_coords[retained_indices], retained_indices
```

### Module 4: Parameter-Mapped Sonification Engine
1. **Pitch Assignment**: Map nucleotide bases and reading-frame codons to pentatonic / diatonic MIDI scales:
   - Base `A` → Pitch C4 (MIDI 60)
   - Base `C` → Pitch E4 (MIDI 64)
   - Base `G` → Pitch G4 (MIDI 67)
   - Base `T` → Pitch C5 (MIDI 72)
2. **Genetic Triggers**:
   - `ATG` (Start Codon) → Octave transpose +12, duration × 2.0, accent velocity 127.
   - `TAA`/`TAG`/`TGA` (Stop Codons) → Rest cadence duration 2.0 beats.
3. **CGR Distance Volume Modulation**:
   $$V(i) = \text{clamp}\left( 127 \times \left(1.0 - \|\text{CGR}_i - (0.5, 0.5)\|\right), 40, 127 \right)$$

---

## 2. API & Command Line Interface
The reference implementation provides a unified CLI:
`python lyric_cgr_filter.py --seq-len 5000 --threshold 0.55 --output-dir /workspace/out`
