---
name: experimental-data-analysis
description: Process TDR/optical measurement data (.dat/.csv), extract complex refractive index, generate matplotlib visualizations
tags: [optics, nanophotonics, time-domain-reflectometry, visualization]
author: physicist-user
version: 1.0.0
platforms: [macos, linux]
---

# Experimental Data Analysis & Visualization

**Use when:** Processing time-domain reflectometry (TDR) or optical measurement data (.dat/.csv), extracting complex refractive index via Kramers-Kronig relations, generating matplotlib visualizations from experimental datasets in ~/Research.

## Procedure

1. **Inspect binary .dat files**: Use `terminal(head -N "path/to/file")` to preview first N lines and confirm format. Do NOT use `read_file()` on binary scientific formats — they fail with generic errors.
2. **Parse data structure**: Confirm column headers and units before scripting. Typical formats:
   - Frequency (Hz or THz), n(ω), κ(ω)
   - Wavelength (µm), response amplitude, phase
   - Raw TDR reflection coefficients
3. **Script graph generation**: Write Python script using matplotlib in project venv (`python3 -m scripts/graph_*.py`).
4. **Run via terminal**: Execute with `python3 path/to/script.py` — do NOT attempt inline code blocks for multi-line scripts (kernel resets between calls).
5. **Verify output**: Check generated PNGs exist at target paths before claiming success.

### Graphing Workflow

- Extract n and κ from averaged files first (`*_ave.dat`)
- Convert wavelength to frequency: f = c/λ where c = 3×10¹⁴ µm/s (speed of light)
- Handle NaN regions (material transparency windows) with conditional plotting
- Save high-res PNGs (dpi≥150) to `~/Research/silicon/` or specified output path

### Pitfall: Matrix Divide Errors

When converting wavelength→frequency, watch for zero-wavelength entries causing division-by-zero. Mask invalid entries before calculation using numpy boolean indexing.

## Physics Context

This skill covers:
- Time-domain reflectometry (TDR): R = (Z_L - Z_0)/(Z_L + Z_0)
- Complex refractive index extraction via Kramers-Kronig relations
- Silicon mid-IR optical properties (n ≈ 3.42 in transparency window)

## References

- [`matlab-workflow.md`](references/matlab-workflow.md): Legacy MATLAB script conversion guide
- [`tdr-extraction-guide.md`](references/tdr-extraction-guide.md): Kramers-Kronig relation implementation notes
- [`spectroscopy-format-reference.md`](references/spectroscopy-format-reference.md): Common optical data file formats

## Tools

- `terminal`: Binary file inspection, script execution
- `execute_code`: Inline validation, single-line parsing (not for multi-step scripts)
- `delegate_task`: Multi-step visualization when plot count > 2 or complex processing needed
