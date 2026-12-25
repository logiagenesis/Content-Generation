# Prompts used, word for word (2026-12-24)

Model for video: Omni 1.2 Flash. Model for images: Nano Banana 3. All 9:16.
Earlier De Wet prompts (the petal versions) are in `01 Evidence`.

## Product still - REJECTED 2026-12-25: "standing upright" bent the rings

Do not reuse. See rules 50 and 51. The keep-the-pose prompt that replaced it is in the Generation Log under "Corrected stills - real pose".

Settings: Image, Nano Banana 3, 9:16, 2K, High, x1. `@ringN` is the uploaded real product photo.

> `@ringN` standing upright on soft folds of ivory silk, deep navy background falling into shadow. Macro close-up, 100mm lens, shallow depth of field, one hard key light from the upper left. Keep the stones, setting, band and metal colour of the ring exactly as shown. No petals, no text.

## v1 video - REJECTED as a slideshow

Opening clip (Frames, start = ring 1 still, 720p, 3 s, 9 credits):

> Slow, smooth push-in toward the ring. The silk and the light stay still. No lens flare. Sound: soft room tone. No music.

Seven Extends (3 s each, next ring's still as reference, 9 credits each):

> The camera keeps moving in one smooth motion: it glides to the right across the silk, the ring in view slides out of frame on the left, and the camera arrives at the ring from the reference image, standing on the same ivory silk, and settles on it. Keep that ring exactly as in the reference. No lens flare. No music.

Why it failed: "stay still" and "slides out of frame" are instructions for a slideshow.

## Motion tests (360p, 6 s, 6 credits each)

**A - ring turns. WORKS.** Start = ring 1 still.

> The ring slowly turns on the spot, a full quarter rotation, so its side profile and the diamonds along the band come into view. The camera arcs low around it in the opposite direction. A soft breeze ripples the silk behind. A narrow band of light sweeps across the stones and they glitter. Shallow depth of field. Keep the ring's design exactly the same. No lens flare stars. Sound: soft room tone, no music.

**B - camera flight. WORKS.** Start = ring 1 still, End = ring 2 still.

> One continuous, energetic camera move with no cut and no wipe: the camera pulls back from the first ring, sweeps low and fast across the rippling ivory silk with motion blur, the silk folds rushing past the lens, then rises and lands in a close-up on the gold ring, which catches a moving glint of light. Real travel through space. No lens flare stars. Sound: soft whoosh, no music.

**C - hand lifts ring. FAILS** (ghost image, ring redrawn). Start = ring 5 still.

> A woman's elegant hand with natural short nails reaches in from the right, gently picks the ring up off the silk between thumb and forefinger and lifts it toward the camera, turning it slowly so the diamonds flash. The silk shifts where the ring was. The camera follows the ring upward, background falls out of focus. Keep the ring's design exactly the same. No lens flare stars. Sound: soft fabric rustle, no music.

## v2 video - REJECTED 2026-12-25, built on bent rings (Frames, start + end still, 720p, 4 s, 12 credits each)

Every prompt starts with "One continuous shot, no cut, no wipe, no dissolve." and ends with "Both rings keep their exact design. No lens flare stars. No music."

1. Ring 1 to 2 (checked, good): The camera holds on the first ring for a beat as a band of light sweeps over its diamonds, then pulls back and sweeps low and fast to the right across the rippling ivory silk with motion blur, silk folds rushing past the lens, and lands in a close-up on the gold ring, which catches a moving glint.
2. Ring 2 to 3: The camera lifts up and over the gold ring, tilts down and dives forward across the flowing ivory silk folds with motion blur, then levels out and pushes in to a close-up on the white gold ring as soft light moves across its stones.
3. Ring 3 to 4: The camera arcs a quarter turn around the white gold ring, then whips to the left, skimming fast and low over the ivory silk with motion blur, and settles in a close-up on the yellow gold ring as a glint travels along its band.
4. Ring 4 to 5: The camera pulls back from the gold ring and cranes high above the silk, the fabric rippling gently below, then descends in a smooth curve and lands in a close-up on the white gold ring lying on the silk, light sliding across its diamonds.
5. Ring 5 to 6: The camera slides past the white gold ring so close that it blurs out of focus, keeps tracking to the right just above the silk surface with shallow depth of field, then racks focus sharply onto the yellow gold ring standing ahead and pushes in to a close-up.
6. Ring 6 to 7: The camera drops low and flies forward through a valley between two tall folds of ivory silk, the fabric brushing past both sides of the lens, then bursts out into the open and rises to a close-up on the white gold ring as a highlight runs along its stones.
7. Ring 7 to 8: The camera glides in a slow arc around the white gold ring as light sweeps over it, then drifts away across the rippling ivory silk and curves in toward the final two-tone ring, slowing down gracefully and coming to a gentle stop in a close-up.

All seven clips were finished and joined. Verdict per clip is in the Generation Log.

## Gemini app

Saved Style test: make the image first, then `@navyivorysilktest Redo this image in this style.` Starting a fresh chat with the style and a new subject hung twice.

## v4 camera flight (2026-12-25)

**Scene stills (Nano Banana 3, 9:16, 2K, High; references: one sheet per ring with all its real photos).** Four rings standing upright on an ivory silk path between navy folds, staggered left, right, left, right, camera low, each ring described by metal, stone shape, halo and band, stones flat on top facing straight up, never tilted to the camera.

**Flight A (Omni 1.2 Flash, Frames, start frame `quadA`, 9:16, 720p, 8 s):** One unbroken macro camera flight through this exact scene, one physical camera path with no cut, no dissolve, no fade, no ghosting. The four rings are solid metal standing upright and still on the silk: they never move, turn, tilt, bend, change colour or change design, and no ring appears or disappears. Only the camera travels, like a tiny drone. [Then: glide to ring 1; slide right to ring 2 while ring 3 stays visible; slide sideways left, never backing up, to ring 3; slide right and forward to ring 4 and glide around it.] In the final half second a dark navy silk fold very close to the lens sweeps across and covers the entire frame. Smooth constant speed, about two seconds per ring, strong parallax, shallow depth of field. No star flares, no text, no music.

**Flight B:** same prompt with rings 5 to 8, start frame `quadB`, ending with ring 8 large and centred, no silk cover.
