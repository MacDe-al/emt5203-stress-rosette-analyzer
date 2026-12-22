# Validation record — EMT 5203 analyzer

The following cases use hand calculations from the equations in `README.md`. Values are rounded for display; small differences in the last decimal place are rounding only. Enter the stated inputs in the application and compare its output with the expected values.

## Case 1 — 2D stress, combined normal and shear stress

**Inputs:** σx = 80 MPa; σy = 20 MPa; τxy = +30 MPa; selected plane normal θ = 30°.

Hand calculation:
- σavg = (80 + 20)/2 = 50 MPa.
- A = (80 − 20)/2 = 30 MPa.
- R = √(30² + 30²) = 42.4264 MPa.
- σ1 = 92.4264 MPa; σ2 = 7.5736 MPa.
- θp = ½ atan2(60,60) = 22.5°; σ2 direction = 112.5°.
- τmax = 42.4264 MPa; normal stress on max-shear planes = 50 MPa.
- At θ = 30°: σn = 50 + 30 cos60° + 30 sin60° = 90.9808 MPa.
- τnt = −30 sin60° + 30 cos60° = −10.9808 MPa.

**Expected application output:** σ1 92.426 MPa; σ2 7.574 MPa; θp 22.500°; τmax 42.426 MPa; σn 90.981 MPa; τnt −10.981 MPa.

## Case 2 — 2D stress, uniaxial state

**Inputs:** σx = 100 MPa; σy = 40 MPa; τxy = 0 MPa; selected plane normal θ = 0°.

Hand calculation:
- σavg = 70 MPa; A = 30 MPa; R = 30 MPa.
- σ1 = 100 MPa; σ2 = 40 MPa; θp = 0°.
- τmax = 30 MPa; max-shear planes at +45° and −45°; normal stress on those planes = 70 MPa.
- At θ = 0°: σn = 100 MPa; τnt = 0 MPa.

**Expected application output:** σ1 100.000 MPa; σ2 40.000 MPa; θp 0.000°; τmax 30.000 MPa; σn 100.000 MPa; τnt 0.000 MPa.

## Case 3 — Rectangular strain rosette

**Inputs:** ε0 = 500 με; ε45 = 400 με; ε90 = 100 με; E = 200 GPa; ν = 0.30.

Hand calculation:
- εx = 500 με; εy = 100 με.
- γxy = 2(400) − 500 − 100 = 200 με.
- εavg = 300 με; radius = √(200² + 100²) = 223.6068 με.
- ε1 = 523.6068 με; ε2 = 76.3932 με.
- θε = ½ atan2(200,400) = 13.2825°.
- Convert E = 200,000 MPa and strains to dimensionless values.
- σ1 = E(ε1 + νε2)/(1 − ν²) = 120.1153 MPa.
- σ2 = E(ε2 + νε1)/(1 − ν²) = 51.3132 MPa.
- Resolved components: σx = 120.8791 MPa; σy = 43.9560 MPa; τxy = 15.3846 MPa.

**Expected application output:** εx 500 με; εy 100 με; γxy 200 με; ε1 523.607 με; ε2 76.393 με; θ 13.283°; σ1 120.115 MPa; σ2 51.313 MPa.

## Case 4 — Delta strain rosette

**Inputs:** ε0 = 500 με; ε60 = 286.6025 με; ε120 = 113.3975 με; E = 200 GPa; ν = 0.30.

These readings are generated from the same strain state as Case 3, using the delta-rosette strain transformation. Hand calculation:
- εx = ε0 = 500 με.
- εy = [2(286.6025 + 113.3975) − 500]/3 = 100 με.
- γxy = 2(286.6025 − 113.3975)/√3 = 200 με.
- Therefore ε1 = 523.6068 με; ε2 = 76.3932 με; θε = 13.2825°.
- With E = 200,000 MPa and ν = 0.30: σ1 = 120.1153 MPa; σ2 = 51.3132 MPa.

**Expected application output:** εx 500 με; εy 100 με; γxy 200 με; ε1 523.607 με; ε2 76.393 με; θ 13.283°; σ1 120.115 MPa; σ2 51.313 MPa.

## Validation conclusion
The rectangular and delta rosettes recover the same in-plane strain components for measurements representing the same physical strain state. The stress transformation cases agree with the Mohr-circle radius and standard plane-stress transformation equations. The expected values above provide the independent comparison targets for manual verification.
