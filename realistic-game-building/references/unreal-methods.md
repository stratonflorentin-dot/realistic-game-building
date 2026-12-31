# Unreal methods: surfaces, light, scenery, game parts

From a full pass over one teaching channel (Unreal Sensei, 43 videos, 2019 to 2026) and own tests. Each part says what needs a strong graphics card and what to do without one.

## Surfaces that do not look like plastic
1. **Less shine.** The engine gives every material a specular of 0.5. Dry ground, plaster, brick and cloth then turn white and plastic at a low angle. Use about 0.1 to 0.25 for them; keep 0.5 for wet or painted parts. To stay closer to correct physics, lower it only at flat viewing angles with a Fresnel of the *mesh* normal, not the normal map.
2. **Break the repeat**, cheapest first:
   - a picture without one stone or stain the eye can recognise;
   - the same grey noise at three very different sizes multiplied over the whole place, tied to world position, so no two walls are equal;
   - a larger scale of the same picture far away, blended by distance;
   - two or three materials mixed by large noise (grass, dry grass, earth);
   - cell bombing (random turned patches): works at once, costs the most. Only on the one ground that needs it.
3. **Mix two materials by height, not by a soft fade.** Dirt lies in the joints first and covers the stone last; water stands in the deepest places first. Compare a height picture with the painted mask and sharpen the edge.
4. **Paint where life happened.** Paths stay clean where people walk, sand gathers in the middle and along walls. One channel per layer (second material, third material, water).
5. **One slider for change over time**: rain fills holes first, then the road; sand or snow creeps up. Good as a story event.
6. **Layers of wear, bottom to top**: base, a variation in roughness, dirt in corners (ambient occlusion), dust on faces that look up, bare material at edges (curvature), then one or two marks such as text, partly rubbed off. Keep each layer weak: grime at 40 percent looks truer than at 100.
7. A material with one roughness value looks fake. Finger marks and dull patches should be visible only when light crosses them.
8. **World-aligned projection** (three sides) removes seams and stretch on rocks and odd shapes; it triples the reads of pictures. Slopes choose their material by angle: flat gets grass, steep gets rock.
9. **Things must grow out of the ground.** A log or rock with a sharp line at the earth looks pasted. Runtime virtual texture blending does it well; without it, put soil, stones and plants round the foot, sink the object a little and tint it to the colour of the ground.
10. Mixing metal and non-metal in one blend gives grey borders. Keep the change narrow.

## Light
- **Set the exposure by hand first** (manual metering, post process volume without bounds), then set lamps. With automatic exposure a stronger sun changes nothing you can see.
- Quick outdoor set: sun, sky atmosphere, sky light, height fog, post process. Start the fog some metres away from the camera and outside rooms, otherwise indoor corners turn blue.
- Lower the sun for long shadows and warm colour. A small warm shift of the sun, a cool sky, slightly more contrast; saturation changes of 2 to 3 percent are enough.
- Lamps: warm (about 2700 to 4000 K), a source radius for soft shadows, no hot spot. Warm lamp against cool sky is the strongest cheap contrast at dusk.
- Wet ground at night gives the lower half of the picture something to show.
- Put a person of true height beside whatever you build, at all times.

**Without a strong graphics card**
- Lumen, hardware ray tracing, Nanite displacement, MegaLights and path tracing are for strong cards. Do not plan on them for integrated graphics. (Engine 5.8 has a lighter Lumen made for handhelds, used at medium global illumination: test it, do not assume it.)
- **Baked light** is still the best looking and fastest answer where sun and houses stand still: lights stationary, importance volume round the play area, portals in windows, more bounces, light map density in the green to orange range (more for floors and walls, less for small things). Switch off extra ambient occlusion afterwards. The price: it must be baked again after each change and the sun cannot move.
- Moving things take their bounce light from the baked volume, so people still fit in.
- **Reflection captures**: one per room or stretch of street, small ones near shiny things. Flat mirror reflections draw the scene twice (one test fell from 80 to 42 pictures a second): only for final still pictures.

## Building a place, large to small
1. Reference picture. Then grey boxes with true sizes; walk through and judge play and composition.
2. Land and main buildings. Do not decorate yet: every change of land moves the small things.
3. Medium: cliffs, trees, walls, vehicles.
4. Small: grass, stones, twigs, litter. Most of it where the player walks.
5. Large cheap mountains far away, water to the horizon; the edge of the land must never show.
6. Choose three or four camera places early and return to them after each step.

**Rules of nature:** flowers in groups, stones at the foot of the cliff they fell from, young trees near old ones, plants between tiles and along walls, nothing growing on the path. Trees stand upright on slopes; stones follow the slope. Vary size by about 0.8 to 1.2 and turn each copy.

**Kits:** pieces on a grid; swap a piece for a similar one so that the same wall never repeats side by side; mirror by negative scale; hide the join with a beam, pipe or plant. Two faces in the same place flicker: move one by a centimetre. Look at the assembled piece with moving light to find holes.

**Real edges:** nothing in the world has a perfect sharp corner. A small bevel on counters, tables and kerbs catches light and does more than a finer texture.

## Cheap plants and small things
- Hide grass and pebbles beyond 100 to 150 m (less on a weak computer) with a fade, never trees.
- Ready plants are usually too bright and too saturated: darken, and check the far detail level uses the same colour.
- Switch off contact shadows on grass; no wind on trunks.
- Grass sown by the ground material appears only near the player and has no collision: right for grass and pebbles, wrong for trees.

## Game parts
- **Every important number on the outside**: speed, health, amounts, times as editable values with a short explanation. For a feature that spans many parts, one settings actor in the level.
- Areas for spawning, attack and safety are volumes; routes are splines with a width, so a designer can bend them without code.
- A hit must answer: sound, flash, pieces, a number or mark on screen, a small push. Broken things: three levels of pieces, a few large and then small, only when hit, removed later.
- Do not let one key press do two jobs (placing an object and firing).
- Movement in seconds, not in pictures: multiply by the frame time and test at 3 pictures a second.
- Menus, shop, pause and HUD share one style; buttons answer when touched.
- Motion matching looks best with hundreds of clips. With few clips, good blends between start, walk, turn and stop are the better choice.
- Text to motion and video to motion tools exist now; check licence and hardware first, and look at feet and hands.
- Ask about unclear features before building: what is it for, how does the player get it, what stops it, how is it told apart from similar things.

## Working with an AI on scenery
- One object on a plain background, seen from front, side and back, gives far better proportions than a busy photo.
- Block out, look, objects, look, place, look. A stop after each step is cheaper than a finished wrong world.
- A second, independent look at the picture finds faults the maker no longer sees.
- Give several small corrections as one list with a marked picture for each.
- Generated colour alone is not a material: it still needs roughness, relief and wear.
- The channel shows whole real places rebuilt from photos and maps. Check the rules of the map and photo source first; an invented place with the same mood is safer and freer.
