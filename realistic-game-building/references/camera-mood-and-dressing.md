# Camera, mood and dressing a place

From three more channels studied on 31 December 2026 (William Faucher, pwnisher, Jonathan Winbush) and own tests. Much of their work is for films, where one picture may take minutes. Each part says what fits a game that must run.

## Reference and scale come first
- Collect real pictures before the first box, and keep them open. Look for patterns, not objects: how grass sits between stones, where mud collects, what stands beside what.
- Put a human figure into the empty scene on day one. When a place still has no scale, add things everyone knows: a pallet, planks, a shovel, a bucket, a crate.
- Set the camera early and work only on what it sees. In a game: the few places where the player stops, turns a corner or starts a mission.
- Taking photographs trains the eye for light, framing and distance more than another tool does. One phone walk through a real street gives better notes than an hour of browsing.
- People underestimate the work and overestimate the days. Plan for half of what you want, finish that.

## Dressing a place so that it looks lived in
1. Big shapes, then middle, then small. Never detail a wall before the light is right.
2. **Uneven randomness.** Random size everywhere, evenly spread, looks as false as no variation. Real ground has clusters, empty parts and a reason: rubble at the foot of a broken wall, stones at the edge of a road where wheels throw them, litter where wind stops.
3. **Let things fall.** Heaps of stones, fruit, sacks or bricks look right when physics dropped them: simple collision on every piece, drop from about 1 to 1.5 m with a random turn, wait, then freeze the heap into one mesh. In Blender with rigid bodies this costs the game nothing.
4. **Rows, then a gap.** Shops stack the same product side by side: same height, same label, now and then one missing. A shelf of single random things looks like a toy.
5. Something close to the camera (post, cloth, plant), the subject, and something far away: three layers give depth in every picture.
6. A path, kerb, wire or shadow leads the eye to what matters.
7. Far trees and huts may be simple cards or cones: at that distance only small, broken outline counts. Bare smooth hills look like clay.

8. **Tell what just happened.** A car with an open door and blinking lamps, a chair knocked over, a half-eaten plate: one such thing makes a correct place interesting.

**How heaps are dropped in Blender without them rolling away:** ball-like stones thrown from 4 m spread flat over the ground. High damping (about 0.97 for movement and turning), a narrow column of pieces 5 cm above each other, 200 pictures of simulation, solver at 20 rounds. 110 pieces took about 10 seconds on a laptop. Save place and turn of each piece and draw it with better meshes. Keep heaps out of the walking lines, and tell the walkers where they are.

## Placing by rule (procedural placement)
The order that works: scatter points on the ground, thin them with a large noise so that patches form, random turn round the upright axis, random size, small shift, then the mesh.
- Size by density: large in the middle of a patch, small at its edge.
- The second kind depends on the first: shrubs near trees, nothing under the trunk, flowers in the gaps of the grass. Subtract what is already there.
- Several similar meshes with chances (for example 60, 30, 10), not one.
- Trees upright, stones with the slope. Watch the frame rate while turning density up, and stop early.
- A different seed gives a different version of the same place: cheap variety for more towns.

## Wear and imperfection
- A clean object looks made by a computer. Smears, finger marks, dust and scratches belong mainly in the **roughness**: seen when light crosses, hidden otherwise.
- They tell a story: marks round a door handle, a worn step, a greasy counter, a clean ring where a bucket stood.
- Make your own: black paint, dust or a greasy pane, lit from the side, photographed straight from above, turned to black and white, contrast raised. No licence question.
- Photograph ground and walls on a **cloudy day**: no shadows baked in. Overlap pictures by about half for large surfaces. The best motives are broken ones: mud beside grass, half wet and half dry.
- Two or three surfaces painted over each other with vertex colours need enough points in the mesh; a puddle is one more layer with flat relief and very low roughness.
- Keep the box of a decal shallow and switch it off for people and cars, or the stain climbs up their legs.
- Decals (stains, cracks, posters) break repetition cheaply, but each one is drawn over the picture: few large ones rather than many small ones.

## Light
- **Indoors by day**: the light comes through the door and the window. The sky alone is too weak and noisy through a small opening, so put a soft rectangular lamp of the same size and colour in the opening. It also gives the shine on wet or worn floors that sky light alone never gives.
- Close leaks: a thick unseen block round the room stops light creeping through thin walls.
- Let the outside be too bright when the camera stands inside, and the inside dark when it stands outside.
- **Night**: real moonlight is almost colourless and far too dark to show. Films cheat: weak cool light from behind for outlines, a small fill, warm lamps near the action. Work with silhouettes and thin mist behind them. Check each picture as a black shape: can you still see who is where?
- **Patterned light**: a leaf shadow, blind or lattice in front of a lamp or the sun gives a plain wall life without a new texture. One cheap mask per lamp.
- Flicker of a tube or neon sign: brightness by noise, off for a moment now and then, and the light on the wall must flicker with it.
- Test lighting with a grey, a white, a black and a mirror ball. If the grey one looks wrong, no texture will save the scene.
- Nothing in nature is fully black or fully white: base colours roughly between 0.04 and 0.9.

## Fog and air
- Thin haze separates layers and hides the end of the map. Uneven fog, with thicker pockets in low ground or behind buildings, looks better than one even veil.
- Weak computer: a few large, soft, see-through cards far from the camera instead of volumetric fog; they fade where they meet walls and when the camera comes near. Cards near the camera are expensive, because each covers much of the screen.
- Light shafts need a dark place, one small opening and dusty air. Build the opening on purpose.

## The camera as a real camera
- Film look: 24 pictures a second with natural motion blur, longer lenses, thin depth of field, a little grain, slightly soft edges. That is for cut scenes and trailers.
- **For play**: smooth and sharp comes first. No strong blur, no fringe in the middle, small grain only. Test it with a player who moves quickly.
- Camera shake: slow and small, from two or three different rhythms. It should be missed when absent, not noticed when present. Give the player a switch.
- Colour at the end: contrast first, then colour, and look at it small and in grey.

## Engine notes
- Shadow blotches on dense meshes with ray traced shadows come from the simplified stand-in mesh; raise its accuracy or turn those shadows off for that lamp.
- Leaves that flicker: too thin for the picture size. Thicker cards, softer shading and detail levels help more than sharpening.
- Leaves that look flat or dark need a two-sided foliage material so that light shines through.
- Name and reuse wires in a large material (named reroutes), and give every slider a sensible group and a hint.
- Clean imports: true size, pivot at the foot, one mesh per object, names that say what it is, missing usage flags set before play.
- Ready characters: same skeleton family, correct rest pose, then retarget the motions; check knees, feet and fingers in a walk, not in the still pose.
- Mended motion capture: fix hips and feet first, then hands. A loop must end in the pose where it began.

## Low specification
- Lower first: shadows, effects, post effects, screen percentage. Keep last: textures and view distance, because players notice these most.
- One of the three authors made strong work on a middle-class card for years: composition, light and references mattered more than the card.
- "Device removed" or "device hung" while Unreal works: close every other program that uses the graphics chip (browser tabs, video, a second editor), then lower resolution and texture sizes. Own case: importing people while a browser loaded video pages on the same integrated chip ended in a driver error after 82 seconds; the same step alone had passed the same evening.

## Sea and boats
- Large swell far out, small waves near, foam on crests and where water meets land.
- Let a boat ride on a **coarse invisible copy** of the waves. On the fine surface it shivers.
- Wind moves everything at different moments: another seed for each plant, flag and rope.
