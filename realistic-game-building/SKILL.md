---
name: realistic-game-building
description: Build realistic 3D open-world games (Unreal Engine with Blender, ideas also apply to Unity or Godot) on a small budget and a modest computer. Use when making or improving game characters, hair, skin, moving clothes, crowds, street children, traffic, cars, crashes, police chases, buildings with rooms, streets, markets, weather, water, animals, football or other street activities, or when the user says things look like boxes, dolls, action figures, dead, empty or not real. Also use for game performance, graphics driver hangs, asset licences, and for studying a gameplay video or reference link.
---

# Building a game world that feels real

Collected from gameplay videos, tutorials, open repositories and from building an open-world game on a laptop with integrated graphics. Ideas are in our own words; nothing here is another game's content.

## Read the part you need

| Work | File |
|---|---|
| Faces, skin, hair, clothes, movement | [references/people.md](references/people.md) |
| Streets, buildings, rooms, land, sky, water, map design | [references/world.md](references/world.md) |
| Materials, dirt, light, baked light, plants, game parts in Unreal | [references/unreal-methods.md](references/unreal-methods.md) |
| Camera, day and night mood, fog, wear, filling shops and streets, placing by rule | [references/camera-mood-and-dressing.md](references/camera-mood-and-dressing.md) |
| Cars, bikes, crashes, smoke, getting in and out | [references/vehicles.md](references/vehicles.md) |
| Crowds, street games, fear, police, missions, animals | [references/life.md](references/life.md) |
| Frame time, crashes of the graphics chip, test method | [references/performance-and-testing.md](references/performance-and-testing.md) |
| Where each lesson came from | [references/sources.md](references/sources.md) |

## The rules that matter most

1. **Finish one small place completely.** One street corner with doors, sounds, people at work and dirt beats a big empty city.
2. **Start from professional bodies.** Home-made human bodies look like dolls. Use a clearly licensed library (for example Microsoft Rocketbox, MIT) and spend the effort on skin, hair, cloth and movement.
3. **Everything answers.** Doors swing, shutters roll, washing moves in the wind, people step aside, things that are hit fall over. A postcard is pretty and dead.
4. **One change, one look.** Build one thing, look at a picture from the running game, then go on. Faults found late have other work standing on them.
5. **Believe pictures, not log lines.** A test written with the same wrong idea as the code will pass. Watch the film before saying something works.
6. **Measure before repairing.** When it is slow or wrong, change one thing per run and compare numbers. The first guess is often wrong.
7. **Try hard systems in a small test level first** (one car, one driver, one player). Then check again in the real level: working in the test level is not finished.
8. **Say what is true.** Keep "file exists", "built", "seen in the running game" and "played by a person" apart.

## Order of work for a new place

1. Write down true sizes: people, doors, cars, lanes. Doorways must also fit the camera behind the player.
2. Look at three to five references and list what makes them real. Take ideas, never models, names, signs, faces or missions.
3. Light and sky first. They decide how everything else looks.
4. Ground and house fronts, then what stands between them, then what hangs above.
5. People with something to do. Then vehicles. Then sound.
6. Make it answer the player.
7. Film it at walking height, list faults, repair the worst three, film again.

## When the user says "it does not look real"

| Complaint | Usual cause | First repair |
|---|---|---|
| Boxes | No bevels, no depth, one flat colour | Rounded edges, frames, gutters, real openings, dirt at the foot of walls |
| Dolls, action figures | Plastic skin, painted hair, stiff cloth, sliding feet | people.md from top to bottom |
| Everybody alike | Too few faces, one walk, one speed | Other heads, clothes, ages, speeds and start moments |
| Plastic ground or walls, white shine at low angles | Specular left at 0.5, one roughness, no large variation | unreal-methods.md, "Surfaces" |
| Dead street | Nothing moves without the player | Wind, doors, talking groups, children, animals, traffic |
| Shelves, heaps and rubble look like toys | Single random things, evenly spread | Rows with gaps, heaps that really fell, clusters: camera-mood-and-dressing.md |
| Small world | You can see all of it | Haze, bends, hills; see "map design" in world.md |
| Buildings look fixed | Doors and windows are part of the wall | Separate moving parts and rooms behind them |

## Licences and respect

- Before importing, write down source, link, author and licence of each asset. Unknown author or licence: do not use it. "Free to download" is not a licence.
- A public repository without a licence file may be read for ideas; its text and code may not be reused.
- Ask before downloads, accounts, sign-ins, purchases or credits.
- No real brands, badges, police or army units, and no copy of a real person's face or voice without that person's clear consent.
- Children in the world can play, run and talk. They can never be hit, shot or run over: switch fighting controls to play controls near them.
- Crime is story. No instructions that would work in real life.
