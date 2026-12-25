# Generation log

Every picture or video Claude generates in a Google tool is saved under this folder and gets a line here.
Newest day at the bottom. Cost is Flow credits. Images cost 0.

## 2026-12-24

Folder: `2026-12-24\Flow` and `2026-12-24\Gemini app`. Project in Flow: "Dec 24 - 13:25".

| File | Tool and model | Settings | Prompt or action | Cost | Verdict |
|---|---|---|---|---|---|
| 01 ring1 on ivory silk - image 1 - 2K.jpg | Flow, Nano Banana 3 | 9:16, 2K, thinking High, 2 images | `@ring1` standing upright on soft folds of ivory silk, deep navy background falling into shadow. Macro close-up, 100mm lens, shallow depth of field, one hard key light from the upper left. Keep the stones, setting and band of the ring exactly as shown. | 0 | Good. Matches the product by eye. No petals, no flare |
| 02 ring1 on ivory silk - image 2 invented back view - 2K.jpg | same run | same | same | 0 | Not usable as a true product picture. The model invented a back view |
| 03 image 1 with silk recoloured navy - 2K.jpg | Flow image editor, Color | hex #0C145C on "fabric background" | one click, Apply | 0 | Works. Ring untouched |
| 04 ring cut out - transparent - 2K.png | Flow image editor, Extract | on "Ring" | one click | 0 | Works. Clean transparent cut-out |
| 05 Image Extract layers - gold ring with petals.zip | Flow tool, Image Extract | on the older "Ring on silk satin" picture | 4 layers: stone, ring, petals, background | 0 | Works. Petals come off as a layer |
| 06 Shot Explorer - side - Pro - 1K.jpg | Flow tool, Shot Explorer | Perspective: side, Pro | button | 0 | Pretty, but the side of the ring is invented. Came back 16:9 from a 9:16 picture |
| 07 Shot Explorer - overhead - Fast - 1K.jpg | Flow tool, Shot Explorer | Perspective: overhead, Fast | button | 0 | Bad. Ring is a dot |
| 08 Mockup - billboard - Pro - 1K.jpg | Flow tool, Mockup | billboard, Pro | button | 0 | Looks real, but it added its own words ("THE DIAMOND COLLECTION") |
| 09 VIDEO test 1 - push-in - 360p 6s - 6 credits.mp4 | Flow, Omni 1.2 Flash, Frames, start frame = file 01 | 9:16, 360p, 6 s, 1 take | Slow push-in toward the ring as light glides across the stones. Sound: soft room tone. No music. | 6 | Push-in is smooth and the ring holds. "Light glides" produced star flares at seconds 1 to 3 |
| 10 VIDEO test 2 - edit then two extends - one take 14s - 360p.mp4 | Flow scene editor, Omni 1.2 Flash | text edit, then Extend 4 s, then Extend 4 s | Edit: "From 0:01 to 0:04, remove the star-shaped lens flares on the stone. Keep the ring, the silk, the camera push-in and the timing unchanged." Extend 1: "The camera keeps moving in one smooth motion, now arcing slowly to the right around the ring. No lens flare. No music." Extend 2: "The camera keeps arcing in the same smooth motion and settles on the side of the ring, then holds still. No lens flare. No music." | 6 + 4 + 4 | One unbroken 14-second take. Both joins are invisible. But the flares are still in the first 6 seconds, and as the camera goes round the ring is redrawn (stone looks smaller, halo changes) |
| 11 VIDEO test 3 - Stringout Creator - text card plus clip.mp4 | Flow tool, Stringout Creator | 9:16, Full, one text card + the 14 s clip | Text card: "Claude test card" | 0 | Works as a joiner. The card only lasts 0.4 s |
| 12 VIDEO test 4 - Type Overlays - typed text over the clip.mp4 | Flow tool, Type Overlays | Instrument Sans, Medium, size 84, white | Text: "TEST R 12 345" over the 14 s clip | 0 | Words exact, but too wide for the frame and cut off at the sides. 11-minute render |
| Gemini app\10 ring from words only - after Select, Resize, Erase, Golden hour.jpeg | Gemini app, Images (Nano Banana 3) | 9:16 then resized 1:1 | Words only, no product photo. Then Select (background to burgundy velvet), Resize 1:1, Erase (shadow), Restyle Golden hour | 0 | Tools all work. Not a De Wet ring. Golden hour turned the white gold yellowish |
| Gemini app\11 test earrings - plain.jpeg | Gemini app, Images | 1:1 | A pair of pearl drop earrings in yellow gold on ivory silk, macro close-up, 1:1. | 0 | Test subject only. Made up, not stock |
| Gemini app\12 test earrings - with the saved Style applied.jpeg | Gemini app, saved Style @navyivorysilktest | 1:1 | `@navyivorysilktest` Redo this image in this style. | 0 | The Style carried its look (burgundy velvet, cream silk, hard light) onto a different product |

Credits: 702 at the start of the day, 682 after the rows above.

### Older pictures from the same Flow project

`2026-12-24\Flow\Whole project - every image at full size` holds 55 pictures, `flow_001` to `flow_055`: every image that was in the project at 17:20, including the earlier De Wet session (the petal pictures and the One Take stills). Those were generated before this log existed. Their prompts are in `01 Evidence\De Wet Flow session - prompts and results - Claude account.md`.

## De Wet final video - 2026-12-24, 18:30 to 19:00

Credits: 682 before, 610 after. 72 spent, all of it in the finished video (8 x 9). The stills cost nothing.

| File | Tool / model | Settings | Prompt | Credits | Verdict |
|---|---|---|---|---|---|
| De Wet final\stills used\still2 ... still8 (7 files) | Flow, Nano Banana 3 | 9:16, 2K, High, x1, real ring photo as `@` reference | `[ring upload]` standing upright on soft folds of ivory silk, deep navy background falling into shadow. Macro close-up, 100mm lens, shallow depth of field, one hard key light from the upper left. Keep the stones, setting, band and metal colour of the ring exactly as shown. No petals, no text. | 0 | Matched set. Each is recognisably its design. Not compared pixel for pixel with the real photos. Ring 2 gold leans slightly rose |
| (ring 1 still is `Flow\01 ring1 ivory still`) | | | | | |
| De Wet final - work in progress\wip 01 - rings 1 to 2 - 720p 6s.mp4 | Flow, Omni 1.2 Flash, Frames then Extend | 9:16, 720p, 3 s + 3 s | Opening: Slow, smooth push-in toward the ring. The silk and the light stay still. No lens flare. Sound: soft room tone. No music. Extend: The camera keeps moving in one smooth motion: it glides to the right across the silk, the [first] ring slides out of frame on the left, and the camera arrives at the ring from the reference image, standing on the same ivory silk, and settles on it. Keep that ring exactly as in the reference. No lens flare. No music. | 18 | Good. Checked by contact sheet |
| De Wet final - work in progress\wip 02 - rings 1 to 5 - 720p 15s.mp4 | same, 3 more Extends with `still3`, `still4`, `still5` | 3 s each | Same Extend prompt ("the ring in view slides out") | 27 | Good. Every ring arrived sharp and correct first time |
| De Wet final - work in progress\wip 03 - rings 1 to 8 - 720p 24s - no end card.mp4 | same, 3 more Extends with `still6`, `still7`, `still8` | 3 s each | Same Extend prompt; ring 8 adds "settles on it and holds still" | 27 | Good. This is the untouched Flow download, 720x1280, 24 s |
| De Wet final\De Wet Jewellers - 8 rings - 720p 9x16 - FINAL.mp4 | wip 03 + end card joined by Claude with ffmpeg (not Flow) | 720x1280, 26.3 s, 0.7 s fade into the card | none | 0 | Final. End card is the real logo file from the De Wet site folder on ivory #F4F1EA. Nothing AI-drawn on it |
| De Wet final\end card - real logo.png | made by Claude from `de-wet-logo.png` | 720x1280 | none | 0 | Real logo pixels, scaled down only |

Known faults in the final: 720p is the top resolution Flow gives on this plan. Each ring is on screen 3 s, not the 1.5 to 1.8 s in the brief (3 s is the shortest Extend). The move between rings reads as a slide/wipe with a visible straight edge, not a true camera pan. No petals, by client rule 5.1. VB1097 (ring 1) is marked HOLD in the client file and is still in the video.

## Motion tests - 2026-12-24, 19:17 to 19:25 (after Dennis called the final "a slideshow")

All Flow, Omni 1.2 Flash, Frames, 9:16, 360p, 6 s, x1, 6 credits each. 18 credits (610 to about 592, not re-read).

| File | Start / end frame | Prompt | Verdict |
|---|---|---|---|
| Motion tests 360p\test A - ring 1 turns, light sweep.mp4 | ring 1 still / none | The ring slowly turns on the spot, a full quarter rotation, so its side profile and the diamonds along the band come into view. The camera arcs low around it in the opposite direction. A soft breeze ripples the silk behind. A narrow band of light sweeps across the stones and they glitter. Shallow depth of field. Keep the ring's design exactly the same. No lens flare stars. Sound: soft room tone, no music. | Real motion. The ring turns to full side profile and stays the same ring |
| Motion tests 360p\test B - camera flight ring 1 to ring 2.mp4 | ring 1 still / `still2` | One continuous, energetic camera move with no cut and no wipe: the camera pulls back from the first ring, sweeps low and fast across the rippling ivory silk with motion blur, the silk folds rushing past the lens, then rises and lands in a close-up on the gold ring, which catches a moving glint of light. Real travel through space. No lens flare stars. Sound: soft whoosh, no music. | Real camera travel across the silk and a real approach to ring 2. Ring 1 leaves the frame abruptly near the start |
| Motion tests 360p\test C - hand lifts ring 5.mp4 | `still5` / none | A woman's elegant hand with natural short nails reaches in from the right, gently picks the ring up off the silk between thumb and forefinger and lifts it toward the camera, turning it slowly so the diamonds flash. The silk shifts where the ring was. The camera follows the ring upward, background falls out of focus. Keep the ring's design exactly the same. No lens flare stars. Sound: soft fabric rustle, no music. | Hand looks real, but there is a ghost double-image mid-clip and the ring is redrawn (band changes). Not usable as is |

Lesson: the first final was a slideshow because every prompt told the model to keep things still and only slide the camera. Start frame + end frame (two stills) with a described camera move gives real travel. A described action on the product gives real motion and, for a simple turn, kept the ring intact.

## De Wet v2 - real motion - 2026-12-24, 19:33 to 19:50

Flow, Omni 1.2 Flash, Frames with start AND end still, 9:16, 720p, 4 s, x1. 7 clips x 12 = 84 credits (about 592 to about 508, not re-read). Prompts word for word in the repo file `PROMPTS.md` and in `De Wet v2 - real motion\clips`.

| File | Verdict |
|---|---|
| clips\clip 1 - ring 1 to 2 | Good. Light sweep, real pan across silk. Small star glints on ring 1 |
| clips\clip 2 - ring 2 to 3 | Good. Camera rises, ring 3 approached from a distance |
| clips\clip 3 - ring 3 to 4 | Good, quick |
| clips\clip 4 - ring 4 to 5 | Weakest. Messy middle: dark silk, a stray ghost ring for a few frames |
| clips\clip 5 - ring 5 to 6 | Good. Ring 5 slides out of focus, ring 6 racks in |
| clips\clip 6 - ring 6 to 7 | Good flight between silk folds. Ends with a big star flare on ring 7 |
| clips\clip 7 - ring 7 to 8 | Good. Blurry mid-move, settles on ring 8 |
| music - Gemini - Silk and Stone - 60s.mp3 | Made in the Gemini app from a text request. Seconds 20 to 51 used. Claude cannot hear it; chosen by loudness shape only |
| De Wet Jewellers - 8 rings - v2 real motion - 720p.mp4 | 31.4 s. Clips joined end to start (shared frames), Flow audio removed, Gemini music added, small real logo at the bottom throughout, real-logo end card. Joined with ffmpeg |

## Corrected stills - real pose - 2026-12-25, 08:27 to 08:37

Reason: every still of 2026-12-24 showed a physically impossible (bent) ring. Flow, Nano Banana 3, 9:16, 2K, High, x1, 0 credits. Reference: the real product photo of each ring (uploads `ring1`, `ring2_VB1104...` to `ring8_VB834...`).

Prompt, same for all 8:

> Use the attached product photo of the ring. Keep the ring exactly as it is photographed: the same viewing angle, the same pose, the same proportions and the same relationship between the stone and the band. Do not rotate, re-pose, bend or redraw any part of the ring. Change only its surroundings: the ring now rests in that same pose on soft folds of ivory silk, with deep navy silk behind falling into shadow, a natural contact shadow under the band, soft key light from the upper left. Vertical 9:16, ring centred and large. No petals, no text.

| File | Verdict |
|---|---|
| 2026-12-25\De Wet stills - real pose\ring 1 ... ring 8 - real pose - on silk.jpg | Each ring sits in the three-quarter pose of its real photo, band foreshortened behind the stone. Claude's check only; NOT yet approved by Dennis. No video made from them |

## De Wet v3 - real rings, real motion - 2026-12-25, 08:41 to 08:56

Dennis: "if you stop, you sabotage... there's no reason for you to stop." Video made straight from the corrected stills, which he had been shown but had not yet approved.
Stills renamed `pose1` to `pose8` in Flow. Flow, Omni 1.2 Flash, Frames with start and end still, 9:16, 720p, 4 s, x1. 7 clips x 12 = 84 credits (about 508 to about 424, not re-read).
Every prompt starts "One continuous shot, no cut, no wipe, no dissolve." and ends "The rings are solid metal and never change shape: each keeps exactly the pose and design it has in its frame. No lens flare stars. No music." No camera move circles a ring.

| Clip | Middle of the prompt | Verdict (from frame sheets) |
|---|---|---|
| 1, ring 1 to 2 | holds a beat as soft light slides over the diamonds, lifts slightly, travels right across the rippling silk with motion blur, descends to the gold ring | Good. Rings keep the real pose |
| 2, ring 2 to 3 | pulls straight back and rises above the silk, travels forward over the folds, descends to the white gold ring | Ring 2 fades out with a ghost double image for a few frames at the start. Rest good |
| 3, ring 3 to 4 | pans quickly left, skimming low over the silk, settles on the yellow gold ring | Good |
| 4, ring 4 to 5 | cranes straight up until silk fills the frame, glides forward, lowers to the white gold ring | Big silk sweep in the middle. Rings correct |
| 5, ring 5 to 6 | tracks right just above the silk, shallow depth of field, focus sharpens onto the yellow gold ring | Good |
| 6, ring 6 to 7 | drops low and flies through a valley between two silk folds, lowers to the white gold ring | Good |
| 7, ring 7 to 8 | light sweeps over the ring, camera drifts right across the silk, eases to a gentle stop on the final ring | Good |

Final: `2026-12-25\De Wet v3 - real pose\De Wet Jewellers - 8 rings - v3 real rings real motion - 720p.mp4`, 31.4 s, 720x1280. Flow audio removed; same Gemini music as v2 (seconds 20 to 51); small real logo at the bottom throughout; real-logo end card. Joined with ffmpeg. Claude has not heard the audio or watched it play.

## 2026-12-25: De Wet v4, camera flight (built from all 77 real photos)

| Item | How | Credits | Verdict (from frame sheets) |
|---|---|---|---|
| Orbit test, VB834, 4 photos, 360p | Ingredients | 6 | Ring turns correctly. Dennis refused it: not all the photos |
| Ring 8 VB834, 16 photos, 720p 6 s | Ingredients | 18 | Good turn, right shape |
| Ring 1 VB1097, 5 photos, 720p 6 s | Ingredients | 18 | Ring jumps from lying to standing part way |
| Ring 2 VB1104, 7 photos, 720p 6 s | Ingredients | 18 | Fail: dissolves into a second pose |
| Take 1, 8 sheets + one-ring silk still, 360p 15 s | Ingredients | 20 | Fail: slideshow. Rings swap in place, rings 5 to 7 wrong |
| Scene stills `set8`, `quadA`, `quadB` | Nano Banana 3, photo sheets as references | 0 | Good. Rings recognisable, stones flat on top |
| Take 2, 8 sheets + `set8`, 360p 15 s | Ingredients | 20 | First real camera flight. Rings 4 and 7 missed, two rings wrong, two fades |
| Flight A take 1, sheets + `quadA`, 720p 8 s | Ingredients | 24 | Fail: rings change pose, ghosting, broken band |
| Flight A take 2, `quadA` as start frame, 360p 8 s | Frames | 8 | Rings hold. One ghost, wrong stone cut on ring 4 |
| Flight A take 3, `quadA` as start frame, 720p 8 s | Frames | 24 | Good. USED. Ends with navy silk covering the lens |
| Flight B take 1, `quadB` as start frame, 720p 8 s | Frames | 24 | Good. USED |

Final: 1080x1920 (enlarged from 720p), 17.4 s. The two flights join behind the navy silk that sweeps over the lens; the silk sliding
off again was added in ffmpeg. Flow audio removed, Gemini track "Silk and Stone", real logo and end card.
Known differences from the real rings: ring 5 (VB962) stone looks rounder than the real oval; ring 7 (VA291) shows one
step-cut centre stone where the real ring has stacked baguettes. Claude has not heard the audio or watched it play.
Prompts are in the repo's PROMPTS.md.
