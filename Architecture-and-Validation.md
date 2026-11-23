# QuantaCrypt Studio — Architecture, Modules & Validation

**Version**: `2.2.0`  
**Repository**: `crvscience-quantacrypt-studio`

## Source Modules (`src/`)
- `src/complex.rs`
- `src/cryptanalysis.rs`
- `src/curriculum.rs`
- `src/density.rs`
- `src/gui.rs`
- `src/icon.rs`
- `src/lib.rs`
- `src/main.rs`
- `src/plotter.rs`
- `src/pqc_lattice.rs`
- `src/qkd.rs`
- `src/qudit.rs`
- `src/rng_sha256.rs`
- `src/statevector.rs`
- `src/stochastic_sim.rs`
- `src/workset.rs`

## Test Suites (`tests/`)
- `tests/integration_suite.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Preprint PDF: `Preprints/quantacrypt-studio-quantum-circuits-pqc.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
