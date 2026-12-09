# reductionlib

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

<!-- Link definitions. Keep in step with the nav in zensical.toml. -->

[rl-readme]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/README.md
[rl-manual]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md
[rl-quick]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md#3-quick-start-your-first-reduction
[rl-params]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md#8-complete-parameter-reference
[rl-recipes]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md#9-ready-to-use-recipes
[rl-faq]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md#11-troubleshooting-and-faq
[rl-examples]: https://github.com/jollivierill/mtd-in5-algolibs/tree/main/reductionlib/tests
[rl-bugs]: https://github.com/jollivierill/mtd-in5-algolibs/tree/main/reductionlib/docs/mantid-bug-report
