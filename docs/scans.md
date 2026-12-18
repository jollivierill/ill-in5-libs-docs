# Scans

To follow the intensity of a Bragg peak, or of any region of the detector,
along a scan (slit opening, temperature, …), use **in5-roi**: draw the region
on the detector image with the mouse, and it integrates it over every step of
the scan, plots it against the scanned variable and exports it as CSV.

```bash
pip install git+https://github.com/jollivierill/ill-in5-slits-scans
in5-roi 278400.nxs
```

Everything is in the **[in5-roi user guide][guide]**, written for beginners.
Good places to start:

- [Installation][install], step by step, also without Git
- [Tutorial][tutorial]: a first ROI integration on the example data
- [Using the CSV results][csv], including background subtraction
- [Command line][cli]: the same integration for many files, without the window
- [Troubleshooting and FAQ][faq]

See also the [in5-roi page](in5-roi/index.md).

[guide]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md
[install]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md#3-installation
[tutorial]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md#4-tutorial-your-first-roi-integration
[csv]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md#8-using-the-csv-results
[cli]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md#9-command-line-batch-mode
[faq]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md#11-troubleshooting-and-faq
