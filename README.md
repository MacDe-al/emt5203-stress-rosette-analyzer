# EMT 5203 — 2D Stress and Strain Rosette Analyzer

A self-contained, responsive browser application for the EMT 5203 Experimental Stress Analysis practical exercise (2026/2027). It uses plain HTML, CSS and JavaScript; no packages, server, API keys or build step are required.

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari).
3. Select **2D Stress Analysis** or **Strain Rosette Analysis**, enter values and calculate.

## Deploy with GitHub Pages
1. Create a **public** GitHub repository, for example `emt5203-stress-rosette-analyzer`.
2. Upload `index.html`, `README.md` and `VALIDATION.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish. The application URL will normally be `https://YOUR-USERNAME.github.io/emt5203-stress-rosette-analyzer/`.
6. Submit both the public repository URL and the published application URL.

## Features
- Plane-stress transformation for σx, σy, τxy and a user-selected plane-normal angle.
- Principal stresses and directions, maximum in-plane shear stress, and stresses on the selected plane.
- Interactive SVG Mohr's circle and rotated stress-element illustration.
- Rectangular (0°, 45°, 90°) and delta (0°, 60°, 120°) strain-rosette calculations.
- Normal and engineering shear strain components, principal strains/directions, and principal stresses for isotropic linear elasticity under plane stress.
- Built-in example values and input validation.

## Equations and conventions
See the **Equations & Sign Convention** tab in the application. The main equations are also listed below.

### 2D stress analysis
Let `σavg = (σx + σy)/2`, `A = (σx − σy)/2`, and `R = sqrt(A² + τxy²)`.

- `σ1, σ2 = σavg ± R`
- `θp = 0.5 atan2(2τxy, σx − σy)`; the σ2 direction is `θp + 90°`.
- `σn = σavg + A cos(2θ) + τxy sin(2θ)`
- `τnt = −A sin(2θ) + τxy cos(2θ)`
- `τmax,in-plane = R`; the maximum-shear plane normals are `θp ± 45°` and the normal stress on those planes is `σavg`.

The angle `θ` is measured counter-clockwise from the positive x-axis to the outward normal of the selected plane.

### Strain rosettes
Rectangular rosette:
- `εx = ε0`
- `εy = ε90`
- `γxy = 2ε45 − ε0 − ε90`

Delta rosette:
- `εx = ε0`
- `εy = [2(ε60 + ε120) − ε0]/3`
- `γxy = 2(ε60 − ε120)/sqrt(3)`

Principal strains:
- `ε1,2 = (εx + εy)/2 ± sqrt{[(εx − εy)/2]² + (γxy/2)²}`
- `θε = 0.5 atan2(γxy, εx − εy)`

### Plane-stress constitutive equations
- `σx = E(εx + νεy)/(1 − ν²)`
- `σy = E(εy + νεx)/(1 − ν²)`
- `τxy = Eγxy/[2(1 + ν)]`
- `σ1 = E(ε1 + νε2)/(1 − ν²)`
- `σ2 = E(ε2 + νε1)/(1 − ν²)`

Strains entered in microstrain are converted to dimensionless strain. E is entered in GPa and converted to MPa. Stress outputs are MPa; strain outputs are microstrain and angles are degrees.

## Assumptions and sign conventions
- Homogeneous, isotropic, linearly elastic material and small deformation/strain.
- Plane stress: `σz = τxz = τyz = 0`.
- Tensile normal stress is positive. Engineering shear strain `γxy` follows the conventional tensorial relation `γxy = 2εxy`.
- Positive `τxy` acts in the positive y direction on the positive x face.
- Positive angles are counter-clockwise from +x. The principal direction is reported by `atan2` and is physically equivalent modulo 180°.
- Mohr's circle is drawn with positive shear upward, matching the displayed stress-transformation equation. Some textbooks plot the shear axis downward; the convention must not be mixed with the equations used here.

## Validation
See [`VALIDATION.md`](VALIDATION.md) for four independent hand-check cases and expected values.

## Limitations
This is an educational plane-stress calculator, not a certified design or safety tool. It assumes valid material properties and ideal strain-gauge alignment/bonding. It does not model temperature effects, gauge-factor correction, uncertainty, plasticity, anisotropy or three-dimensional stress states. Always independently verify results before using them in engineering decisions.
