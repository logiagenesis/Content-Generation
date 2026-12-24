# Section 3 - Video, hands-on - 2026-12-24

Done by Claude in Dennis's Flow account, in Chrome, project "Dec 24 - 13:25". Every clip was downloaded and looked at
frame by frame (one frame per second, plus eight frames across each join). Files are in
`05 Generated Images\2026-12-24\Flow`. Every item has a line in `05 Generated Images\Generation Log.md`.

Credits: 702 before, 682 after. Spent 20. Budget was 60.

## Tests

| # | Test | What was done | Cost | Result |
|---|---|---|---|---|
| 1 | Animate a still | Right-click the approved ivory-silk still, Animate. With the agent ON this only attaches the picture to the agent chat. With the agent OFF it loads the picture as the Start frame | 0 | PASS |
| 2 | Set the cheap settings | The box said "Video, 720p, 8s, x2" and "Generating will use 48 credits". Changed to 360p, 6 seconds, x1. It then said "6 credits" | 0 | PASS. Same shot, 6 credits in place of 48 |
| 3 | One-line motion prompt | "Slow push-in toward the ring as light glides across the stones. Sound: soft room tone. No music." Omni 1.2 Flash, 9:16 | 6 | PASS with a fault. Smooth push-in, ring holds its shape, sound track present. But "light glides across the stones" drew star flares on the stone at seconds 1 to 3 |
| 4 | Text edit on the clip | In the clip's editor: "From 0:01 to 0:04, remove the star-shaped lens flares on the stone. Keep the ring, the silk, the camera push-in and the timing unchanged." About 1 minute. No cost was shown before sending | 6 | FAIL. A new version was made, but the flares are still in the finished file |
| 5 | Extend, first time | Plus button after the clip, Extend. It offered 4 seconds. Prompt: "The camera keeps moving in one smooth motion, now arcing slowly to the right around the ring. No lens flare. No music." | 4 | PASS. 6 s became 10 s. The join at 6 s cannot be seen |
| 6 | Extend, second time | Same again: "The camera keeps arcing in the same smooth motion and settles on the side of the ring, then holds still. No lens flare. No music." | 4 | PASS. 10 s became 14 s. The join at 10 s cannot be seen |
| 7 | Stringout Creator | Tools, Templates. Imported the 14 s clip, set 9:16 and Full, added a text card "Claude test card", Save | 0 | PASS with a fault. Saved to the project as a new 14.4 s video. It is a simple joiner: clips, text cards, shuffle, trim. The text card only lasted 0.4 seconds, so it flashes past. Card length has to be set by hand |
| 8 | Type Overlays | Tools, Templates. Imported the 14 s clip, typed "TEST R 12 345", Render Video | 0 | PASS with two faults. The words came out exactly as typed, in the first 2 seconds. Fault 1: at the default size (84) the text is wider than an upright clip, so it was cut off at both sides ("ST R 12 3"). Fault 2: the render happens inside the browser tab and took about 11 minutes because the tab was not in front. It also played the clip's sound out loud while it worked |

## What this proves

1. **One unbroken take is possible on the Pro plan.** Extend carries the motion across the join. This is what the De Wet "One Take" needed and did not use. It was built from seven separate 3-second clips with start and end frames, which is why it stepped.
2. **The price of that take: 14 seconds at 360p cost 14 credits.** The De Wet session spent far more for a worse result.
3. **The camera going round the ring redraws the ring.** By second 11 the stone looks smaller and the halo has changed. Google's own guide says this: gentle camera keeps the product, big moves redraw it. A real product shot stays on a push-in or a small drift. An orbit is not safe.
4. **Words in the motion prompt become things on screen.** "Light glides across the stones" became flare stars. Describe the camera, and say "no lens flare" from the first prompt.
5. **A text edit is not a reliable fix.** It cost the same as making the clip again (6 credits) and did not remove the flares. Cheaper and surer: regenerate the clip with a better prompt.
6. **The defaults are the trap.** Manual mode opens at 720p, 8 s, 2 takes = 48 credits. Stringout Creator opens at 16:9 with every clip cut to 0.4 seconds.
7. **Upscaling is to 720p here, not 1080p.** The download menu on a 360p clip offers: 270p GIF, 360p original, 720p upscaled. For the 14 s clip the 720p upscale is priced at 4 credits (free up to 10 seconds, then 1 credit a second). The help page says 1080p. The account says 720p.
8. **Real words go on with Stringout cards or Type Overlays.** Both use typed text with a chosen font, weight, size and hex colour, so a price or a name comes out exactly as typed. Check the size against the frame and the length of the card before rendering. Keep the Flow tab in front while Type Overlays renders, and mute it.
9. **The two tools output a bigger file.** Both came back 1280 x 2274 from a 360 x 640 clip, labelled "4K, original size" in the download menu. It is the same soft 360p picture stretched, not real detail.

## Corrections to what Claude said before

| Said before | Now known |
|---|---|
| "A single unbroken take is probably not possible on Pro" | Wrong. Done today, 14 seconds, two invisible joins |
| "Do edits before Extend" (from Google's page) | Followed. The edit itself did not work, so the order did not help here |
| "Upscale to 1080p is free up to 10 s" | The account offers 720p, not 1080p. Free up to 10 s is consistent with the 4-credit price on 14 s |
| "Text edit costs unknown" | 6 credits for a 6-second 360p clip. Same as generating it |

## Audit of this section

| Promised | Done |
|---|---|
| Animate one still with a one-line prompt | Yes, tests 1 to 3 |
| Extend it twice to test a continuous take | Yes, tests 5 and 6. Watched frame by frame |
| One text edit on a clip | Yes, test 4. It failed and is reported as failed |
| Stringout Creator | Yes, test 7 |
| Type Overlays | Yes, test 8. Rendered, downloaded and checked |
| Stay near 60 credits | 20 spent |
| State the cost before generating | Done where Flow showed one (6 for the clip). Flow shows no cost before an edit or an Extend. Those were read from the balance afterwards |

### Not tested, said plainly

- 720p. Everything was 360p drafts. Fine detail on the stones at 720p is not known.
- Veo 3.1 Lite. Not needed, so the 10 credits were not spent.
- Ingredients mode, voices, start-and-end frames. Not in the Section 3 list.
- Transition Machine and Mondo Sónico (music and sound). Listed in the account, not opened.
- The sound. The files have a sound track. Claude cannot hear it.
- The ring in the video was not compared with the real VB1097 photo beyond "same ring by eye" for the first 8 seconds.

### Left behind in the Flow project

One video tile "Camera pushing toward ring" with 4 versions (6 s, edited 6 s, 10 s, 14 s), one Stringout video, one Type Overlays video. Stringout Creator and Type Overlays are now pinned under Tools. Manual video settings are now 360p, 6 s, 1 take (were 720p, 8 s, 2 takes). That is the safer setting, so it was left.
