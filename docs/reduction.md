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

See also the [reductionlib page](reductionlib/index.md).

## Single crystals: reductionlibSX

To reduce a single-crystal rotation scan to one NXSPE file per run, for
Horace or MSlice, use **reductionlibSX**: one `reduceSX(...)` call, with the
rotation angle Psi taken from the `SRot` log. It can also reduce the new runs
as they are measured (watch mode).

Everything is in the **[reductionlibSX README][sx-readme]**. Good places to start:

- [Quick start][sx-quick]
- [Examples][sx-examples]
- [Parameters][sx-params]
- [Troubleshooting][sx-faq]

See also the [reductionlibSX page](reductionlibSX/index.md).

[repo]: https://github.com/jollivierill/mtd-in5-algolibs
[rl-manual]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md
[rl-before]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md#2-before-you-start
[rl-quick]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md#3-quick-start-your-first-reduction
[rl-recipes]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md#9-ready-to-use-recipes
[rl-faq]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlib/docs/user_manual.md#11-troubleshooting-and-faq
[sx-readme]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/README.md
[sx-quick]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/README.md#quick-start
[sx-examples]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/README.md#examples
[sx-params]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/README.md#parameters
[sx-faq]: https://github.com/jollivierill/mtd-in5-algolibs/blob/main/reductionlibSX/README.md#troubleshooting
