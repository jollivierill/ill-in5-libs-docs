# Planning

To prepare the IN5 schedule of a reactor cycle, use **ganttplan**: it shows
the reactor cycles, the propositions, the working proposition, the accepted
schedule, the users' availability and the sample-environment notes in one
Gantt chart, in the browser. You move the experiments with the mouse and the
tool lists the conflicts after each change. It reads and writes the files of
the old `plan` program, which can still be used.

```bash
pip install "git+https://github.com/jollivierill/gantt-schedule.git#subdirectory=planner"
ganttplan serve --config IN5_planner.toml
```

Everything is in the **[ganttplan user manual][manual]**. Good places to start:

- [Installation][install]
- [Quick start: planning a cycle][quick], step by step
- [Checks][checks]: what the tool reports, and why
- [Troubleshooting and FAQ][faq]

To try it first, use the [demonstration schedule][examples] (invented names).

See also the [ganttplan page](ganttplan/index.md).

[manual]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/docs/README.md
[install]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/docs/02_installation.md
[quick]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/docs/03_quick_start.md
[checks]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/docs/06_checks.md
[faq]: https://github.com/jollivierill/gantt-schedule/blob/master/planner/docs/11_troubleshooting.md
[examples]: https://github.com/jollivierill/gantt-schedule/tree/master/planner/examples
