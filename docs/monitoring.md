# Monitoring

To see whether a computer is busy, or to be warned before its memory is full
during a large reduction, use **sysmon**: it draws the CPU load, the memory use
and the network traffic of the last minutes, in a window or in the terminal.

```bash
pip install --user "https://github.com/jollivierill/ill-in5-utils/archive/refs/heads/main.zip#subdirectory=sysmon"
sysmon
```

Everything is in the **[sysmon user manual][manual]**, written for beginners.
Good places to start:

- [Installation][install], step by step
- [Reading the curves][curves]
- [The memory warning][warning]: what to do when it appears
- [Watching a remote computer][remote], through `ssh`
- [Troubleshooting and FAQ][faq]

See also the [sysmon page](sysmon/index.md).

[manual]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md
[install]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md#2-installation
[curves]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md#4-reading-the-curves
[warning]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md#5-the-memory-warning
[remote]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md#7-watching-a-remote-computer
[faq]: https://github.com/jollivierill/ill-in5-utils/blob/main/sysmon/docs/user_manual.md#8-troubleshooting-and-faq
