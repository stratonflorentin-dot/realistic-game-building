# Speed, safety and testing

## Budget for one picture on integrated graphics (starting point at 1280x720, not a promise)
| | Limit |
|---|---|
| Draw calls | about 600, shadows 400 |
| Triangles with shadows | about 1.5 million |
| People in full detail | about 20 |
| Lights with shadow | the sun, at night two more |
| Largest texture | 2048, small things 512 |

30 pictures a second leave 33 ms for everything, 60 leave 16 ms. Promise a frame rate only after measuring the packaged game.

**Cheap realism:** light, colour, dirt, sound, motion, things that react. **Expensive:** grass, glass, smoke close to the camera, many shadows, mirrors, strands.

## When it is slow
1. Measure game thread, render thread and graphics chip separately.
2. Change one thing per run and compare in the same scene.
3. Look for work that repeats without need: instances rebuilt every frame, data sent again, bodies that never go to sleep.
4. Reduce: detail levels, instancing, tiles, fewer shadows, simple shadow shapes, frozen rubble.

## When the graphics chip hangs (for example DXGI_ERROR_DEVICE_HUNG)
- Stop all drawing tests, keep the log, tell the user. Do not start again and hope.
- One Unreal at a time, never beside a rendering Blender or a playing video. Imports and map scripts use the chip too, not only play tests: close browser pages with video for those as well, or run them on the software renderer.
- Even, quick frames followed by one that never ends point to the driver rather than to load. A newer driver is the user's to install.
- Work goes on without the chip: Unreal can draw with Microsoft's software renderer. On Windows start with `-dpcvars=r.GraphicsAdapter=<index>` for the adapter named "Microsoft Basic Render Driver" (vendor 1414 in the log) and check the log that it was really used. Slow, but good for films at 960x540 with a fixed time step.
- Material and mesh imports need a renderer: with `-nullrhi` shaders do not compile. Use null rendering only for Blueprint-only steps.

## Unreal by script
- Work in a test copy of the project and copy back what is good. Never save assets outside `/Game`: engine files can be changed by accident.
- In command runs, `unreal.load_module("SkeletalMeshEditor")` and `"StaticMeshEditor"` before importing extra detail levels, otherwise the subsystem is None.
- Exit code 0 is not proof. Print one clear success line at the end of each script and search the log for errors as well.
- Blender to Unreal: metres to centimetres and Y mirrored: (x*100, -y*100, z*100).
- Layers that add people or doors depend on each other: write the order down, and run later layers again after an earlier one.

## Test method
- Film the running game, cut a sheet of stills, look at each: faces, feet, hands, hems, contact with the ground, camera in walls.
- Cut the first two seconds: shaders may still be grey.
- Bots help: one that holds the keys fully down, one that hides, one that stands still. Plant a fault once to see that the test can fail.
- Keep a table with "built", "seen", "played by a person" and the known faults.

## Working with an AI on a game
- Small steps with a look after each beat a long unattended night. "Done" in the test level is not done in the game.
- One written list of parts, sizes and rules feeds the scripts; each step continues where it stopped.
- If the same fault survives two repairs, the idea about the cause is wrong. Go back to measuring.

- Give numbers as goals when matching a look: share of black in the picture, share of blown-out windows, frame rate; measure the reference and the game the same way.
- Before publishing anything, name the exact account and place it will go to, and wait for the answer. A computer can be signed in to several accounts.

## Studying a reference video
Note title, author, length and address. Read the captions if there are any; look at stills through the whole length, a few closely. Write a table: what makes it real / what we have / what we do. Say what was not watched or heard. AI-made or painted clips show a goal, not what a computer can draw.

## Project basics that save time later
- Take ready packs into a separate throw-away project first, sort them there, and bring over only what is used.
- Change a pack through child Blueprints, not in the original. Then an update or a mistake can be undone.
- Computer players that shoot or talk but never take a step: there is no navigation mesh where they stand. Show it (key P in the Unreal editor) before looking for faults in their behaviour.
- The camera sees through walls and heads when close: reduce the near clip plane (default 10 cm; 1 to 3 cm indoors) and also shorten the camera arm.
- Blurred textures: a tutorial that sets the texture pool to 10,000 MB assumes a big graphics card. With integrated graphics the pool is taken from the main memory. Measure what the scene needs, reduce sizes, then set the pool.
- A template gives a playable start in minutes: walking, weapons, cars, simple enemies. It does not give a world. Use it to learn the parts, then replace look, people and rules.
