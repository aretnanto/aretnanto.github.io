# Feel Data on Screen: demo

Open `index.html` in a desktop browser and follow the links. Everything is plain HTML in this folder: no server, no install, and nothing is sent anywhere.

- `index.html`: home screen linking every page.
- `blind-test.html`: the experiment collector. Six hidden C/D settings on a blank canvas; try each, then click the letters from lightest to heaviest and press Submit.
- `scenario-*.html`: the usage scenarios (terrain, cross-filter slider, World Bank grid, gene grid, lasso, crowd search, mala tang).

Click a canvas to lock the pointer; Esc releases it. A mouse is recommended; trackpads and touch screens were not tested. The cursor moves by the hand's movement divided by the C/D ratio, between 0.5 and 7 by default.

The full source (data pipeline, gain check, blind-test analysis) is in the system folder of the project.
