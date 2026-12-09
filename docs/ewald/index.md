# ewald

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

<!-- Link definitions. Keep in step with the nav in zensical.toml. -->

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
