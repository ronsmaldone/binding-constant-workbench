# Binding Constant Workbench

A browser-based teaching tool for supramolecular host–guest chemistry. It fits binding constants and works out stoichiometry from NMR, UV-Vis / fluorescence, and ITC data. Everything is in one self-contained file, `index.html`: open it in any modern browser. It needs no installation or server, and it works offline (only the Geist web font loads from the internet, with a system-font fallback).

## Features

- **Titration fit (NMR shift or UV-Vis / fluorescence)**
  - Fits 1:1, 1:2 (HG₂) and 2:1 (H₂G) models using exact speciation.
  - Can fit several protons or wavelengths together with one shared K.
  - Dilution is handled because every point uses its own total concentrations.
  - Reports K ± SE, Kd, ΔG°, residuals, speciation and the SSR-vs-log K error surface.
  - Compares models by AICc, Akaike weights and an F-test against 1:1.
  - Data can be pasted from Excel, and a helper builds concentrations from the volumes added.
- **Spectra → peaks**
  - Loads one spectrum per titration point: CSV/TXT (x,y, or one x column with many y columns), TopSpin `totxt`, or JCAMP-DX (AFFN/ASDF compressed).
  - You mark windows around peaks or pick wavelengths; it reads the peak position (parabolic top, half-height centroid, or intensity-weighted multiplet centre) or the absorbance.
  - One button sends the values to the titration or Job plot table.
- **ITC**
  - Fits n, K and ΔH for one set of identical sites, with the standard correction for volume displaced from the cell.
  - Optional heat-of-dilution term.
  - Reports ΔG°, −TΔS°, ΔS° and the Wiseman c-value.
  - Can integrate a raw thermogram (time vs. power) into heats per injection.
- **Job plot**: method of continuous variation with branch-line intersection, for NMR Δδ·[obs]₀ or ΔA.
- **Method notes**: the equations and good-practice guidance.

## Fitting method

For each trial K, the signal is linear in δ or ε, so those are solved exactly by linear least squares. Models with one K use a log K grid scan followed by golden-section refinement; models with two K use a grid followed by Nelder–Mead. Standard errors come from the full Jacobian: Cov = s²(JᵀJ)⁻¹.

The 1:1 NMR example matches the original Excel workbook (`NMR_Binding_Constant_and_Job_Plot.xlsx`): Ka = 2468 M⁻¹, δfree = 7.2498 ppm, Δδ = 0.6220 ppm.

## Limitations

- NMR is assumed to be in fast exchange (one averaged signal).
- Errors are assumed to be on the signal only.
- Native instrument formats (Bruker fid, MicroCal `.itc`) and JCAMP NTUPLES files aren't read; export them as text or XY JCAMP first.
- All example and demo data are synthetic.
