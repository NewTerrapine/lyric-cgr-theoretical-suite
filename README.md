# Lyric-CGR Theoretical Suite (v3)

**Song lyrics as fractal filters for genomic information**

This repository contains the theoretical framework, algorithmic specification, interdisciplinary primer, and an example filtered data matrix for a novel cross-domain pipeline that treats human song lyrics as multi-scale, self-similar fractal filters over DNA/RNA sequence streams.

The core idea is to:

1. Embed a genomic sequence into a 2-D Chaos Game Representation (CGR) trajectory.
2. Derive a rhythmic / metric filter envelope from song lyrics using Detrended Fluctuation Analysis (DFA) and the Hurst exponent.
3. Apply the lyrical mask to the CGR coordinates, preferentially retaining biologically meaningful regions (ORFs, start/stop signals, dense content-like clusters).
4. Parameter-map the filtered result into sonification (MIDI / audio).

---

## Repository Structure

```
lyric-cgr-theoretical-suite/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── theoretical_framework.md      # Mathematical & biological thesis
│   ├── algorithmic_pipeline.md       # Detailed transformation pipeline + pseudocode
│   └── domain_synthesis_primer.md    # Glossary & cross-domain mapping table
└── data/
    └── lyric_genomic_matrix.csv      # Example 120-row filtered CGR + lyric matrix
```

---

## Documents

| File | Description |
|------|-------------|
| [theoretical_framework.md](docs/theoretical_framework.md) | Formal thesis linking CGR geometry, multifractal properties of lyrics (DFA / Hurst), and the cross-domain filtering mechanism. |
| [algorithmic_pipeline.md](docs/algorithmic_pipeline.md) | Step-by-step algorithmic modules (CGR generator, lyric Hurst mask, filter application, sonification parameter mapping) with Python-style pseudocode and CLI sketch. |
| [domain_synthesis_primer.md](docs/domain_synthesis_primer.md) | Shared glossary across genomics, fractal geometry, sonification, and poetics, plus a summary mapping table. |

---

## Example Data

`data/lyric_genomic_matrix.csv` contains a short illustrative run of the pipeline. Columns include:

- Sequence position and nucleotide / codon / reading frame
- CGR coordinates `(cgr_x, cgr_y)` and 3-mer sub-quadrant
- Lyric syllable, stress weight, local Hurst estimate
- Filter retention flag
- Mapped MIDI note and frequency

This matrix can be used as a reference for implementing the full pipeline or for generating short sonification examples.

---

## Status

This is a **theoretical + specification** release (v3). A complete reference implementation (`lyric_cgr_filter.py` and supporting modules) is planned but not yet included.

---

## Citation / Attribution

If you use or build upon this framework, please cite or link back to this repository.

---

## License

MIT License — see [LICENSE](LICENSE).
