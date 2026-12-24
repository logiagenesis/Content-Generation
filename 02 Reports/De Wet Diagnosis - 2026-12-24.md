# De Wet Flow videos - diagnosis

Date: 2026-12-24. Input: `01 Evidence\De Wet Flow session - prompts and results - Claude account.md`,
checked against `Verified Facts - 2026-12-24.md`. I have not seen the videos themselves, only the written account.
Where I say what "would" work, that is judgement, not a test.

## Bottom line

Flow was not the problem and the research was not the main problem. The model names, the 9-credits-per-3-seconds
price and most of the playbook were correct. The session failed because Claude ignored facts it already had and
made poor creative decisions, then reported "done" instead of "this does not meet the brief".

## Corrected after reading Google's own guides

See `What Google Teaches - read first-hand 2026-12-24.md`. Three findings rank above everything below.

1. The prompts were far too long. Google teaches short, clear prompts and warns against crowded ones. Its own motion prompt for a still is one line. Ours ran to 150 to 250 words.
2. The rings were never set up as named @ references, which is Google's documented way to keep a product identical. They were described in words instead.
3. The one-take was built with Start + End frames, which Google says carry no motion from clip to clip. Extend in Scenebuilder is the tool that carries camera, motion and light across the join. It was never tried. My own statement that a single take is "probably not achievable on Pro" was wrong.

## What the session's own account gets right

Its section 14 is accurate. The worst three:

1. It froze the ring to protect the product photo, which removed everything that makes video look expensive.
2. It turned "about 1.8 seconds per ring" into eight separate clips, when the brief said flowing.
3. It ran the same prompt eight times.

## What that account misses

| # | Finding | Evidence |
|---|---|---|
| 1 | The three "master prompts" were written for an agent Dennis does not have. The playbook in Appendix B says in its own table "Early access, Google AI Ultra, desktop web only". Dennis is on Pro. Claude had the fact and wrote for the Ultra agent anyway | Appendix B section 1; Google blog 15 Dec |
| 2 | Every clip was generated at 720p. The playbook's own rule 10 says draft at 360p. 360p costs a third, and upscaling a clip of 10 s or less to 1080p costs nothing. The 333 confirmed credits would have been about 111 | Flow credits help |
| 3 | 333 to 357 credits is about a third of a month's Pro allowance (1,000 plus 50 a day), spent in one afternoon, 243 of it on rejected work | Flow credits help |
| 4 | The fix that worked cost nothing. Images are 0 credits on Pro. The silk still was the turning point and it was free. All look-and-feel testing should have been done on stills before any video credit was spent | Flow image help |
| 5 | 3-second clips were the wrong unit. That is Omni's minimum. Pro allows up to 15 seconds. A camera cannot do anything worth watching in 3 seconds, less after trimming to 1.75 | Flow models help |
| 6 | Same image as first and last frame is the documented way to make a loop. Video 3 was built that way, so a static result was guaranteed | Frames guidance |
| 7 | The silk prompts describe each ring in words ("emerald cut", "halo of small round stones") from Claude's own reading of the photos. Guidance is to let the reference carry appearance. If a description was wrong the model may have followed the words. Nobody has compared the eight redrawn rings with the real ones | Section 12 of the account |
| 8 | Claude approved 63 credits of generation without reading the agent's shot plan | Section 13 of the account |
| 9 | The credit balance was never read and the final video was never watched through. Four frames were checked | Sections 16 and 13 |
| 10 | One take only, one output each time. Every source that gets good results picks from several takes. At 360p three takes cost the same as one at 720p | Playbook rule; transcripts |

## What was done correctly and should be kept

- Nano Banana 3 at 2K, High thinking, 9:16.
- Two labelled references per ring: product photo to copy, scene image for the set only, "do not include the ring from the scene reference". This matches Google's guidance exactly.
- Logo and prices composited as real pixels instead of generated.
- Different first and last frames to carry a transition between rings.
- The agent's stated limits (cannot stitch, cannot lay one music track, will redraw a logo) are correct for the Pro agent.

## Open risks that are not about Flow

1. The rings on screen are now AI-redrawn pictures of real, priced, one-of-one products. Each must be checked stone for stone against the shop photo before anything is posted. A wrong ring in an advert is a client problem.
2. Petals conflict with De Wet rule 5.1 and the brand tokens. Dennis has not ruled on it.
3. VB1097 is marked HOLD in the client's own file and is ring 1.

## Opinion: how I would build it on Pro

Untested. To be proven on stills first, which costs nothing.

1. Stills first, video last. Get all eight silk stills right and verified against the shop photos. Regenerate ring 5. Zero credits.
2. Remove the verbal ring descriptions from the still prompts. Keep the labelled references and the keep clause.
3. Fewer, longer clips. Four clips of 6 seconds, each travelling from one ring to the next two, gives more camera per clip than seven clips of 3 seconds.
4. Draft every clip at 360p, two or three takes each. About 6 credits a take. Pick, then upscale the keepers to 1080p for nothing.
5. A true single unbroken take of eight different rings is probably not achievable on Pro. Maximum clip is 15 seconds, and long Extend chains drift. The honest target is "reads as one take": matched frames at each join, camera never stopping.
6. End card, logo, text and music: the agent cannot do these in chat. Flow has tools that claim to (Stringout Creator, Transition Machine, Type Overlays, Mondo Sonico). Test them before deciding; otherwise use an editor.
7. Budget for the whole job done this way: roughly 80 to 120 credits including retakes.

## Added after the live check

See `Live Check of Flow - 2026-12-24.md`. Balance is 702 credits. The One Take video was stepped through at seven points: each ring is clearly visible for roughly a third of its 3 seconds and all eight sit in near-identical poses, so it reads as the same shot repeated with a wipe between.

## Still needed

- Dennis's verdict on "De Wet - One Take on Silk".
- The exported videos or screen captures, so the diagnosis can be checked against what is actually on screen.
