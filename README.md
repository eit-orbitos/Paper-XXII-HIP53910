# Aperture-Transfer Limits and Interval-Certified Astrometric Diagnostics for Hubble Space Telescope Observations of HIP 53910

**Toni Mladenovski and Mihail Mladenski** · EIT Networks LLC, Tobyhanna, PA, USA  
[Preprint and supplementary information · DOI 10.5281/zenodo.25671217](https://doi.org/10.5281/zenodo.25671217) · 26 December 2026

The March and May 2004 Hubble acquisitions of Merak have similar nominal offsets from their Gaia DR3 predictions. Their lengths differ by 0.008247 arcsec, but their vector difference is 1.603296 arcsec. The east component changes sign in all four catalogue solutions. A single parallel-field reference leaves the absolute calibration unresolved.

## Read and reproduce

- [Main manuscript](Mladenovski_Mladenski_2026_Main_Manuscript.pdf) contains the two-guide bound, the transfer tests and their limitations.
- [Supplementary information](Mladenovski_Mladenski_2026_Supplementary_Information.pdf) includes the HST archive and external catalogue comparisons in sections S1–S6.
- [Numerical companion](Paper_XXII_Numerical_Companion.zip) includes derived inputs, comparison tables, exact witnesses and Python checks.
- [SHA-256 checksums](SHA256SUMS.txt) cover the PDFs, companion and this file.

Unpack the companion in a separate directory. Follow its README and use Python 3.12 with the pinned packages.

```sh
sha256sum -c SHA256SUMS.txt
python -B code/verify.py
```

The optional FITS check uses the two original MAST acquisitions, J8GI05F0Q and O8RU5TTKQ. The observations are available from the [Mikulski Archive for Space Telescopes](https://mast.stsci.edu/). See the [Gaia archive](https://gea.esac.esa.int/archive/) and the [NASA Exoplanet Archive entry for Merak](https://exoplanetarchive.ipac.caltech.edu/overview/bet%20UMa) for the catalogue records.

## Rights

The main manuscript and supplementary PDF are © 2026 the authors, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). This grant does not extend to the separate software or third-party material. Source archives retain their own terms.
