# ganttplan

**Plans the IN5 beam-time schedule: an interactive Gantt chart in the browser.**

`ganttplan` replaces the overview of the old X/Motif program
[`plan`](https://www.bitrot.de/plan.html) and keeps its appointment files. One
chart shows, one below the other, the reactor cycles, the initial schedule
propositions, the working proposition, the accepted schedule, the users'
availability and the sample-environment notes. You drag the experiments to
new dates or rows, resize them, copy a proposition to the working section and
then to the accepted one, while a panel lists the conflicts.

Main features:

- Drag and drop and resizing of the boxes, snapped to whole days; side panel
  to edit, copy or delete an entry; undo
- Checks after each change: overlaps, experiments outside the reactor cycles,
  `NO:<user>` dates, unavailable sample environments, users' wishes
- Users demand panel (number of wishes and impossible dates per day)
- Lossless reading and writing of the `plan` files: `.bck` backup, no
  overwrite of a file changed by `plan` meanwhile
- Stand-alone HTML exports, in the planner layout or the classic
  one-row-per-experiment chart; date cursor, adjustable text size
- Command line (`ganttplan serve | export | check`) and Python API; a
  demonstration schedule with invented names

| Document | What you will find |
|---|---|
| [Overview (README)][gp-readme] | Purpose, installation, quick start, code layout |
| [User manual][gp-manual] | Full guide in 11 chapters, with screenshots |
| [Installation][gp-install] | `pip install` from GitHub, clone, environments |
| [Quick start: planning a cycle][gp-quick] | A complete session, from the propositions to the accepted schedule |
| [Editing][gp-editing] | Moving, resizing, copying, saving, exporting |
| [Checks][gp-checks] | Each problem reported, with its rule |
| [Command line][gp-cli] | `serve`, `export`, `check` and their options |
| [Troubleshooting and FAQ][gp-faq] | Using `plan` and `ganttplan` together, restoring a file, limits |
| [Demonstration schedule][gp-examples] | A fictitious 2026 schedule to try the tool |
| [Changelog][gp-changelog] | What changed in each version |

<!-- Link definitions. Keep in step with the nav in zensical.toml. -->

[gp-readme]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/README.md
[gp-manual]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/docs/README.md
[gp-install]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/docs/02_installation.md
[gp-quick]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/docs/03_quick_start.md
[gp-editing]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/docs/05_editing.md
[gp-checks]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/docs/06_checks.md
[gp-cli]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/docs/09_command_line.md
[gp-faq]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/docs/11_troubleshooting.md
[gp-examples]: https://github.com/jollivierill/gantt-schedule/tree/master/planner/examples
[gp-changelog]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/CHANGELOG.md
