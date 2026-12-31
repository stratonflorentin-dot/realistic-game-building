# World

## Light and sky
- Low warm sun, long shadows and haze between near and far make most of the realism, and are cheap.
- Measure a reference picture (sky, lit cloud, haze, sunlit ground) and compare numbers at the same places. A hot-day sky is often warm grey, not blue.
- Light what the paint reflects: a real sky photo (for example Poly Haven, CC0) as reflection does more for a car than another lamp.
- Night: lit windows and wet road. Glowing signs must get weaker after dark or they colour the whole street.
- **No light from nowhere.** Lower the general fill light until corners are truly dark; let sun, windows and lamps do the work. The same room, with no new object, looks far more real.
- **Film through a real camera.** A perfect, evenly sharp picture is checked by the eye; a slightly bad one is believed. Dark picture edge, fine grain in the dark, a trace of colour fringe, windows that blind for a second after a dark room. A normal third-person game wants a little of this; a body camera wants fisheye and a black edge. Give the player a switch.
- One switch for all weather, so rain, puddles, wet clothes and light change together.

## Ground
- Never one colour. Mix broken tarmac, red earth, patches, cracks, oil stains, tyre tracks, puddles, litter, and plants along the foot of each wall.
- Real shape for large things near the camera (kerbs, sacks, stones), painted relief for scratches and pores.
- Beach or lake shore: drive one material by height above the water: glossy wet, drying, line of weed, dry sand. Footprints: stamp feet into a small texture round the player and let waves clear it.

## Buildings
- Build from a **kit** of wall pieces on a fixed grid (shop front, door piece, window pieces, roof edge) with marked places for small things. A house is a recipe of pieces and colours. Generators are good at things, bad at whole buildings.
- No two neighbours share height, width, colour and roof, yet the street line holds.
- Edges need bevels; openings need depth, frames, sills, shutters, gutters, cables, stains under pipes.
- Roofs count: tanks, stair heads, dishes, chimneys, unfinished columns.
- **Moving parts are separate from the wall**: doors on hinges that open away from the person, roller shutters, awnings, washing lines. If they are baked into the wall the street feels fixed.
- Rooms you can enter: table, flask, cups, bench, shelf, lamp, papers, chairs out of line. Lived in, not tidy.
- Rooms you cannot enter: interior mapping, one room picture behind each window, sampled by the camera ray. The box must be as wide and tall as the window; if it is as large as the wall you only see ceiling. Leave some windows dark.
- Doorways and low roofs must fit the camera behind the player.

**Old and used:** flaking paint, broken tiles, rust, cracked leather, dust on anything that looks new. If a model looks like plastic up close, repaint it before adding another. About 200 different things placed well can fill a building with over a thousand: rooms and corridors, no empty corner, never knowing what is behind the next door.

## Between house and street
Stalls, umbrellas, tarpaulins, wires, shirts on a line, fences, hedges, bins, parked vehicles, benches. Something overhead in most views; the sky is seldom empty.

## Placing things
- Keep a list with name, true size in metres, and where it goes. Place by rule: at a point, in a row every N metres, scattered in an area, near another thing.
- Trace down to the ground, keep a circle free round each thing, and log how many of each kind landed.
- One size of texture detail everywhere (texel density). Pack the small things of one area into one texture atlas.

## Wind and plants
- Wind belongs in the material, not in moving objects. Paint the reach into vertex colours: grass by height, leaves by distance from the branch, washing by distance from the line, paper by distance from the pin.
- Let heavy trees throw the shadow of a simple hidden shape.

## Water
- A grid moved by about 16 Gerstner waves, long to short, in directions close to the wind; short waves fade in shallow water. Cut the sheet into tiles so that only visible ones are drawn.
- Unreal: if shallow water turns dark in patches that move with the camera, test the sun's per-pixel atmosphere transmittance and the height of the atmosphere's ground.

## Map design: making a small map feel large
From a comparison of open-world maps:
1. **Do not show everything.** Haze and hills hide where the world ends. A clear view across the whole map makes it small.
2. **Roads bend.** A winding road can be about 40 percent longer than the straight line and shows a new view at each bend.
3. **Put land between towns.** Hills, forest or water, so the next town appears late.
4. **Open the world with the story**: a closed bridge or ferry that opens after a chapter makes a new area feel like a new world.
5. **Begin slow**: on foot or by bicycle, with landmarks and signs before a guiding line.
A ring road that makes every trip short does the opposite.

## How a large map is grown
Systems and movement first, on a plain test ground. Then choose the place, and study daily life there, not only landmarks. Then land shape, main roads, places the story needs, police and traffic on the roads, and only then plants, rooms, small things and people. Set the memory budget early: trees, rooms and house detail are what gets cut late when it was forgotten.
