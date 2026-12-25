# Lessons - Google Flow, Nano Banana 3, Gemini app (as tested 2026-12-24)

Seen first-hand in Dennis's account (Google AI Pro) unless marked otherwise.

## Bigger than the big one (2026-12-25)

All 8 stills showed rings that cannot exist: band seen as an open circle, stone face turned to the camera. The prompt said "standing upright", the model re-posed the ring and bent it, and Claude passed the result because the design was recognisable. Check the geometry first. Keep the real photo's pose; change only the surroundings. Rules 50 to 52.

## The big one

The first video came out as a slideshow because the prompts asked for one. Every prompt said "the silk and the light stay still" and "the camera glides... the ring slides out of frame". The model did exactly that. Video models move what you tell them to move. To get video, describe motion: what the camera does through space, what the product does, what the light and fabric do.

## What works

1. **Product stills (free).** Upload the real product photo, rename it, reference it with `@name` in a prompt of about 45 words, and end with a keep clause ("Keep the stones, setting, band and metal colour of the ring exactly as shown"). Nano Banana 3, 9:16, 2K. 8 out of 8 rings came out recognisable. **Corrected 2026-12-25: recognisable was not enough. All 8 were bent. Use every real photo and rules 50 to 55.**
2. **Real camera travel between two products.** Video > Frames, start frame = still of product A, end frame = still of product B, prompt describes one continuous camera move ("pulls back, sweeps low and fast across the rippling silk with motion blur, lands in a close-up on..."). Worked at 360p/6 s and at 720p/4 s.
3. **Real product motion.** Start frame only, prompt says the ring turns a quarter rotation while the camera arcs the other way. The ring turned to full side profile and stayed the same ring.
4. **Long single takes.** Extend adds 3 to 10 s to a clip, and keeps working past 15 s. (But Extend with a reference image gave slide-style changes, which is what made v1 a slideshow.)
5. **Exact words on screen.** Never from the video model. Use the Type Overlays or Stringout tools, or add them outside Flow.
6. **Logo.** Put the real logo file on outside Flow. Do not ask Flow to draw it.

7. **Music.** The Gemini app makes a 60-second instrumental track from a plain text request and offers an MP3 download. Use that and drop Flow's own sound.
8. **Joining clips.** If clip N ends on the same still that clip N+1 starts on, the clips join without a visible cut.

## What fails

- Text edits of a finished video ("remove the lens flares"): cost 6 credits, flares still there. Not possible at all on videos over 15 s.
- Orbit moves on a still: the ring gets redrawn (stone shrinks).
- A hand picking the ring up: hand looks real, but a ghost double image appears and the ring is redrawn.
- "Light glides across the stones" produces star-shaped lens flares. Say "No lens flare stars". Small glints still appear sometimes.
- Shot Explorer, Mockup and Restyle redraw or recolour the product. Mockup invents ad copy.
- Flow's generated sound for product shots is poor (Dennis: "a wannabe breeze"). Plan to replace the audio.

## What it costs (Omni 1.2 Flash)

| Thing | Credits |
|---|---|
| Images (Nano Banana 3) | 0, daily caps apply |
| Video at 360p | 1 per second |
| Video at 720p | 3 per second |
| Extend | same rate, 3 to 10 s |
| Text edit of a 6 s 360p clip | 6, and no price is shown first |
| Default manual video setting (720p, 8 s, x2) | 48 - check the chip before sending |
| Upscale 360p to 720p | free up to 10 s, then 1 per second |

A 720p clip's download menu offers "1080p Upscaled". Not tried yet; cost unknown.

## Limits met

- 720p is the highest generation resolution offered on this plan.
- Shortest clip and shortest Extend: 3 seconds.
- The cloud chat had no Flow MCP or API. **There is one on Dennis's PC: see `FLOW MCP.md`.** The same models are said to be available through the paid Gemini API (from Dennis's audit document; not checked by Claude).

## Working in the browser

- The agent toggle in the prompt box must be OFF for controlled shots, and switched back ON afterwards.
- Download one file at a time through the tile menu, or as one zip. Firing many downloads at once made Chrome block Flow downloads until Dennis allowed them again.
- Mute the Flow tab. It plays sound when a render finishes.
- Tile right-click menus differ between image, edited-image and video tiles. Look before clicking.

## 2026-12-25: what made real motion work

53. **Give Flow every real photo of the product.** Look in the client's stock folder first. Flow takes 10 reference images per generation; pack several photos of one product into one sheet to fit them all.
54. **For several products in one video, build one scene still with all of them standing in it first (Nano Banana 3, 0 credits), then fly the camera through it.** A reference still with one product in the middle makes Flow swap products in place, which is a slideshow.
55. **Use the scene still as the start frame, not as an ingredient next to photo sheets.** With sheets attached, Flow copied the poses from the photos and changed the rings mid-shot. Photos go into making the still; the still goes into the video.
56. **Four products per 8 seconds holds; eight in one 15 second generation lost and changed some.** Join flights behind something that covers the lens, such as silk.
57. **Tell the camera not to back up and say which product stays in view next.** That removed the ghosting.
58. **Flow's length slider goes to 15 seconds.** Read limits off the screen before stating them.
