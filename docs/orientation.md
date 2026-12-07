# Orientation

To orient a single crystal on IN5 or PANTHER, use **ewald**: an interactive
Ewald construction in the scattering plane. You put a Bragg peak measured on
the instrument onto the detector in the figure, type the goniometer angle Ω
you read, and get the reference angle Ω₀ to use when building S(Q, ω).

Everything is in the **[ewald user manual][manual]** ([PDF][pdf]). Good
places to start:

- [Installation][install]
- [Quick start][quick]
- [In Mantid Workbench][workbench], with screenshots
- [Orienting a crystal, step by step][steps]
- [Troubleshooting][faq]

See also the [ewald entry on the home page](index.md#ewald).

## Before the experiment: Laue alignment

To align a crystal on its support before the experiment, use **laueorient**
with back-scattering Laue images from the ILL OrientExpress camera. You
rotate the calculated pattern until it matches the image, then read the
corrections for the goniometers and which crystal axes lie along the beam and
the vertical. It works for all crystal systems.

Everything is in the **[laueorient user manual][lo-manual]**. Good places to start:

- [Installation and start-up][lo-install]
- [Alignment workflow and worked example][lo-workflow]
- [Troubleshooting][lo-faq]

See also the [laueorient entry on the home page](index.md#laueorient).

[manual]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.md
[pdf]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.pdf
[install]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.md#2-installation
[quick]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.md#3-quick-start
[workbench]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.md#31-in-mantid-workbench
[steps]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.md#54-orienting-a-crystal-step-by-step
[faq]: https://github.com/jollivierill/ill-in5-xtal-orientation/blob/main/docs/user_manual.md#9-troubleshooting
[lo-manual]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md
[lo-install]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#2-installation-and-start-up
[lo-workflow]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#7-alignment-workflow-and-worked-example
[lo-faq]: https://github.com/jollivierill/ill-in5-laue/blob/main/docs/user_manual.md#12-troubleshooting
