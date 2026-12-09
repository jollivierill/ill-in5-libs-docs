# Reduction

Two libraries reduce IN5 data with Mantid. Both are in the
[`mtd-in5-algolibs`][repo] repository, each in its own folder.

## Powders and liquids: reductionlib

To turn raw IN5 NeXus files into S(Q, ω) and S(2θ, ω), use **reductionlib**:
one `reduce(...)` call, with normalisation, empty-container and cadmium
subtraction, masks and self-shielding correction. It also processes a series
of samples, for example a temperature scan, in one go.

Everything is in the **[reductionlib user manual][rl-manual]**. Good places to start:

- [Before you start][rl-before]
- [Quick start: your first reduction][rl-quick]
- [Ready-to-use recipes][rl-recipes]
- [Troubleshooting and FAQ][rl-faq]

See also the [reductionlib entry on the home page](index.md#reductionlib).

## Single crystals: reductionlibSX

To reduce a single-crystal rotation scan to one NXSPE file per run, for
Horace or MSlice, use **reductionlibSX**: one `reduceSX(...)` call, with the
rotation angle Psi taken from the `SRot` log. Its development version also
reduces the new runs automatically during the measurement, and stops if the
measurement conditions change.

Everything is in the **[reductionlibSX user manual][sx-manual]**. Good places to start:

- [Before you start][sx-before]
- [Quick start: your first rotation scan][sx-quick]
- [Automatic reduction during the measurement][sx-auto]
- [Ready-to-use recipes][sx-recipes]
- [Troubleshooting and FAQ][sx-faq]

See also the [reductionlibSX entry on the home page](index.md#reductionlibsx).

[repo]: https://github.com/jollivierill/mtd-in5-algolibs
[rl-manual]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md
[rl-before]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md#2-before-you-start
[rl-quick]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md#3-quick-start-your-first-reduction
[rl-recipes]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md#9-ready-to-use-recipes
[rl-faq]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md#11-troubleshooting-and-faq
[sx-manual]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/docs/user_manual.md
[sx-before]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/docs/user_manual.md#2-before-you-start
[sx-quick]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/docs/user_manual.md#3-quick-start-your-first-rotation-scan
[sx-auto]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/docs/user_manual.md#8-automatic-reduction-during-the-measurement
[sx-recipes]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/docs/user_manual.md#10-ready-to-use-recipes
[sx-faq]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/dev/docs/user_manual.md#12-troubleshooting-and-faq
