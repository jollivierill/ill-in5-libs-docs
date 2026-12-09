# reductionlibSX

**Reduces IN5 single-crystal rotation scans in one call, using Mantid.**

`reductionlibSX` is the single-crystal companion of `reductionlib`, in the same
[`mtd-in5-algolibs`][algolibs-repo] repository. With a single `reduceSX(...)`
call it turns every raw file of a rotation scan into one normalised NXSPE file,
with the sample rotation angle Psi taken from the `SRot` log. The files are
ready for Horace or MSlice. Like `reductionlib`, it wraps Mantid's
**DirectILL** algorithms.

Main features:

- One NXSPE file per run, `Psi = (Offset − 180) − SRot` (Horace convention)
- A common elastic-peak reference (ELP) for every run, and vanadium normalisation
- Empty-container subtraction, one container for all runs or one per run
- Detector masks combined: counts threshold, whole tubes, mask file, vanadium
  diagnostics, 2θ range
- Energy grid common to all files, including the natural steps of the TOF channels
- Pixel grouping N × N, to reduce the file size and the Horace processing time
- **Automatic reduction** during the measurement (development version): the new
  runs are reduced as they are measured, and the reduction stops if the
  wavelength, acquisition mode, temperature, field or pressure setpoint changes

The stable version is `reductionlibSX/reductionlibSX.py`; the development
version, with the automatic reduction, is in `reductionlibSX/dev/`.

| Document | What you will find |
|---|---|
| [Overview (README)][sx-readme] | Features, quick start, examples, parameters, changes from the previous version |
| [Development version][sx-dev] | Automatic reduction: conditions checked, starting, following and stopping it |
| [User manual][sx-manual] | Full guide for non-specialists, stable and development versions |
| [Quick start][sx-quick] | A first rotation scan in a few lines |
| [Automatic reduction][sx-auto] | Reducing the new runs during the measurement |
| [Parameter reference][sx-params] | Every option, with its default value |
| [Recipes][sx-recipes] | Ready-to-use scripts for common cases |
| [Troubleshooting and FAQ][sx-faq] | Error messages and frequently asked questions |
| [Example scripts][sx-examples] | `example_reduction.py`, and in `dev/tests/` the automatic reduction from a terminal or from Workbench |

<!-- Link definitions. Keep in step with the nav in zensical.toml. -->

[algolibs-repo]: https://github.com/jollivierill/mtd-in5-algolibs
[sx-readme]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/README.md
[sx-dev]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/README.md
[sx-manual]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/docs/user_manual.md
[sx-quick]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/docs/user_manual.md#3-quick-start-your-first-rotation-scan
[sx-auto]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/docs/user_manual.md#8-automatic-reduction-during-the-measurement
[sx-params]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/docs/user_manual.md#9-complete-parameter-reference
[sx-recipes]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/docs/user_manual.md#10-ready-to-use-recipes
[sx-faq]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/docs/user_manual.md#12-troubleshooting-and-faq
[sx-examples]: https://github.com/jollivierill/mtd-in5-algolibs/tree/main/reductionlibSX/tests
