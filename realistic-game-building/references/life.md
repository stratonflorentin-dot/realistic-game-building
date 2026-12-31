# Life in the street

## Crowds
- Nobody is alone and nobody is idle: groups, traders, carriers, people leaning, sitting, pointing, cooking, repairing.
- Each person has an own speed, start moment and small habits. They look about 2 m ahead, step to one side, slow down, and never touch.
- Near people are full characters (about 20 on integrated graphics), middle ones simpler, far ones instances.
- Thousands: bake all motions of the shared skeleton into **one** bone texture (a row per frame) and bend instanced meshes in the vertex shader. One texture per person and motion grows to gigabytes; one bone texture stayed near 13 MB in the example studied.
- Never fill a place with people modelled sitting or lying without bones: they are statues.

## People who use the place
Let some people come out of houses, close the door, walk a loop and go back in. Shutters open in the morning and close at night. Children run in a line after each other. This makes a street live without any mission.

## Street games (football example)
- Red earth, lines poured by hand, crooked goals, worn numbers, neighbours who watch and cheer.
- The player walks on and joins the weaker side; two field players and a keeper a side are enough.
- On the pitch the fighting buttons become shoot, pass and lift.
- The ball is a physical body with rolling friction; feet take it when it is close. Give shots a range that players really reach, or nobody ever scores.
- Same system for other places: beach, park, village.

## Fear and watchers
- A fight makes a ring of watchers; some shout, some film, some run.
- A shot or blast: everybody who hears it runs. Do not search a path for each person: flood one grid from the exits, each cell knows the way out. After a quiet minute they return.
- Runners move exactly as far as their running motion does, otherwise feet slide.

## Police and wanted level
- Stars come from events: a shot near people, someone hurt, an explosion, an officer hurt. They fall after the player stays unseen outside the search area for a while.
- Units appear on roads outside the camera's view and search **different** places round the last sighting; one shared point makes them pile up.
- Within a few metres a unit always notices the player.
- A chasing car needs more grip and power than the player's. Far away it cuts towards the player; close, it follows the trail and brakes for bends.
- Officers get out, call, chase on foot, arrest. Siren on with the first star and off with the last. Invent the police force.

## Missions with daily life
Sell a phone, carry a passenger, escort a column, race a boat, climb the volcano for the view. A written order, a distance and a timer on screen are enough. A slow rising shot explains a place at the start. A wide view is a good reward.

## Animals
- Planted paws stay still and level; hooves roll over the toe before leaving the ground.
- Animals need a skeleton, head turns, and reasons: graze, drink, flee, follow. Put species where they live.
- Fish and sharks: the head leads and each spine bone follows with a growing share towards the tail.

## Sound and voices
- Footsteps by surface, engines, tyres, market talk, radio through an open door. Sound is cheap realism.
- Record from one place: a microphone on the chest hears cloth and breath close by and everything else through the room. Muffle and echo by room.
- Use own recordings with written consent, or clearly licensed sound. Let a native speaker check local languages.
