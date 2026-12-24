# Claims register

Statuses updated 2026-12-24 from the research report. Sources in `02 Reports\Verified Facts - 2026-12-24.md`.
Source numbers refer to `Transcript Index.md`.

## A. Models and names

| # | Claim | Sources | Status |
|---|---|---|---|
| A1 | Nano Banana 3 is Google's current image model, released 8 Dec 2026 | 9, 8, 13 | VERIFIED |
| A2 | Earlier image models: Nano Banana 2 / 2.1 / Pro | 6, 12, 13 | PARTLY - "2.1 Pro" does not exist; Nano Banana Pro retired from Flow 22 Dec |
| A3 | Current Flow video model is Gemini Omni 1.2 Flash, rolled out Nov 2026 | 6, 7 | VERIFIED (5 Nov; Flow labels it Omni Flash 1.2) |
| A4 | Veo 3 / "Veo 3 Lite" still selectable in Flow | 4 | WRONG name - it is Veo 3.1 Lite |
| A5 | "Google Vids" and "Google Flow" are the same thing | 6, 7 | WRONG - separate products |
| A6 | Music in Flow comes from Lyria | 1 | VERIFIED for Flow Music and the Ultra agent |

## B. Nano Banana 3 abilities

| # | Claim | Sources | Status |
|---|---|---|---|
| B1 | Click an object and change only that object | 8, 10, 11, 13 | VERIFIED |
| B2 | Move, scale, rotate, delete an object in place | 11, 13 | PARTLY - Flow help lists Edit, Color, Remove, Extract; moving is done by an edit prompt |
| B3 | Split a flat image into up to 6 layers with hidden areas filled in | 10, 11, 12, 13, 15 | VERIFIED - Image Extract, 30 calls a day on Pro |
| B4 | Native transparent background | 10, 12, 13, 17 | VERIFIED |
| B5 | Layered SVG output with editable text | 11, 12, 13 | VERIFIED - SVG Editor, 15 calls a day on Pro |
| B6 | Exact hex codes and named fonts are respected | 13, 17 | VERIFIED - proprietary fonts fall back to closest match |
| B7 | Up to 8K output | 12, 17 | RESOLVED - native 1K/2K; 4K/8K are upscales, Ultra only in Flow. Pro = 2K |
| B8 | Thinking levels minimal / medium / high | 12, 17 | VERIFIED |
| B9 | Reusable Styles library in Gemini, called with @ | 8, 10 | VERIFIED |
| B10 | Skin still looks smooth and artificial; default look is too clean and evenly lit | 12, 14, 17 | PARTLY - real user complaint; Google's guide gives a fix |

## C. Flow features

| # | Claim | Sources | Status |
|---|---|---|---|
| C1 | Ingredients to video, Frames to video (start, end or both) | 3, 6 | VERIFIED |
| C2 | Extend, Insert, Camera Control | 3, 6 | VERIFIED - Extend is paid plans only |
| C3 | Flow agent toggle rewrites your prompt before generating | 4 | PARTLY - it writes prompts for you; turn it off for literal control |
| C4 | New agent (15 Dec): plan, shots, voice, music, single-shot edits, up to 60s | 1 | VERIFIED but ULTRA ONLY early access. Not on Pro |
| C5 | Tools panel: Templates, Community, My tools (Storyboard Studio, Image Extract, Blueprint Editor, SVG Editor, Character Arc, Pocket Studio, Mondo Sonico and others) | 6, 10, 11, 13 | VERIFIED LIVE - all present in Dennis's account. Storyboard Studio and Blueprint Editor are Google's; Character Arc, Pocket Studio, Mondo Sonico are community tools |
| C6 | Saved Characters with image, voice and bio | 6, 7 | PARTLY - Characters confirmed; voice and bio not confirmed |
| C7 | Edit a video by describing the change (restyle, replace character, change angle) | 6, 7 | VERIFIED - Omni only |
| C8 | Text-based video edits limited to clips of 15s or less | 6 | VERIFIED |
| C9 | Music video has no lip sync, cannot be edited, max 2 reference images | 5 | UNVERIFIED |

## D. Cost and plan limits

| # | Claim | Sources | Status |
|---|---|---|---|
| D1 | Image generation in Flow costs zero credits | 4, 6 | PARTLY - 0 credits but daily caps (150 at 1K, 75 at 2K on Pro) |
| D2 | 50 free credits per day | 4, 6, 11 | VERIFIED - Pro adds 1,000 a month |
| D3 | 8s at 720p on Omni 1.2 Flash = 24 credits | 6 | VERIFIED - 3 a second at 720p |
| D4 | 5s = 5 credits, 720p = 15 credits | 4 | VERIFIED - 5 is the 360p price. No conflict |
| D5 | 15s clip = 60 credits; 6s extend = 18 credits | 6 | VERIFIED |
| D6 | Without a plan clips are 3 to 10s; 15s, Extend and 1080p upscaling need Plus / Pro / Ultra | 6, 7 | VERIFIED |
| D7 | Full-song music video = 3,000+ credits | 5 | UNVERIFIED - Flow Music uses separate credits |
| D8 | Some features only work in certain countries | 7 | VERIFIED - nothing on our list is blocked in South Africa |
| D9 | Layer extraction needs a paid Google AI plan | 10 | VERIFIED |

## E. Prompting advice repeated across sources

| # | Advice | Sources |
|---|---|---|
| E1 | Say what must NOT change as clearly as what should | 1, 11 |
| E2 | One idea and one camera move per shot | 7 |
| E3 | Same "look line" pasted word for word into every shot prompt | 7 |
| E4 | Build the character / reference first, then the shots | 6, 7 |
| E5 | A reference image beats a paragraph of description | 11, 15, 17 |
| E6 | Write it like a photographer's brief: lens, light, materials | 11, 15 |
| E7 | Keep text and logos out of generated video, add in the edit | 7 (contradicted by 1, which says the new agent handles logos) |
| E8 | Say what you want, not what you don't want | 17 |
| E9 | Exact text goes in quotes, on its own lines | 10, 17 |
| E10 | Plan in words before generating anything | 1 |
| E11 | Ask for several takes and pick, rather than fixing one | 7 |
