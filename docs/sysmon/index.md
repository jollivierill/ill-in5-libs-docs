# sysmon

**Watches a Linux computer: CPU, memory and network over the last minutes, with
a warning before the memory is full.**

`sysmon` is a light monitor to keep open while a reduction or an analysis runs.
When the memory is almost full, a message lists the programs that use the most,
so that you can save your work and close what you no longer need before the
computer slows down or a program is stopped.

Main features:

- CPU load, memory use and network traffic over a sliding window, two minutes
  wide by default; values at a past moment under the mouse
- Memory warning at 85 % and 95 % (adjustable), with the largest programs
- A window when a graphical display is available, otherwise the same curves in
  the terminal, e.g. through `ssh`
- `pip install` without administrator rights; Python ≥ 3.8 and no other package
- Runs outside Mantid, on any Linux computer

| Document | What you will find |
|---|---|
| [Overview (README)][sm-readme] | Purpose, installation, options, what is measured |
| [User manual][sm-manual] | Step-by-step guide for beginners, with screenshots |
| [Installation][sm-install] | The command to copy, update and removal |
| [Reading the curves][sm-curves] | What CPU, memory and network values mean |
| [The memory warning][sm-warning] | What it says and what to do |
| [Watching a remote computer][sm-remote] | Use through `ssh`, with or without a window |
| [Troubleshooting and FAQ][sm-faq] | Each error message, with its solution |
| [Option reference][sm-options] | All the options and their defaults |

<!-- Link definitions. Keep in step with the nav in zensical.toml. -->

[sm-readme]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/README.md
[sm-manual]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md
[sm-install]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md#2-installation
[sm-curves]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md#4-reading-the-curves
[sm-warning]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md#5-the-memory-warning
[sm-remote]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md#7-watching-a-remote-computer
[sm-faq]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md#8-troubleshooting-and-faq
[sm-options]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md#9-option-reference
