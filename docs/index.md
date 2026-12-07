---
icon: lucide/library
---

# IN5 data reduction and analysis libraries

This site gathers the documentation for the Python libraries used to reduce
and analyse data from **IN5**, the time-of-flight spectrometer at the
[Institut Laue-Langevin (ILL)](https://www.ill.eu/). The libraries run inside
[Mantid](https://www.mantidproject.org/).

Each library keeps its documentation in its own repository. This page
introduces each library briefly and links to its documents. The same links
are in the menu on the left.

| Library | Purpose | Repository |
|---|---|---|
| [**reductionlib**](#reductionlib) | Reduces IN5 data in one call, from raw NeXus files to S(Q, ω) and S(2θ, ω) | [`mtd-in5-algolibs`][algolibs-repo] |
| [**ewald**](#ewald) | Orients a single crystal: interactive Ewald construction in the scattering plane | [`ill-in5-xtal-orientation`][xtal-repo] |
| [**laueorient**](#laueorient) | Aligns a single crystal from back-scattering Laue images (OrientExpress), all crystal systems | [`ill-in5-laue`][laue-repo] |

---

## reductionlib

**Reduces IN5 time-of-flight data in one call, using Mantid.**

`reductionlib` turns raw IN5 NeXus files into normalised, background-subtracted
spectra, S(Q, ω) and S(2θ, ω), with a single `reduce(...)` call. It wraps
Mantid's official **DirectILL** algorithms, so you do not have to chain them
yourself. It can also process a whole series of samples, for example a
temperature scan, in one go.

Main features:

- Mantid run syntax (`"317129-317136"`, `"317129+317131"`) and batches of samples
- Normalisation to the monitor or the counting time, and to vanadium
- Subtraction of the empty container and cadmium, and of a flat background
- Detector masking by 2θ range, by detector ID or from a mask file
- Self-shielding (self-absorption) correction, with three Mantid methods
- Output to NeXus S(Q, ω) and S(2θ, ω), and to NXSPE for MSlice or Horace

| Document | What you will find |
|---|---|
| [Overview (README)][rl-readme] | Features, requirements, installation, quick start, output files, known limitations |
| [User manual][rl-manual] | Full guide for non-specialists, from a first reduction to advanced use |
| [Quick start][rl-quick] | A first reduction in a few lines |
| [Parameter reference][rl-params] | Every option, with its default value |
| [Recipes][rl-recipes] | Ready-to-use scripts for common cases |
| [Troubleshooting and FAQ][rl-faq] | Error messages and frequently asked questions |
| [Example scripts][rl-examples] | Runnable examples (`exampleA.py` … `exampleE.py`) |
| [Mantid bug reports][rl-bugs] | Mantid issues found while writing the library, with reproducers and patches |

---

## ewald

**Orients a single crystal in the scattering plane of IN5 or PANTHER.**

`ewald` draws the reciprocal-lattice plane of a crystal with the Ewald circle
and the region the detectors can reach. You turn the sample with a slider,
put a Bragg peak measured on the instrument onto the detector, and type the
goniometer angle Ω you read: the tool gives the reference angle Ω₀ to use
when building S(Q, ω). It also lists the Bragg reflections of the plane that
can be reached at a given wavelength, with their scattering angles 2θ.

Main features:

- Space group by symbol or number, lattice parameters, scattering plane (U, V)
- Allowed reflections from Mantid's space-group rules; without Mantid,
  lattice-centering rules only
- Sliders for the sample rotation ψ and the energy transfer ħω
- IN5 and PANTHER rotation conventions
- Works in Mantid Workbench, in Jupyter (`%matplotlib widget`) and in plain
  Python scripts

| Document | What you will find |
|---|---|
| [Overview (README)][ew-readme] | Purpose, installation, minimal example |
| [User manual][ew-manual] ([PDF][ew-pdf]) | Full guide: reading the figure, orientation procedure, options, troubleshooting |
| [Quick start][ew-quick] | A first figure in a few lines |
| [In Mantid Workbench][ew-workbench] | A Workbench session, with screenshots |
| [Orienting a crystal, step by step][ew-steps] | From a measured Bragg peak to Ω₀ |
| [Reference][ew-params] | Every option, with its default value |
| [Troubleshooting][ew-faq] | Error messages and their causes |
| [Example scripts][ew-examples] | `test_ewald_simple.py` (plain Python), `test_ewald_inside_mtd.py` (Workbench) |
| [Changelog][ew-changelog] | What changed in each version |
| [Releases][ew-releases] | Tagged versions (current: v1.0.0) |

---

## laueorient

**Aligns a single crystal from back-scattering Laue images (ILL OrientExpress).**

`laueorient` reads an OrientExpress image and draws the calculated Laue spots
on top of it. You rotate the crystal with sliders (Θ about the beam, Φ and Γ
about the two other axes) until the spots match, then read the corrections to
apply on the goniometers, or which crystal axes lie along the beam and the
vertical. It is used to prepare crystals before mounting them on IN5 or on a
triple-axis spectrometer.

Main features:

- All crystal systems, from a CIF file or from lattice parameters and a space
  group; axes as plane normals (hkl) or lattice directions [uvw], Miller–Bravais indices
- Space-group extinctions and neutron structure factors from the CIF (via `gemmi`),
  or uniform intensities weighted by the multiplicity
- Spots shown by size, by opacity (to see the lines of Bragg spots) or by colour
- **Report** button: crystal axes along the beam and the vertical, UB matrix
- Reads OrientExpress NeXus files (both cameras) and ordinary pictures;
  detector distance taken from the file
- Works in Mantid Workbench, in Jupyter, in plain Python scripts and from
  the command line (`laue-orient`)

| Document | What you will find |
|---|---|
| [Overview (README)][lo-readme] | Features, installation, quick start, non-cubic examples |
| [User manual][lo-manual] | Full guide: geometry and conventions, intensities, the window, alignment workflow, worked example |
| [Installation and start-up][lo-install] | Installing, starting from Mantid Workbench, a script or Jupyter |
| [Alignment workflow][lo-workflow] | From the first image to the corrections, with a worked example on Yb₃Ga₅O₁₂ |
| [Parameter reference][lo-params] | Every option, with its default value |
| [Command line][lo-cli] | `laue-orient` options |
| [Troubleshooting][lo-faq] | Common problems and what to do |
| [Example scripts][lo-examples] | OrientExpress (YbGG), non-cubic crystals, Mantid Workbench |
| [Changelog][lo-changelog] | What changed in each version |

---

## About this site

The site is built with [Zensical](https://zensical.org/) from the
[`ill-in5-libs-docs`][docs-repo] repository.

- [Markdown in 5 min](markdown.md): the Markdown syntax used on these pages

<!-- Link definitions: shared by GitHub and Zensical. Keep in step with the nav in zensical.toml. -->

[algolibs-repo]: https://github.com/jollivierill/mtd-in5-algolibs
[xtal-repo]: https://github.com/jollivierill/ill-in5-xtal-orientation
[laue-repo]: https://github.com/jollivierill/ill-in5-laue
[docs-repo]: https://github.com/jollivierill/ill-in5-libs-docs

[rl-readme]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/README.md
[rl-manual]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/docs/user_manual.md
[rl-quick]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/docs/user_manual.md#3-quick-start-your-first-reduction
[rl-params]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/docs/user_manual.md#8-complete-parameter-reference
[rl-recipes]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/docs/user_manual.md#9-ready-to-use-recipes
[rl-faq]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/docs/user_manual.md#11-troubleshooting-and-faq
[rl-examples]: https://github.com/jollivierill/mtd-in5-algolibs/tree/main/tests
[rl-bugs]: https://github.com/jollivierill/mtd-in5-algolibs/tree/main/docs/mantid-bug-report

[ew-readme]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/README.md
[ew-manual]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.md
[ew-pdf]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.pdf
[ew-quick]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.md#3-quick-start
[ew-workbench]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.md#31-in-mantid-workbench
[ew-steps]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.md#54-orienting-a-crystal-step-by-step
[ew-params]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.md#8-reference
[ew-faq]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.md#9-troubleshooting
[ew-examples]: https://github.com/jollivierill/ill-in5-xtal-orientation/tree/main/tests
[ew-changelog]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/CHANGELOG.md
[ew-releases]: https://github.com/jollivierill/ill-in5-xtal-orientation/releases

[lo-readme]: https://github.com/jollivierill/ill-in5-laue/blob/main/README.md
[lo-manual]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md
[lo-install]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#2-installation-and-start-up
[lo-workflow]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#7-alignment-workflow-and-worked-example
[lo-params]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#8-parameter-reference
[lo-cli]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#10-command-line
[lo-faq]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#12-troubleshooting
[lo-examples]: https://github.com/jollivierill/ill-in5-laue/tree/main/examples
[lo-changelog]: https://github.com/jollivierill/ill-in5-laue/blob/main/CHANGELOG.md
