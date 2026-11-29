# Data

Input data used by the hands-on sessions.

## Phantoms (Zenodo)

The simulation material uses placenta phantoms published on Zenodo:

- Record: [Zenodo 24591782](https://zenodo.org/records/24591782)
- Source folder in this repo: `material/data/phantoms/`

`material/handson/day2/simulation/setup.jl` downloads these files if missing:

- `ivs.phantom`
- `outer.phantom`

Notes:

- Keep large binary data out of git when possible.
- Prefer publishing datasets (for example on Zenodo) and downloading them in setup scripts.
