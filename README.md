# Flow in a meandering channel

Interactive map of modeled water flow through 33 km of a meandering channel:
https://zsylvester.github.io/meander-flow/

- Streaks move with the current, at any level between the bed and the surface.
- Shift-click the river, or select "Cross section" and tap it, to open a cross section with the secondary flow.
- Release 3D paths to see where the water goes, or color the channel by depth, bed stress, water surface or turning of the flow.

The channel is not a real river: its shape comes from [meanderpy](https://github.com/zsylvester/meanderpy).
The flow is a steady 3D model run with OpenFOAM. "About this map" on the page has the details and limits.

`index.html` is one self-contained page with the model results inside it. It is generated, so edit its source instead of this file.
