# Vehicles

## Shape
- Measure first (length, width, height, wheelbase, wheel size), put side, front and top pictures behind that box, model last.
- Body in one piece, origin at the bottom middle, wheels, doors, steering wheel and glass as separate parts with **fixed names**, so one Blueprint drives every vehicle.
- What separates a car from scrap: rounded shoulders that catch light, thin even gaps, depth in lamps, rubber round glass, underbody, seats, dashboard, mirrors, a driver, dirt at the sills, dents on old ones.
- Paint character for buses and taxis yourself: own patterns, roof rack, load, stickers with invented words. No real badges.
- When one vehicle becomes detailed, raise its neighbours in the same view too.

## Movement
- Wheels turn by distance: angle = distance / radius. Never by a separate animation.
- Traffic far away follows a line; body dips when braking and leans in bends; front wheels steer.
- Near the player use forces: body on four springs, tyres that hold up to a limit and then slide, power to the driven wheels.
- Keep the collision box clearly above the road. If it hangs a few centimetres over it, every lean scrapes and the car jerks.
- Equal physics steps that add up to the frame; move the chase camera after the car in the same frame.
- Motorbikes: the keys lean the bike and the lean decides the turn: tan(lean) = speed x turn rate / gravity.

## Smoke and dust
- Smoke needs a place, a starting speed, a beginning and an end. Tyre smoke starts at the contact patch.
- Use many torn, soft puffs. Round ones look like white balls. Never one film on one card: it turns with the camera.
- Dust only on earth, spray only on wet road.

## Crashes
- Damage is local, and each material breaks in its own way: metal folds, glass crazes and falls, bumpers come off.
- Cheap way: rigid body all the time; for a second or two after a hard hit let a node-and-beam solver bend the body, then freeze the shape.
- Loose things (crates, tyres, chairs) with true weight make a crash readable.

## Getting in, GTA style
Test level first: one car, one driver, one player. The hand follows the door handle along the door's arc, hips go to the seat, hands to the wheel. Normal walking brings the person to the door; the motion plays only while standing. Switch foot placement off meanwhile. Add a key that stops time and one that steps a single frame.

## Explosions
Hundreds of particles: fire that cools from white to red in about a third of a second, smoke after about half a second, sparks, real pieces. A muzzle flash lasts one or two frames.

## Breaking buildings
Cut pieces beforehand from a closed solid (a shell with open edges will not do). The game decides which pieces come loose; pieces without a path to the ground fall. Freeze rubble once it lies still.
