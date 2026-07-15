# mtDNA-smFISH

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18852757.svg)](https://doi.org/10.5281/zenodo.18852757)

Code and reproducible analysis for:

> **"Single-molecule mitochondrial DNA imaging reveals heteroplasmy dynamics shaped by developmental bottlenecks and selection in vivo"**
> Chandrasegaram R, Gottardo S, Dhawanjewar A, et al. *Developmental Cell* **61**(5), 1146–1161.e8 (2026). [https://doi.org/10.1016/j.devcel.2026.03.011](https://doi.org/10.1016/j.devcel.2026.03.011)

## Analyses

| Analysis | Description | Report | Source |
|----------|-------------|--------|--------|
| Heteroplasmy variance | NSC progeny heteroplasmy inheritance | [HTML](https://jvdalab.github.io/mtDNA-smFISH/smFISH_heteroplasmy_analysis.html) | [heteroplasmy_analysis/](heteroplasmy_analysis/) |
| Nucleoid imaging | mtDNA nucleoid quantification and colocalization | — | [imaging_analysis/](imaging_analysis/) |

## Repository Structure

```
mtDNA-smFISH/
├── heteroplasmy_analysis/      # NSC progeny heteroplasmy analysis
│   ├── data/                   # Raw data files
│   ├── smFISH_heteroplasmy_analysis.qmd
│   └── README.md               # Detailed instructions
├── imaging_analysis/           # mtDNA nucleoid imaging analysis
│   ├── cp_dp_colocalization.ijm
│   ├── cp_tfam_colocalization.ijm
│   ├── dp_tfam_colocalization.ijm
│   ├── cp_dp_mitochondrial_retention.ijm
│   └── README.md               # Fiji/ImageJ macro usage
└── docs/                       # GitHub Pages rendered reports
```

## Requirements

### Heteroplasmy Analysis
- **R** ≥ 4.4.2
- **Quarto** ≥ 1.4 (https://quarto.org)

### Imaging Analysis
- **Fiji/ImageJ** ≥ 1.53f

See individual analysis directories for specific package dependencies.
