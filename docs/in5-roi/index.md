# in5-roi

**Follows a region of the detector through a scan: ROI intensity versus the
scanned variable, from IN5 scan-mode NeXus files.**

`in5-roi` shows the detector image of a scan (slit scan, temperature scan, …)
in 2θ and height. You draw a rectangle around a Bragg peak or any other
feature with the mouse, press one button, and get the intensity in this region
of interest (ROI) for every step of the scan, plotted against the scanned
variable and ready to export as CSV.

Main features:

- Detector image of any scan step, or the sum of all steps, in 2θ (deg) ×
  height (cm); 2θ = 0 on the right, as seen on IN5
- ROIs drawn with the mouse or typed in degrees and centimetres; several named
  ROIs (peak, background), kept when another scan is opened
- One button integrates them over all the steps: intensity versus the scanned
  variable with √N error bars, raw or normalised to the monitor or the time
- CSV export, with the source file and the ROI limits recorded in its header
- Linear or logarithmic colour scale, six colour maps and their reverse,
  adjustable font size, remembered from one session to the next
- Batch mode from the command line (`in5-roi FILE --roi … -o result.csv`)
  and a small Python API
- `pip install` from GitHub; Python ≥ 3.9 with Tkinter, runs outside Mantid

| Document | What you will find |
|---|---|
| [Overview (README)][ir-readme] | Purpose, installation, quick start, CSV format, conventions |
| [User guide][ir-guide] | Step-by-step guide for beginners, with screenshots |
| [Installation][ir-install] | With or without Git, in a conda or venv environment; update and removal |
| [Tutorial][ir-tutorial] | A first ROI integration on the example slit scan |
| [The window][ir-window] | Every control, one by one |
| [Using the CSV results][ir-csv] | File layout, opening it in a spreadsheet or Python, background subtraction |
| [Command line][ir-cli] | Batch mode and all the options of `in5-roi` |
| [Troubleshooting and FAQ][ir-faq] | Common problems and what to do |
| [Example data][ir-data] | Two slit scans (`SlitTop`, `SlitBottom`) on Tb₂Nb₂O₇ |

<!-- Link definitions. Keep in step with the nav in zensical.toml. -->

[ir-readme]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/README.md
[ir-guide]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md
[ir-install]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md#3-installation
[ir-tutorial]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md#4-tutorial-your-first-roi-integration
[ir-window]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md#5-the-window-control-by-control
[ir-csv]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md#8-using-the-csv-results
[ir-cli]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md#9-command-line-batch-mode
[ir-faq]: https://github.com/jollivierill/ill-in5-slits-scans/blob/main/docs/user-guide.md#11-troubleshooting-and-faq
[ir-data]: https://github.com/jollivierill/ill-in5-slits-scans/tree/main/data
