# What Google itself teaches about prompting Flow

Read by Claude directly, in full, on 2026-12-24 in Dennis's Chrome. Not summaries.
This file overrides anything in the other reports that disagrees with it.

## What was read

| Source | Read |
|---|---|
| Google Cloud, "The ultimate Nano Banana 3 prompting guide", 9 Dec 2026 - https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana | Full text |
| Google DeepMind, "How to create effective prompts with Gemini Omni" - https://deepmind.google/models/gemini-omni/prompt-guide/ | Full text |
| Flow Academy lesson: Prompting fundamentals | Full text |
| Flow Academy lesson: Using your own images | Full text |
| Flow Academy lesson: Bringing things to life | Full text |
| Flow Academy lesson: Reusable references and characters | Full text |
| Flow Academy lesson: Working across shots | Full text |
| Flow Academy lesson: Working with your agent | Full text |
| Flow Academy lesson: Customizing Google Flow (tools) | Full text |
| Flow Academy workflow: Matt Slamowitz, "Wobbles one start frame at a time" | Full text |

Second pass, same day (Section 1): every remaining Academy lesson and workflow, and the Flow help centre, read in full.
The full list with character counts is in `Section 1 - Reading - complete and audited.md`.

Flow Academy is at https://flow.google.com/academy

## The finding that matters most (corrected after the full reading)

My first version of this said "Google says prompts should be short". That was only half right. The full reading shows:

| Job | What Google's material shows | Length |
|---|---|---|
| Exploring an idea | Four-word prompts are fine | Very short |
| A still you want to direct | Five parts: composition, subject, action, setting, style and light | 2 to 4 sentences |
| Animating an approved still | "Describe motion only. Pair one camera move with one action." | 1 to 2 sentences |
| Directing camera and light on a hard shot | Labelled sections: the shot, then Frame, Camera, Light and atmosphere (Mascot workflow) | A short paragraph per label |
| Editing an existing video, or movement with several steps | Long and explicit, with second-by-second timestamps. Google team tip quoted in the Cheeseburger workflow: be repetitive, state the obvious, spell out everything that stays the same | Up to 2,500 characters |

So the rule is not "short". It is: match the prompt to the job, one clear idea per sentence, most important thing first,
and do not crowd competing details into one prompt. Academy: start with the 4 to 5 choices that matter, generate a clean
base, refine one detail per pass.

What was wrong with the De Wet prompts was not only length. They described the product in words instead of using an
@ reference, they re-described the scene when animating a still, and they froze the camera.

## How Google says to keep a product identical

1. Upload a clean photo. Do: evenly lit, facing camera, plain background, one subject, high resolution. Do not: busy scene, tiny subject, text overlays.
2. Hover the tile, three dots, Rename. Give it a short name, for example `ring1`.
3. Mention it with @ in the prompt and say what must stay the same.

Google's product example: "@bottle resting on a sun-warmed travertine block ... 35mm editorial photography.
Keep the terracotta stopper, label, and lettering of @bottle exactly as shown."

- A "product card" is clean photos from 1 to 3 angles.
- Say what each image is for. "@img1 @img2 a man in a diner" is the bad example.
- Pitfall named by Google: if a product drifts, the reference usually hides part of it. Use a sharp front-facing reference on a plain background and add "keep everything else unchanged".

In the De Wet session the uploads were never renamed (the agent reported nine images with blank titles),
@ was never used, and each ring was described in Claude's own words instead.

## The five-part image prompt (Academy)

Composition, Subject, Action, Setting, Style and light. Use all five for precision, skip any you want Flow to choose.

Habits Google lists:
- Physical details beat abstract moods.
- Say what you want, not what you do not want ("an empty street at dawn").
- One clear idea per sentence.
- Spatial words: "a cup on the left, a fern in the background".
- Most important detail first.

From the Nano Banana 3 guide:
- End every edit with a keep clause.
- Target one element by position, image number or a drawn mark.
- Label references by role, and say what not to copy.
- Name every light source to stop phantom light.
- For "pasted onto the background": describe how the scene's light falls on the subject.
- Branch from one approved master in 1 to 2 steps. Upscale last.
- You can draw circles and arrows on an image and tell it what each mark means.
- High thinking for dense text, fine detail and aligned layers.

Useful phrases from the Wobbles workflow:
- "Recreate image 1 exactly but match the style, color grade, lighting, and atmosphere of image 2."
- "composite, do not copy and paste"
- Add camera, lens and film-stock words at the end of the first prompt.

## Three ways to start a video (Academy)

| Mode | Use it when |
|---|---|
| Text to video | Open exploration |
| Ingredients (references) | Combining separate things, such as a person holding a product, without building a first frame |
| Frames | You already have a still whose framing and light you love |

For Frames: hover the still, three dots, Animate. Then "Describe motion only. Pair one camera move with one action."
Do not re-describe the scene. If pacing is off, Reuse prompt and change the motion words, not the look.

- One action per clip. Four actions in one clip cause jumps and morphing.
- For longer clips use second markers: "At the 2-second mark ... at the 5-second mark ...".
- Camera words that work: static, locked off, fixed, push in, punch in, dolly zoom, pan, tilt, tracking, orbit, rack focus, "one continuous shot" or "oner".
- Sound is generated in the same pass. Give a Sound line. The Wobbles filmmaker ends every Omni prompt with "NO MUSIC" so the sound effects stay usable in the edit.

## Working across shots: this corrects what Claude told Dennis

Claude said a true single unbroken take is probably not possible on Pro. Google documents a tool built for it.

| Approach | What Google says |
|---|---|
| Extend | Open the clip in Scenebuilder, click + at the end of the clip, choose Extend, pick 3 to 10 seconds, describe only what happens next. It reads the existing clip so camera speed, subject motion and lighting carry across the join. Clips of 3 to 30 seconds can be extended. |
| Start + End frames | Bridges two stills. "No prior motion data", even if the start image was saved from an earlier clip. Good for a deliberate transition or landing on an exact final pose. |
| Ingredients with @ references | For cutting to a new angle or place while keeping the same product or person. |

The De Wet "one take" was built from seven Start + End clips. By Google's own description that method carries
no motion from one clip to the next. Extend is the method that does. It was never tried.

- DeepMind's guide says extension works in steps up to 40 seconds total (written for Omni 1.1).
- Extend accepts up to 3 image references, so a next ring could be brought in by reference. Untested.
- Three habits for shots that feel like one piece: match light and time, repeat the same key words, reuse the same @ references.
- Save frame: pause any video and save that frame as a new reference or start frame.
- Pitfall: if an extension drifts, keep motion simple, describe only what happens next, attach the @ reference.

## Briefing the agent (Academy)

Give it four things: Goal, Constraints, References (@ mentions), Checkpoints (where it must stop and show you).

- "Help me plan for..." is a valid start. Then "Okay, let's go".
- Ask for separate still images, one per shot, and "Stop and show me the stills before generating any video."
- Agent instructions: up to three active cards. Google's examples: "Always use 9:16 unless I ask otherwise." / "Keep a warm 35mm film-grain look ... never add text unless I ask." / "Show me still frames before generating any video."
- If a long chat drifts or repeats a mistake, start a New session.
- The agent can make up to 24 variations in one turn on a paid plan. Good for going wide on looks.

## Tools (Academy)

- Everyone can run Templates and Community tools. Building or remixing your own needs a paid plan, which Dennis has.
- Shot Explorer: pick an image and see the scene from new camera angles.
- Mockup: put a label or design into real-world settings.
- Google's own example of a custom tool is almost exactly our job: "Build a tool with an image picker for my product photo that creates 4 editorial scenes in 1:1. Controls: a set-design dropdown ... Always keep the product's shape, label, and colors unchanged."
- Use a tool when you have asked for the same setup three times.

## Other things worth knowing

- Omni can edit an existing clip from one sentence: "In this clip, change the jacket to metallic silver. Keep everything else the same." References can be attached to the edit.
- Omni accepts a storyboard image and follows the beats in order.
- Google says Omni renders on-screen text accurately and can animate it. Not yet tested by us on a real logo.
- Download options for video: 720p original, 1080p upscaled, 4K upscaled, 270p GIF.
- Filmmaker's rule: stop generating and build a rough cut early; only generate what the edit needs.

## Added from the rest of the reading

### The trade-off Google's own filmmakers state

- Starling workflow: simple, locked or gentle camera moves keep the picture you gave it. Big moves force the model to invent.
- Same workflow: to keep an original image truly intact, animate each moving element on its own against flat green, then composite the layers back onto the untouched original. If one element is wrong, regenerate only that one.
- Cheeseburger workflow: build a strong edited still in Nano Banana first; with that as the reference, motion respects the source.

For a real product this means a choice, and it is Dennis's to make per job:
1. Real photo pixels, kept exact: gentle camera only, moving elements (petals, light) generated separately and composited in an editor.
2. AI-redrawn product in a lit scene: big camera moves are possible, but the product must be checked against the real one.

### Locking a look across a campaign (Creating new aesthetics workflow)

- Two-part prompt: a short subject that changes, and a style section that stays word for word.
- Feed the best result back in as a reference. Change only the subject words.
- Generate wide, favourite only the ones that truly fit, leave out the near-misses, feed the winners back.
- Save the curated set as a style pack and reuse it with the same wording.
- "Don't tidy the recipe": copy the style text exactly. One changed word can shift the look.

### Camera and light direction (Mascot workflow)

- Lock every character, prop and location before generating any video.
- Storyboard stills at 2K. 1K lost detail, 4K looked too digital.
- Real focal lengths and apertures: "55mm lens at f/1.4", "24mm", "85mm".
- Light named by source and temperature: sodium-vapour street light, tungsten spill, rim light.
- For movement with several steps, write it as choreography, beat by beat.
- Omni outputs 1280 x 720.
- A restraint word ("emotionless") stops over-acting (Until We Meet Again).

### Editing video (Lucky Greyhound, Cheeseburger, help centre)

- Open with: "Edit this video. This is the same footage, not a new generation."
- Name each thing and what it becomes. Refer to references as "the first image", "the second image".
- "Everything else stays exactly as in the video: the framing, the camera movement, the speed and the timing."
- Anything not in the source needs a timestamp.
- Fix one detail by rerunning the ORIGINAL clip with only that detail rewritten. Never edit the output of an edit.
- Light words swing exposure. "At night" looked like flash; "at dusk, almost night, very low lit" worked.
- Up to 3 conversational turns on one edit. Up to 15 s selected on a paid plan.
- Google's own help example of an edit: "Add a text overlay that says 'Coming Soon'". So text added by edit is an intended use. Untested by us.
- Upscale everything together at the end so the piece stays uniform.

### Text in images (Creating new images lesson)

Quote the exact words. Keep it short. Describe the type ("bold condensed sans"). Say where it goes. Proofread the still before making video.

### Hard rules from the help centre

| Rule | Source page |
|---|---|
| Extend: Omni Flash 1.2, paid plans. Click the clip, Extend at the bottom, pick duration, describe how the action continues, up to 3 image references | Edit videos and build scenes |
| After Extend you cannot use insert, remove or camera edits on that clip. Do edits first, extend last | Edit videos and build scenes |
| Voice references work only in Video, Ingredients. Elsewhere they error | Create videos |
| Uploaded video: up to 60 s and 1 GB, trimmed to 30 s, edit a 10 s (free) or 15 s (paid) segment | Edit videos and build scenes |
| Changing or adding speech in an uploaded video is blocked everywhere | Where you can use Google Flow |
| Scenebuilder arranges, reorders, trims, previews and downloads a sequence | Edit videos and build scenes |
| Project setting "Return silent videos": all video generations are silent | Manage projects |
| Media made through a Tool uses credits; Flow shows a warning banner when a tool might | Create and manage Tools |
| Image Extract 30 calls a day, SVG Editor 15 a day on Pro | Create and edit images |
| Up to 5 object edits applied in one pass (first plus 4 more). Extract and Remove background run at once and are not batched | Create and edit images |
| Failed or blocked generations are refunded within one hour and do not count against image limits | Get started; Create and edit images |
| After many generations in a day the per-minute rate slows, especially on zero-credit models | Get started |
| Characters: 1 or 2 images, a name, optional voice and info | Manage projects |
| English prompts recommended | Where you can use Google Flow |
| The Create videos page still says the default model is Nano Banana Pro. That page is stale | Create videos |
