# SciSims

Interactive simulations for exploring science.

**Live site:** https://nelurad.github.io/scisims/

SciSims is a growing set of browser-based simulations, grouped by subject. Physics and Biology live in this repo. NeuroSims has its own repo:

| Collection | Subject | Status | Repo |
|---|---|---|---|
| [NeuroSims](https://nelurad.github.io/neurosims/) | Neuroscience | Live | [nelurad/neurosims](https://github.com/nelurad/neurosims) |
| [PhysSims](https://nelurad.github.io/scisims/physics/) | Physics | Live | this repo, `physics/` |
| [BioSims](https://nelurad.github.io/scisims/biology/) | Biology | Live | this repo, `biology/` |
| Chemistry, Psychology, Earth and environment | | Coming soon | |

## How the site fits together

- `index.html` is the SciSims home page.
- `physics/` and `biology/` each hold a collection page and one folder per simulation (`<name>/index.html`, a single self-contained file, plus `thumb.png`).
- NeuroSims lives in [nelurad/neurosims](https://github.com/nelurad/neurosims). The home page links to it with a relative path (`../neurosims/`), so the same files work in two places:
  - **GitHub Pages:** `nelurad.github.io/scisims/` links to `nelurad.github.io/neurosims/`
  - **FSU hosting:** put this repo at the site root and NeuroSims in a `neurosims/` folder, e.g. `scisims.create.fsu.edu/` and `scisims.create.fsu.edu/neurosims/`

To add a new subject, make a folder for it (like `chemistry/`) with a collection page, and add a card for it in `index.html`.

## Using the simulations

The simulations are made for exploring science on your own, but anyone can use them. Link to any simulation directly, or embed it in a course site or LMS. Each simulation page has its embed code at the bottom, with a Copy button.

## License and credit

- **Content** (text and explanations): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Code:** MIT (see `LICENSE`)

Please credit: *Nelu Radpour, SciSims (https://nelurad.github.io/scisims/)*

## Feedback

Found a bug or a scientific inaccuracy, or want to request a simulation? Please [open an issue](https://github.com/nelurad/scisims/issues).

---

Made by [Nelu Radpour](https://nelurad.github.io/), Department of Psychology, Florida State University.
