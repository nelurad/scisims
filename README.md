# SciSims

Interactive simulations for science classes.

**Live site:** https://nelurad.github.io/scisims/

SciSims is the home page for a growing set of browser-based simulations, grouped by subject. Each collection lives in its own repository:

| Collection | Subject | Status | Repo |
|---|---|---|---|
| [NeuroSims](https://nelurad.github.io/neurosims/) | Neuroscience | Live | [nelurad/neurosims](https://github.com/nelurad/neurosims) |
| Biology, Chemistry, Physics, Psychology, Earth and environment | | Coming soon | |

## How the site fits together

This repo holds only the SciSims landing page. It links to each collection with a relative path (`../neurosims/`), so the same files work in two places without any changes:

- **GitHub Pages:** `nelurad.github.io/scisims/` links to `nelurad.github.io/neurosims/`
- **FSU hosting:** put this repo at the site root and each collection in a folder with its repo name, e.g. `scisims.create.fsu.edu/` and `scisims.create.fsu.edu/neurosims/`

To add a new collection, create its repo (named like `biosims`), add a card for it in `index.html`, and link to `../biosims/`.

## License and credit

- **Content** (text and explanations): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Code:** MIT (see `LICENSE`)

Please credit: *Nelu Radpour, SciSims (https://nelurad.github.io/scisims/)*

## Feedback

Found a bug or a scientific inaccuracy, or want to request a simulation? Please [open an issue](https://github.com/nelurad/scisims/issues).

---

Made by [Nelu Radpour](https://nelurad.github.io/), Department of Psychology, Florida State University.
