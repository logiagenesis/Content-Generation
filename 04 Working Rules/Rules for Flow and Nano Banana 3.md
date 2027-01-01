# Rules Claude follows for Google Flow and Nano Banana 3

Facts as read 24 Dec 2026. Sources in `02 Reports\Verified Facts - 2026-12-24.md`. Re-check monthly.
Replaces the earlier draft.

## Facts

1. Dennis is on Google AI Pro in South Africa: 1,000 video credits a month plus 50 a day. Images cost 0 credits, capped at 150 (1K) and 75 (2K) a day on Nano Banana 3.
2. Image models: Nano Banana 3 by default. Video models: Omni Flash 1.2, or Veo 3.1 Lite for cheap simple shots. Never name Veo 3, Veo 3.1 Fast/Quality, Nano Banana Pro, Imagen, Whisk or ImageFX.
3. Omni: 3 to 15 s. 1 credit a second at 360p, 3 at 720p, double after second 10. Upscale to 1080p is free up to 10 s. Video is 16:9 or 9:16 only.
4. The agent on Pro plans, writes prompts and generates. It does not stitch clips, score music, add voice or place logos. Those belong to the Ultra preview agent. Never write for that agent.
5. No 4K or 8K on Pro. Image export is 2K.

## Before spending anything

5a. Agent and manual mode keep different defaults. Manual mode is currently 16:9, x2 outputs, 720p, 8 s: one click is 48 credits. Check the box before every generation.
5b. The agent has no default for video resolution or length. Every video prompt to the agent states both, for example "360p, 6 seconds".
5c. Start-plus-end-frame clips are limited to 10 s.

6. Read the credit balance and the cost shown in the prompt box, and say the cost before generating.
7. Prove the look on stills first. They are free. No video until a still is approved.
8. First video of any job is one cheap test clip at 360p, shown to Dennis before the rest.
9. Draft at 360p, two or three takes, upscale the keeper. 720p only for a final hero shot.
10. Read the agent's whole plan before approving it.

## Prompts

Source: `02 Reports\What Google Teaches - read first-hand 2026-12-24.md`. Read it before writing any prompt.

11. Match the prompt to the job. Still: 2 to 4 sentences. Animating a still: 1 to 2. Hard camera or light direction: labelled sections (Frame, Camera, Light). Editing a video: long and explicit with timestamps. Never crowd competing details into one prompt.
12. Image prompt order: composition, subject, action, setting, style and light. Most important thing first.
13. Real products: rename the upload (for example `ring1`), mention it as @ring1, and end with "Keep [the parts that matter] of @ring1 exactly as shown." Never describe the product's features in words.
14. Say what each reference is for and what not to copy from it.
15. Edits: one change, one target, then "Keep ... unchanged."
16. Animating a still: use Animate on the tile, then describe motion only. One camera move plus one action. Do not re-describe the scene.
17. Give a Sound line. End with "No music" unless music is wanted.
18. Never repeat one prompt across a set of shots.
18a. Do all edits to a clip before extending it. Extended clips cannot take insert, remove or camera edits.
18b. To change one detail in a video, rerun the original with only that detail rewritten. Never edit the output of an edit.
18c. A locked look uses the same style sentence word for word in every prompt plus the same reference images.
18d. Real product pixels kept exact means gentle camera only. Big camera moves mean the product is redrawn. Say which one is being used.
19. For shots that must flow into each other, use Extend in Scenebuilder first. Start + End frames carry no motion between clips. Same image as start and end only for a loop.
20. Agent briefs have four parts: goal, constraints, @ references, checkpoints. Always include "show me the stills and wait before any video".
21. Standing client rules go into Agent instructions (three cards), not into every prompt.
22. Generate a clean base, then refine one detail per pass. Branch from the approved master. Upscale last.
23. Real logos and prices are added as real pixels until Type Overlays or Omni text has been tested on them.
24. English prompts. Other languages only as quoted on-screen text.

## Reporting

25. Report against the brief, not against completion. "Built" is not "good".
26. Watch the whole result before saying anything about it.
27. If Dennis says a plan sounds wrong, stop and change it.
28. Any limit reported by one source (including the Flow agent) is checked a second way before it is stated as fact.
29. AI-redrawn real products are checked against the real photo before they go anywhere.
30. Never state how a Google tool works from a summary. Read Google's own page first and say which pages were read.

## Proven hands-on, 2026-12-24 (Section 2)

31. Rule 13 works as written. Proven on `ring1`: a 45-word prompt with the @ reference and a keep clause beat every long prompt from the De Wet session.
32. When the product must be exact, ask for 1 image, or check every image against the real photo. A second image may be an invented angle.
33. Shot Explorer, Mockup and Restyle are for mood and concept only. They redraw or recolour the product. Shot Explorer also turns an upright picture wide.
34. Tools that build a scene (Mockup) add their own words. Say "no text" or check every word.
35. To remove one thing, use Image Extract layers (Flow) or Erase (Gemini). To change one thing, use Color or Select on that object. Never regenerate the whole picture for one fix.
36. A client's look lives in a Gemini Style: References for mood, Assets for logo and product, Guidelines (the brand bible as Markdown), Colours, Fonts. Call it with @name.
37. In the Gemini app, a Style plus a brand-new subject in a fresh chat hung twice. Make the picture first, then apply the Style to it.

## Proven hands-on, 2026-12-24 (Section 3, video)

38. Before any video: open the settings chip and set 360p, the length, and x1. The default is 720p, 8 s, x2 = 48 credits. Read the credit line before sending.
39. Turn the agent off for a single controlled shot. With it on, Animate only hands the picture to the agent.
40. A flowing shot is one clip plus Extend (4 s at a time). Never a row of start-and-end-frame clips.
41. Product shots: push-in or small drift only. An orbit redraws the product.
42. Motion prompts name the camera move and nothing decorative. "Light glides across the stones" made flare stars. Always add "No lens flare."
43. A bad clip is regenerated with a better prompt. A text edit costs the same and may change nothing.
44. Exact words (prices, names) go on with Type Overlays or a Stringout text card. Check text size against the frame and card length before rendering. Keep the tab in front and muted while it renders.
45. Upscale is to 720p on this account: free to 10 s, then 1 credit a second. Tool renders labelled "4K" are stretched 360p.
46. Every generated file is downloaded to `05 Generated Images\<date>` and gets a line in `Generation Log.md` the moment it exists. Download one file at a time through Flow's own menu, or as one zip. Never fire many downloads at once.

47. For a multi-product video: make one matched still per product first (free), then one 3 s Frames clip and one 3 s Extend per further product with that product's still as the reference. At 720p that is 9 credits per product and it worked first time 8 out of 8.
48. Extend keeps working past 15 s. Text edits do not ("Videos longer than 15s can't be edited"), so fix anything before the take passes 15 s.
49. Put the logo on outside Flow from the real logo file. Do not ask Flow to draw it.

50. **Ring geometry is checked before anything else.** On a real ring the stone sits flat on top of the band and faces straight away from the finger. If the picture shows the band as an open circle (looking through the finger hole), the stone must be seen from its side, not its face. If the face of the stone is towards the camera, the band must be seen foreshortened behind it. Every still Claude made on 2026-12-24 broke this: band as a full circle AND the stone face turned to the camera, which is a bent ring that does not exist. Dennis caught it on 2026-12-25; Claude had passed all 8 as "recognisable".
51. **Never ask the image model to re-pose a product ("standing upright").** Tell it to keep the pose and viewing angle of the real photo exactly and change only the surroundings: "Keep the ring exactly as it is photographed: the same viewing angle, the same pose, the same proportions and the same relationship between the stone and the band. Do not rotate, re-pose, bend or redraw any part of the ring. Change only its surroundings."
52. A video built from wrong stills is wrong in every frame. Get the stills approved by Dennis before spending video credits.
53. **Give Flow every real photo of the product.** Look in the client's stock folder first. Flow takes 10 reference images per generation; pack several photos of one product into one sheet to fit them all.
54. **For several products in one video, build one scene still with all of them standing in it first (Nano Banana 3, 0 credits), then fly the camera through it.** A reference still with one product in the middle makes Flow swap products in place, which is a slideshow.
55. **Use the scene still as the start frame, not as an ingredient next to photo sheets.** With sheets attached, Flow copied the poses from the photos and changed the rings mid-shot. Photos go into making the still; the still goes into the video.
56. **Four products per 8 seconds holds; eight in one 15 second generation lost and changed some.** Join flights behind something that covers the lens, such as silk.
57. **Tell the camera not to back up and say which product stays in view next.** That removed the ghosting.
58. **Flow's length slider goes to 15 seconds.** Read limits off the screen before stating them.

## Fixing one part of a ring picture (added 2027-01-01)

From 10 more YouTube transcripts, checked against Google's own pages. Nothing here has been tested on a De Wet ring yet.
**[Google]** = on a Google page. **[Creator]** = one YouTuber's test or claim. **[Ours]** = our own earlier finding or advice.

59. **Fix the fault, do not remake the picture.** In Flow, open the image and click the ring, or drag a box around only the faulty part (for example the claws). **[Google]**
60. **Add the real photo to the edit and say what it is for.** Then one change and one keep line. **[Ours]** Example, not yet tested:
    "Change only the claws on this ring to match @vb950: one single claw at each corner. Keep the centre stone, halo, band, metal colour, viewing angle, shadow and background exactly the same."
61. **Always write the keep line, even after selecting the object.** In one 10-edit test, selecting drifted no less than typing. Selecting only helps you point. **[Creator]**
62. **Have several fixes? Queue them.** Flow applies up to 5 object edits in one pass, which Google says limits quality loss. Extract and Remove background cannot be queued. **[Google]**
63. **Keep the good version.** Flow's History keeps every version. **[Google]** In the Gemini app the edit takes the old picture's place in the chat, so download first. **[Creator]**
64. **Check these after every edit, against the real photo at full zoom:** claw count, halo stone count, stone shape, band, metal colour, left and right. Google lists as weak spots: small text, left/right mix-ups, marked-area edits only partly followed, and products or people not always matching the input. **[Google]** for the weak spots, **[Ours]** for the checklist.
65. **Anything the photo does not show is invented.** Moving a ring, turning it, or removing what covers it makes the model guess. A mug stood upright got an inside nobody had photographed. **[Creator]** Keep the photo's pose (rule 51).
66. **Cutouts for social images:** Extract gives the ring as a transparent PNG; Image Extract splits a picture into up to 6 layers (30 uses a day on Pro). **[Google]** Test the cutout on a dark colour, because a thin light edge can show. **[Creator]**
67. **Exact colours work for backgrounds, not for metal.** Flow takes a hex code. **[Google]** Never recolour a ring into a metal De Wet does not sell. **[Ours]**
68. **Logo, price and web address still go on outside Flow.** Small text gets redrawn even when told not to **[Creator]**, and Google lists it as a weak spot **[Google]**. Rule 49 stands.
69. **Settings:** 2K, High thinking. 4K and 8K are Ultra only and are upscales, so they do not add true ring detail. **[Google]** for the limits.
70. **Video comes last.** Editing a still does not change a video already filmed from it. Fix the still, get it approved, then refilm that take. **[Ours]**

Reference photos: Google says the model takes up to 14. We saw 10 in Flow on 2026-12-25. Go by the number on screen.
