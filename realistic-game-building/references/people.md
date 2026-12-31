# People

## Bodies and faces
- Keep one professional body with clean topology and a good skeleton underneath, and give it a new outside: fit the clean body to your detailed sculpture or generated model, then bake the colour and folds onto it. The detailed model is only a source for the bake; it never goes into the game. The pose of both must be the same while baking, hands above all.
- Vary bodies with measured values, not one overall scale: height, muscle, fat, neck, shoulders, chest, waist, hips, arm and leg length. Mix two or three heads per region of the face to get a new one. Keep something uneven or unusual in every important face.
- Generated models are weakest at hair and at joining parts. Make hair separately; join head, hands and body by hand and match the skin colour at the neck before baking.
- MetaHuman (inside Unreal since 5.6) gives film-quality people with body sliders and a face rig, but wants a strong graphics card. On weak hardware use a crowd library for everybody.

## Skin
- Colour comes from two things: melanin and blood. Lips, nose, ears, cheeks and knuckles carry more blood; forehead and outer arms more melanin; palms less. Bake this into the texture once: it costs nothing while playing.
- Pores and fine folds in the normal map, uneven shine (forehead and nose shinier), and a cheap skin shading model instead of film-quality scattering.
- Eyes need a wet surface, a dark ring round the iris, a small bright point and a shadow under the lid. Dry eyes make a doll.
- Judge a head in plain clay without colours first: colours hide a melted face.

## Hair
- Painted hair on the scalp looks fake at every distance under a few metres.
- Short, curly and shaved hair, and beards: **shells**. Copy the scalp faces 5 to 8 times, each a little further out, and cut each layer with a noise mask that thins towards the tips. Store height and density in a second UV set. Seven layers worked well for close views on a weak graphics chip. Use them only in the nearest detail level.
- Test the skin colour at the hairline, or the hair grows in dots on the forehead. Thin it out over 1 to 2 cm there.
- Leave out people who wear a cap, helmet or headscarf.
- Long hair, braids and scarves: cards or ready strips, bending in the material with the same spring as the clothes.
- Real strands (grooms) are for strong graphics cards and cutscenes.

## Clothes that move
- **Give clothes the bone weights of the body underneath** (Blender: Data Transfer modifier, source = the rigged body, Vertex Data > Vertex Groups, placed before the Armature modifier, then apply). Better than automatic weights, because the body was weighted by a professional. Hard things such as earrings, watches and helmets get 100 % of one bone.
- Cloth is held at some points and hangs free at others. Find the hems of shirts, coats, skirts, sleeves and shorts, and paint how loose each point is into the vertex colour: 0 where it is held, 1 at the free edge.
- One spring per person at the hips (position lags behind movement) gives a direction; the material pushes loose points that way and adds a small flutter. One small calculation per person, good for crowds. It does not collide with the legs, so keep the reach small.
- Full cloth simulation only for the hero near the camera.
- Torn clothes of street children: real holes cut with an alpha mask, frayed lighter edges, sewn patches, dust from the ground upwards. Show skin or an undershirt behind the hole. Keep every person decently covered.
- Sew flat pieces, let them fall, add thickness and seams, fold at elbows and knees, when making a garment yourself.

## Movement
- Put everybody on **one skeleton**, so one set of motions fits all.
- Upper body and legs are separate layers: walking while phoning, carrying, pointing, with a blend from the spine or upper arms.
- What sells it: starts, stops, turns, weight, looking at things, feet on kerbs, shoulders lowered a little from the library pose.
- A planted foot does not slide: walking speed must equal the speed inside the motion. The knee must open evenly, without a snap.
- Things in the hand come first: place the phone, bowl, wheel or bag by the body, then let the arms reach for it (two-bone IK) and close the fingers.
- A bought or recorded motion made for one camera or body: move the camera or attach the thing differently, but do not rebuild every motion. Rebuilt ones gave rubber fingers in the example studied.
- Watch the whole loop of a generated or downloaded motion on a person before using it. Do not give the same motion to everybody.
- Being pushed: stagger, fall as a physical body, stay a moment, get up over the knees. A body needs a physics asset for this, otherwise it silently does nothing.

- A person made of several meshes (head, body, clothes, bag) needs one leader: set the others to follow its pose (Unreal: Set Leader Pose Component, target = the follower, leader = the body). Otherwise legs stay behind in the old pose. It is also cheaper than one animation per part.
- New body, but hand sockets and motions belong to the old one: keep the old mesh hidden as leader, set it to refresh its bones always, and let the new one follow. Good for a trial; for a crowd put the sockets on the new skeleton instead, a hidden body still costs time.
- Hair that vanishes a few steps away: the detail levels of head, body and hair change at different distances. Tie them together (LOD Sync).

## Checks
- Direction of travel against direction of the nose (nose point minus back of head). More than 30 degrees apart: walking sideways or backwards.
- After import compare position, rotation **and scale** of each bone with the reference skeleton. A scale of 100 leaves only hands in the picture.
- Close-up film of the face, hands, hem and feet, not only a wide view.
