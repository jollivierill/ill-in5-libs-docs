---
icon: lucide/library
---

# IN5 data reduction and analysis libraries

This site gathers the documentation for the Python libraries used to reduce
and analyse data from **IN5**, the time-of-flight spectrometer at the
[Institut Laue-Langevin (ILL)](https://www.ill.eu/), to plan its beam time and
to watch the computers used. The data libraries run inside
[Mantid](https://www.mantidproject.org/); the scan tool in5-roi runs on its
own, the planner in a web browser and the system monitor on any Linux computer.

Each library keeps its documentation next to its code on GitHub; the two
reduction libraries share the `mtd-in5-algolibs` repository. Each library
has a page on this site, with its features and links to its documents: click
its name below or in the menu on the left. The entries under a name in the menu
open the library's documents directly.

| Library | Purpose | Repository |
|---|---|---|
| [**reductionlib**](reductionlib/index.md) | Reduces IN5 data in one call, from raw NeXus files to S(Q, ω) and S(2θ, ω) | [`mtd-in5-algolibs/reductionlib`][rl-dir] |
| [**reductionlibSX**](reductionlibSX/index.md) | Reduces IN5 single-crystal rotation scans to one NXSPE file per run, for Horace or MSlice | [`mtd-in5-algolibs/reductionlibSX`][sx-dir] |
| [**ewald**](ewald/index.md) | Orients a single crystal: interactive Ewald construction in the scattering plane | [`ill-in5-xtal-orientation`][xtal-repo] |
| [**laueorient**](laueorient/index.md) | Aligns a single crystal from back-scattering Laue images (OrientExpress), all crystal systems | [`ill-in5-laue`][laue-repo] |
| [**in5-roi**](in5-roi/index.md) | Follows a region of the detector (e.g. a Bragg peak) through a scan: intensity versus the scanned variable, CSV export | [`ill-in5-slits-scans`][roi-repo] |
| [**ganttplan**](ganttplan/index.md) | Plans the IN5 schedule: interactive Gantt chart of the reactor cycles, propositions, allocated experiments and users' availability | [`gantt-schedule/planner`][gp-dir] |
| [**sysmon**](sysmon/index.md) | Watches a Linux computer: CPU, memory and network over the last minutes, with a warning before the memory is full | [`ill-in5-utils/sysmon`][sm-dir] |

---

## About this site

The site is built with [Zensical](https://zensical.org/) from the
[`ill-in5-libs-docs`][docs-repo] repository.

- [Markdown in 5 min](markdown.md): the Markdown syntax used on these pages

<!-- Link definitions. Keep in step with the nav in zensical.toml. -->

[xtal-repo]: https://github.com/jollivierill/ill-in5-xtal-orientation
[laue-repo]: https://github.com/jollivierill/ill-in5-laue
[roi-repo]: https://github.com/jollivierill/ill-in5-slits-scans
[docs-repo]: https://github.com/jollivierill/ill-in5-libs-docs
[rl-dir]: https://github.com/jollivierill/mtd-in5-algolibs/tree/main/reductionlib
[sx-dir]: https://github.com/jollivierill/mtd-in5-algolibs/tree/main/reductionlibSX
[gp-dir]: https://github.com/jollivierill/gantt-schedule/tree/master/planner
[sm-dir]: https://github.com/jollivierill/ill-in5-utils/tree/main/sysmon
