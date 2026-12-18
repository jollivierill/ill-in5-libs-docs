# ill-in5-libs-docs — documentation site of the IN5 libraries

Source of the documentation site of the Python libraries used to reduce and
analyse data from **IN5**, the time-of-flight spectrometer at the
[Institut Laue-Langevin (ILL)](https://www.ill.eu/), of the tool that plans its
beam time and of a system monitor:

**<https://jollivierill.github.io/ill-in5-libs-docs/>**

The site is a portal: it introduces each library and links to its documents
(README, user manual, examples, changelog), which stay in the library's own
repository, next to its code. It is built with [Zensical](https://zensical.org/)
and published on GitHub Pages at every push to `main`.

## Libraries

| Library | Purpose | Repository |
|---|---|---|
| **reductionlib** | Reduces IN5 data in one call, from raw NeXus files to S(Q, ω) and S(2θ, ω) (powders, liquids) | [`mtd-in5-algolibs/reductionlib`](https://github.com/jollivierill/mtd-in5-algolibs/tree/main/reductionlib) |
| **reductionlibSX** | Reduces IN5 single-crystal rotation scans to one NXSPE file per run, for Horace or MSlice | [`mtd-in5-algolibs/reductionlibSX`](https://github.com/jollivierill/mtd-in5-algolibs/tree/main/reductionlibSX) |
| **ewald** | Orients a single crystal: interactive Ewald construction in the scattering plane | [`ill-in5-xtal-orientation`](https://github.com/jollivierill/ill-in5-xtal-orientation) |
| **laueorient** | Aligns a single crystal from back-scattering Laue images (OrientExpress) | [`ill-in5-laue`](https://github.com/jollivierill/ill-in5-laue) |
| **in5-roi** | Follows a region of the detector (e.g. a Bragg peak) through a scan: intensity versus the scanned variable | [`ill-in5-slits-scans`](https://github.com/jollivierill/ill-in5-slits-scans) |
| **ganttplan** | Plans the IN5 schedule: interactive Gantt chart replacing the `plan` overview | [`gantt-schedule/planner`](https://github.com/jollivierill/gantt-schedule/tree/master/planner) |
| **sysmon** | Watches a Linux computer: CPU, memory and network, with a warning before the memory is full | [`ill-in5-utils/sysmon`](https://github.com/jollivierill/ill-in5-utils/tree/main/sysmon) |

## Layout

```text
ill-in5-libs-docs/
├── zensical.toml               # site settings and left menu (nav)
├── requirements.txt            # Python packages to build the site
├── docs/                       # the pages
│   ├── index.md                # home page: introduction and table of the libraries
│   ├── reductionlib/index.md   # one page per library: features and its documents
│   ├── reductionlibSX/index.md
│   ├── ewald/index.md
│   ├── laueorient/index.md
│   ├── in5-roi/index.md
│   ├── ganttplan/index.md
│   ├── sysmon/index.md
│   ├── reduction.md            # user guide: reductionlib, reductionlibSX
│   ├── orientation.md          # user guide: ewald, laueorient
│   ├── scans.md                # user guide: in5-roi
│   ├── planning.md             # user guide: ganttplan
│   ├── monitoring.md           # user guide: sysmon
│   ├── faq.md
│   ├── markdown.md             # Markdown in 5 min
│   └── stylesheets/extra.css   # larger text, bold top-level menu entries
└── .github/workflows/docs.yml  # build and deploy to GitHub Pages
```

## Preview the site locally

```bash
python -m venv .zensicate_env            # once; the folder is ignored by git
source .zensicate_env/bin/activate
pip install -r requirements.txt

zensical serve                           # http://localhost:8000, reloads on every change
zensical build --clean                   # or: build the static site into site/
```

## Publishing

Every push to `main` runs the [Documentation workflow](.github/workflows/docs.yml):
a *build* job runs `zensical build --clean`, then a *deploy* job publishes `site/`
on GitHub Pages. It can also be started by hand from the Actions tab
(*Run workflow*). The site is updated about a minute later.

## Adding or changing a library

Each library has its own page, `docs/<library>/index.md`: features, a table of
its documents, and the link definitions at the bottom (`[rl-readme]: https://...`).
In the menu, a click on the library's title opens this page; the entries under
the title open the documents in the library's repository.

The links to a library's documents are written in **two places**, to keep in step:

1. **`zensical.toml`**, `nav`: the menu group of the library. Its first entry is
   the library's page (`"reductionlib/index.md"`), then one entry per document.
2. **`docs/<library>/index.md`**: the library's page.

For a new library, also add its row to the table of the home page, `docs/index.md`.

Add the library to the matching user-guide page (`docs/reduction.md`,
`docs/orientation.md`, `docs/scans.md`, `docs/planning.md` or `docs/monitoring.md`) too. Links to a section of a manual use GitHub's heading
anchors, e.g. `user_manual.md#3-quick-start-your-first-reduction`: when a heading
of a manual changes, update its anchor here.

When a library moves inside its repository (as `reductionlib` did, into
`mtd-in5-algolibs/reductionlib/`), update its links in all of these files.

## Credits

J. Ollivier, Institut Laue-Langevin (ILL). The site uses
[Zensical](https://zensical.org/).

---

<sub>This version was written with the help of Claude Opus 5.5 (Anthropic), an AI assistant.</sub>
