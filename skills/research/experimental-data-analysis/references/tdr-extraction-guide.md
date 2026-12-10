# TDR & Kramers-Kronig Implementation Notes

## File Format Specification

### Silicon Average Data (`.dat`)
Columns: `frequency_Hz  n(w)  kappa(w)`

- Frequency in Hz (typically ~6×10¹³ to ~1.5×10¹⁵ Hz = 60-150 THz)
- Real refractive index n(ω) ≈ 3.42 for silicon in mid-IR
- Imaginary part κ(ω) may be `nan` where silicon is IR-transparent

### Raw TDR Reflection Coefficients
Columns: `wavelength_um  response_value`

- Wavelength measured in micrometers (typically 2.0-5.0 µm)
- Response: normalized reflection amplitude or phase-equivalent metric
- Requires conversion to frequency domain and calibration before n/κ extraction

## Kramers-Kronig Relations

For extracting n(ω) from absorption measurements:

```
n(ω) = 1 + (2/π) * P ∫[0 to ∞] [ω'·κ(ω')] / [(ω')² - ω²] dω'
```

Where:
- P denotes Cauchy principal value
- Integration extends from zero frequency to infinity
- Requires κ(ω) known across entire spectral range (extrapolation needed at band edges)

## Material Properties Reference

### Silicon (Si) in Mid-Infrared
- Transparency window: ~1.2-8 µm (37-250 THz)
- Real part n ≈ 3.42 (relatively constant across transparency window)
- Low absorption: κ ≪ 1, often negligible in mid-IR except at phonon resonances
- Reststrahlen bands appear beyond ~9 µm where κ increases sharply

## Calibration Workflow

1. Measure freespace reference first (n=1)
2. Measure sample transmission/reflection
3. Normalize to freespace: R_sample = R_measured / R_freespace
4. Apply TDR analysis: Z_L from reflection coefficient
5. Extract n via impedance relation: n ≈ √(ε_r) for non-magnetic materials

## Common Pitfalls

| Issue | Cause | Fix |
|-------|-------|-----|
| Division by zero | Zero wavelength in f=c/λ conversion | Mask entries where λ≈0 before dividing |
| NaN regions in κ | Material transparency window | Use conditional plotting; mark transition points |
| Frequency scaling errors | Mixing Hz and THz units | Explicitly convert: f_THz = f_Hz / 1e12 |
| Phase unwrapping needed | Wrapped interferometric data | Apply phase unwrapping before n extraction |

## Quick Reference Commands

```bash
# Inspect binary .dat file
head -60 "/path/to/file"

# Convert wavelength to frequency safely
awk 'NR>0 && $1>0 {print 299792458/($1*1e6)}' file.dat

# Generate plots
python3 scripts/generate_complex_index_plots.py

# Run in project venv
cd ~/Research && python3 -m scripts/generate_complex_index_plots
```
