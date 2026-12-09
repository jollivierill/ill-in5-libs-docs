# laueorient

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

<!-- Link definitions. Keep in step with the nav in zensical.toml. -->

[lo-readme]: https://github.com/jollivierill/ill-in5-laue/blob/main/README.md
[lo-manual]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md
[lo-install]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#2-installation-and-start-up
[lo-workflow]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#7-alignment-workflow-and-worked-example
[lo-params]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#8-parameter-reference
[lo-cli]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#10-command-line
[lo-faq]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#12-troubleshooting
[lo-examples]: https://github.com/jollivierill/ill-in5-laue/tree/main/examples
[lo-changelog]: https://github.com/jollivierill/ill-in5-laue/blob/main/CHANGELOG.md
