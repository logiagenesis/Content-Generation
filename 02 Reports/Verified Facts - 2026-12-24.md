# Verified facts - Google Flow, Nano Banana 3, Omni (as read 24 Dec 2026)

Condensed from the deep research report delivered in the Claude chat on 2026-12-24. The full report with its
97 sources is in that chat. Google's help pages are undated and partly stale, so re-check before a big job.

## Your plan: Google AI Pro, South Africa

| Item | Fact | Source |
|---|---|---|
| Flow available in SA | Yes | https://support.google.com/flow/answer/16353544?hl=en |
| Video credits | 1,000 a month plus 50 a day. Neither rolls over | https://support.google.com/flow/answer/16526234?hl=en |
| Images | 0 credits, but capped per day: Nano Banana 3 150 at 1K, 75 at 2K | https://support.google.com/flow/answer/16729550?hl=en |
| Image Extract / SVG Editor | 30 / 15 calls a day | same |
| Image export | 2K maximum. 4K and 8K upscales are Ultra only | same |
| New 60-second agent (15 Dec) | NOT on Pro. Ultra early access, desktop only | https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-agent-preview/ |
| Agent you have | The "classic" agent: writes prompts, batches, routes models, asks before spending | https://support.google.com/flow/answer/17093911?hl=en |

## Models in Flow today

- Images: Nano Banana 3 (use this), Nano Banana 2.1, Nano Banana 2 Lite. Nano Banana Pro retired 22 Dec.
- Video: Omni Flash 1.2 and Veo 3.1 Lite. Veo 3.1 Fast and Quality retired 5 Dec.
- Source: https://support.google.com/flow/answer/16352836?hl=en
- "Google Vids" is a different product (a Workspace editor). Whisk and ImageFX closed 30 Apr 2026.

## Video cost and limits (Omni Flash 1.2 on Pro)

| Thing | Fact |
|---|---|
| Clip length | 3 to 15 seconds |
| 360p | 1 credit per second (2 per second for seconds 11 to 15) |
| 720p | 3 credits per second (6 per second for seconds 11 to 15) |
| Upscale to 1080p | 0 credits for clips of 1 to 10 s; 1 per second above 10 s |
| Extend | Adds 3 to 10 s per extend, up to 3 image references, same per-second price |
| Text-based edit of a clip | Up to 15 s selected, same per-second price. Not on extended clips |
| Aspect ratio | 16:9 or 9:16 only. Other ratios are for images |
| Veo 3.1 Lite | 10 credits per 4/6/8 s clip at 720p. Cannot edit or extend |
| Failed generation | Refunded |

Checks against the transcripts: 8 s at 720p = 24, 15 s at 720p = 60, 6 s extend = 18, 5 s at 360p = 5. All correct.

## What Google itself says about prompting

Source: https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana (8 Dec 2026)

- Sentences, not keyword lists: subject, action, setting, composition, style.
- For realism: camera, lens, light source, imperfect texture, short "Avoid:" list.
- Edits: one change, one target, then a keep clause.
- Label each reference image by its job and say what not to copy from it.
- Quote every visible word. Hex codes for colour. Standard font names.
- High thinking for text, fine detail and layers.
- Quality softens over long edit chains. Branch from one approved master, upscale last.

Video (from third-party guides that cite Google's Omni guide; Google's own page could not be opened):

- Cover subject, action, setting, camera, light and audio. If audio is not specified the model invents it.
- "Single continuous shot, no scene cuts" or Omni cuts on its own.
- One camera move per shot.
- When animating a still, describe movement, camera and sound only. Do not re-describe the product.
- Same image as first and last frame is how you make a loop. Different first and last frames make a transition.

## Corrected by the live check

The research report could not confirm Storyboard Studio, Character Arc, Pocket Studio, Mondo Sonico, Blueprint
Editor or Quick flows. All of them are in Dennis's account. See `Live Check of Flow - 2026-12-24.md`, which
overrides this file wherever they differ.

Still not confirmed anywhere: square video export, the Flow Music credit figures, the AI Studio "Open Demo Lab"
skills, the Higgsfield connection.
