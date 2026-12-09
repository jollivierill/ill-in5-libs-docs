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
- Watch mode: the new runs are reduced as they are measured

| Document | What you will find |
|---|---|
| [Overview (README)][sx-readme] | Features, how it works, quick start, examples, parameters |
| [Quick start][sx-quick] | A first rotation scan in a few lines |
| [Examples][sx-examples-readme] | Empty container, masks, energy grid and pixel grouping, watch mode, object-oriented interface |
| [Parameter reference][sx-params] | Every option, with its default value |
| [Troubleshooting][sx-faq] | Error messages and their causes |
| [Changes from the previous version][sx-changes] | Bugs fixed, and what changes for existing scripts |
| [Example scripts][sx-examples] | `example_reduction.py`, a complete reduction script, and the unit tests |

<!-- Link definitions. Keep in step with the nav in zensical.toml. -->

[algolibs-repo]: https://github.com/jollivierill/mtd-in5-algolibs
[sx-readme]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/README.md
[sx-quick]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/README.md#quick-start
[sx-examples-readme]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/README.md#examples
[sx-params]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/README.md#parameters
[sx-faq]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/README.md#troubleshooting
[sx-changes]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/README.md#changes-from-the-previous-version
[sx-examples]: https://github.com/jollivierill/mtd-in5-algolibs/tree/main/reductionlibSX/tests
