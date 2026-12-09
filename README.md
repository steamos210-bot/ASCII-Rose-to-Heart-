# ASCII Rose to Heart

A 3D rose drawn entirely in colored ASCII characters. It sways in the wind, spins slowly under golden god rays with drifting dust, then dissolves into a glossy, beating 3D heart and back again.

## Run it

Open `index.html` in any current browser. There is nothing to install. Click anywhere to pause or play.

## How it works

- The rose is a real 3D model (spiral petal surface, stem, thorns, sepals, veined leaves), lit and rendered each frame with WebGL2.
- Wind bends the stem more toward the top, in gusts, and the petal edges and leaves flutter.
- Each frame is shrunk to a 200 x 160 character grid on the GPU, with contact shadows where petals overlap. Every cell becomes one ASCII glyph: heavy glyphs for lit surfaces, sparse ones for creases, drawn in that cell's real color.
- God rays come from the upper left as slanted ASCII shafts. The rose casts shadow shafts, and dust drifts through the light.
- The heart is a ray-marched 3D heart surface with glossy highlights.

Requires a browser with WebGL2 (all current desktop and mobile browsers).
