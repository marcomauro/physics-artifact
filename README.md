# physics-artifact

Interactive physics explainers that run entirely in the browser, in English and Italian.

**Live site: https://marcomauro.github.io/physics-artifact/**

Each topic comes in two versions. A **technical** page for specialists has the formulas, the derivations and five figures computed from them. A **popular-science** page tells the same story for everyone, with plain language, "Example" and "In short" boxes, and experiments the reader can run.

The figures are not illustrations. Every curve, histogram and simulation is computed in the page from the formulas it states, and the numbers that the text quotes were checked against exact or known results.

## Pages

| Topic | Technical page | Popular page |
|---|---|---|
| Feynman path integrals | [Feynman Path Integrals](https://marcomauro.github.io/physics-artifact/feynman-path-integral/) | [Feynman's Sum over Histories](https://marcomauro.github.io/physics-artifact/path-integrals-explained/) |
| Spin glasses (Nobel 2021) | [Parisi Replica Symmetry Breaking](https://marcomauro.github.io/physics-artifact/replica-symmetry-breaking/) | [Spin Glasses and Parisi's Broken Symmetry](https://marcomauro.github.io/physics-artifact/spin-glasses-explained/) |
| Critical phenomena (Nobel 1982) | [The Renormalization Group](https://marcomauro.github.io/physics-artifact/renormalization-group/) | [Zooming Out: the Renormalization Group](https://marcomauro.github.io/physics-artifact/renormalization-explained/) |
| Entanglement (Nobel 2022) | [EPR, Bell Nonlocality and Quantum Teleportation](https://marcomauro.github.io/physics-artifact/epr-bell-teleportation/) | [Spooky Action at a Distance? Entanglement Explained](https://marcomauro.github.io/physics-artifact/entanglement-explained/) |
| Black-hole evaporation | [Hawking Radiation](https://marcomauro.github.io/physics-artifact/hawking-radiation/) | [Black Holes Are Not Completely Black](https://marcomauro.github.io/physics-artifact/hawking-explained/) |

### Feynman path integrals

**Technical** (`artifacts/feynman-path-integral.html`). Starts from the time-sliced propagator.
1. The sum over paths as a sum of phasors: Brownian-bridge samples coloured by phase.
2. Stationary phase and the classical limit: the Cornu spiral, and the stationary-phase approximation against the numerical integral.
3. Double slit and the Aharonov–Bohm phase, by composing paraxial free propagators.
4. Imaginary time: Metropolis Monte Carlo over Euclidean paths for the harmonic oscillator and the double well. Exact ψ₀, E₀ and E₁ come from inverse iteration.
5. Caustics, conjugate points and the Morse/Maslov index of the harmonic oscillator.

**Popular** (`artifacts/path-integrals-explained.html`). Every path contributes a rotating arrow.
1. Every point of the mirror reflects: the mirror and the diffraction grating.
2. Why a ball follows a single path.
3. Two slits, one electron at a time.
4. The lifeguard problem: light takes the quickest route, and refraction follows.

### Spin glasses and replica symmetry breaking

**Technical** (`artifacts/replica-symmetry-breaking.html`). The Sherrington–Kirkpatrick model.
1. Exact enumeration of small samples: the overlap distribution P_J(q) by Walsh–Hadamard transform, stable states, ground-state energies.
2. The replica-symmetric solution and its failure: negative entropy, the replicon eigenvalue, the de Almeida–Thouless line.
3. Parisi's hierarchical ansatz: nested blocks, ultrametric trees, the order reversal as n → 0.
4. Solving the Parisi variational problem: K-step Guerra–Talagrand bounds minimized with Nelder–Mead.
5. Pure states and non-self-averaging: Ruelle probability cascades, sampled.

**Popular** (`artifacts/spin-glasses-explained.html`).
1. Frustration: you cannot please everyone.
2. A landscape with many valleys.
3. Two copies and their overlap.
4. States organized like a family tree.
5. An order parameter that is a whole function.

### The renormalization group

**Technical** (`artifacts/renormalization-group.html`). RG transformations, scaling fields, exponents from eigenvalues.
1. Decimation: exact for the 1D chain, and the Migdal–Kadanoff recursion for any real d.
2. Block spins: 3×3 majority rule on 2D Ising configurations. Lattices of 243 and 81 sites per side are compared at equal size, and their crossing temperatures estimate T_c.
3. Monte Carlo renormalization group (Swendsen): y_t and y_h from correlation functions, with jackknife errors.
4. The Wilson–Fisher fixed point: the one-loop φ⁴ flow in 4 − ε dimensions, ν at O(ε) and O(ε²), and ξ read from the flow.
5. Finite-size scaling: Binder crossings, slopes at T_c, and a data collapse with a quality measure and a fit.

**Popular** (`artifacts/renormalization-explained.html`).
1. A magnet at its critical point: islands of every size, and the spin correlation versus distance.
2. Zooming out by majority vote.
3. The flow: what zooming does to the temperature.
4. Universality: the exact magnetizations of the square and triangular lattices share β = 1/8.
5. Finding the critical point with small simulations: Binder crossings.

### Entanglement, Bell nonlocality and teleportation

**Technical** (`artifacts/epr-bell-teleportation.html`). The EPR argument in Bohm's spin version, and local hidden-variable models.
1. EPR–Bohm correlations sampled from the Born rule, and B's state after A's result.
2. The CHSH inequality: quantum mechanics against Bell's 1964 local model, with repeated finite-N experiments.
3. Steering and no-signalling: steering ellipses for a family of pure and noisy states.
4. Entanglement, steering and nonlocality in mixed states: concurrence, the PPT criterion and the Horodecki criterion.
5. Quantum teleportation simulated with 8×8 density matrices: average fidelity against (2f + 1)/3 and the classical 2/3.

**Popular** (`artifacts/entanglement-explained.html`).
1. Twin coins: random, yet always opposite.
2. Bell's game: prepared answers win at most 75% of the time, entangled pairs about 85%.
3. Why entanglement cannot send a message: try it with a word of your choice.
4. Teleporting a quantum state, step by step.
5. Better than a fax? The 2/3 limit of every classical method.

### Hawking radiation

**Technical** (`artifacts/hawking-radiation.html`). Surface gravity, T_H = κ/2π, Bekenstein–Hawking entropy.
1. Collapse and the exponential redshift: the exact ray map of a null-shell collapse, and the Fulling–Davies energy flux tending to κ²/48π.
2. The thermal spectrum: the occupation number computed from the in-vacuum correlator. It is checked against Planck for the exponential map and becomes Planckian for the collapse within a few 1/κ.
3. Greybody factors: Regge–Wheeler scattering for scalars, photons and gravitons. The cross-section tends to 16πM² at low frequency and to 27πM² at high frequency, and the emitted powers agree with Page (1976).
4. Evaporation in SI units: temperature, entropy and lifetime versus mass, and the comparison with the cosmic microwave background.
5. Information: the Page curve from Haar-random pure states, and the Page time of an evaporating hole.

**Popular** (`artifacts/hawking-explained.html`).
1. How cold is a black hole? Temperature and size from a mountain to M87*, compared with the cosmic microwave background.
2. Light stretched near the horizon: a wave received from a collapsing star, and its exponential redshift.
3. A faint, grey glow: the computed photon spectrum against a perfect black body. The typical wavelength is about 14 horizon radii.
4. Evaporation and the final flash: lifetime versus mass, counting photons and gravitons.
5. Where does the information go? The Page curve from random quantum states.

## Features

- **Two languages.** Every text exists in English and Italian. The EN | IT switch is in the header, and the choice is stored in `localStorage` (`pi-lang`) and shared by all pages.
- **Light and dark themes.** The AUTO | ☀ | ☾ switch follows the system by default; the choice is stored in `pi-theme`. Canvas figures read the colour tokens, so they follow the theme too.
- **Computed, not drawn.** Simulations use seeded pseudo-random generators, so results are reproducible. Long computations run in short time slices, so the page stays responsive while they work.
- **No build dependencies.** Each page is a single HTML file with inline CSS and JavaScript. The only external resources are IBM Plex fonts (Google Fonts) and MathJax 3 (jsDelivr) for the formulas.
- **Works on phones.** Layouts are checked at desktop width and at about 400 px.

## Repository layout

```
artifacts/
  manifest.json              list of pages: drives the index (see below)
  <slug>.html                one self-contained page per artifact, in claude.ai artifact format
site/
  index.html                 template of the index page; cards are inserted at <!-- ARTIFACTS -->
scripts/build.py             wraps each artifact into a full HTML document and builds the index
.github/workflows/pages.yml  builds and deploys to GitHub Pages on every push to main
CLAUDE.md                    conventions and workflow notes for contributors
```

The built site goes to `_site/`, which is not committed. Each page has a stable URL, `https://marcomauro.github.io/physics-artifact/<slug>/`, and the index is at the root.

### Artifact format

The source files in `artifacts/` have no `<!doctype>`, `<html>`, `<head>` or `<body>`, so they can also be published as claude.ai artifacts. The `<title>`, `<meta>`, `<link>`, `<style>` and head scripts sit at the top of the file. `scripts/build.py` moves exactly that leading block into `<head>`, wraps the rest in `<body>`, and adds a "← Index" link.

### Manifest entries

```json
{
  "slug": "renormalization-group",
  "source": "renormalization-group.html",
  "level": "expert",
  "title":   { "en": "…", "it": "…" },
  "summary": { "en": "…", "it": "…" },
  "topics": ["statistical mechanics", "critical phenomena"],
  "updated": "2026-12-07"
}
```

- `slug` is the public URL path. It must match `[a-z0-9][a-z0-9-]*`, and it should never change once published.
- `level` is `expert` or `popular`; the index shows it as a badge.
- Cards appear on the index in manifest order.

## Preview locally

```sh
python3 scripts/build.py
python3 -m http.server -d _site 8000   # then open http://localhost:8000
```

Python 3 is the only requirement.

## Adding a page

1. Write `artifacts/<slug>.html` in the artifact format above, following the conventions in `CLAUDE.md`:
   - every text in both languages (`data-l="en"` / `data-l="it"`, and `tr('English', 'Italiano')` in scripts);
   - colours only through the CSS tokens;
   - MathJax for formulas.
2. Add its entry to `artifacts/manifest.json`. A technical page and its popular companion link to each other.
3. Build and check in a browser:
   - desktop and phone width;
   - light and dark theme;
   - both languages;
   - no console errors and no horizontal scroll.
   Check every number the text quotes against the computation.
4. Work on a branch and open a pull request. Merging into `main` deploys the site.
