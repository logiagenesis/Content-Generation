# Section 1: reading Google's own material - complete and audited

Done 2026-12-24 in Dennis's Chrome. Every page below was loaded and its full text read by Claude.
"Characters" is the length of the page body as loaded, recorded as proof the whole page was pulled.

## What was read

| # | Page | Characters | Read |
|---|---|---|---|
| 1 | Nano Banana 3 prompting guide (Google Cloud, 9 Dec 2026) | whole article | Full |
| 2 | Gemini Omni prompt guide (Google DeepMind) | about 16,000 | Full |
| 3 | Academy lesson 1: Welcome | 3,003 | Full |
| 4 | Academy lesson 2: Quickstart, your first clip | 5,838 | Full |
| 5 | Academy lesson 3: Prompting fundamentals | about 4,300 | Full |
| 6 | Academy lesson 4: Creating new images | 4,363 | Full |
| 7 | Academy lesson 5: Using your own images | about 5,600 | Full |
| 8 | Academy lesson 6: Bringing things to life | about 8,700 | Full |
| 9 | Academy lesson 7: Reusable references and characters | about 8,700 | Full |
| 10 | Academy lesson 8: Working across shots | about 6,600 | Full |
| 11 | Academy lesson 9: Working with your agent | about 5,300 | Full |
| 12 | Academy lesson 10: Customizing Google Flow (tools) | about 6,600 | Full |
| 13 | Academy workflow: Nothin' Beats a Cheeseburger | 12,306 | Full |
| 14 | Academy workflow: Lucky Greyhound | 29,209 | Full, in two passes |
| 15 | Academy workflow: Wobbles | about 10,400 | Full |
| 16 | Academy workflow: Mascot | 12,338 | Full |
| 17 | Academy workflow: Until We Meet Again | 14,630 | Full |
| 18 | Academy workflow: Starling | 11,467 | Full |
| 19 | Academy workflow: Creating new aesthetics | 10,859 | Full |
| 20 | Help: Learn about Flow models and supported features | 3,185 plus plan tables | Full |
| 21 | Help: Manage your Google Flow credits | 5,434 | Full |
| 22 | Help: Create and edit images in Google Flow | 9,824 | Full |
| 23 | Help: Use the Google Flow Agent | 4,314 | Full |
| 24 | Help: Edit videos and build scenes | 4,504 | Full |
| 25 | Help: Create videos in Google Flow | 5,923 | Full |
| 26 | Help: Where you can use Google Flow | 4,320 | Full |
| 27 | Help: Create and manage Tools | 5,606 | Full |
| 28 | Help: Manage projects, assets and collections | 8,008 | Full |
| 29 | Help: Get started with Google Flow (FAQ) | 7,554 | Full |

All 10 Academy lessons. All 7 Academy workflows. 10 of the Flow help pages.

## Deliberately not read, and why

| Page | Why not |
|---|---|
| Help: avatar, data, keyboard shortcuts, download your data, report a problem, likeness policy | Not about making images or video |
| Help: nine Flow Music pages | Music is a separate product; not in this section's scope |
| Gemini app help pages | Belongs to Section 2, where the Gemini app is tested |
| The developer guide to Nano Banana 3 (API) | Dennis does not use the API |

## Audit

### 1. Did the reading contradict anything Claude had already written? Yes, four things. All corrected.

| What Claude had written | What the reading shows | Fixed in |
|---|---|---|
| "Google says prompts should be short" | Half right. Short for exploring and for animating a still. Long and explicit for editing video and for complex movement | What Google Teaches; rule 11 |
| "A single unbroken take is probably not possible on Pro" | Extend exists for exactly this, on paid plans | What Google Teaches; De Wet Diagnosis |
| "Text, logos and music must be added outside Flow" | Google's own help uses "Add a text overlay" as an edit example; Flow has Type Overlays and Stringout tools. Untested | Rule 23; Live Check |
| "Thinking level: minimal, medium, high" | Flow labels it Low, Medium, High | Live Check |

### 2. Does the reading agree with the live account? Checked point by point.

| Point | Help or Academy says | Live account shows | Match |
|---|---|---|---|
| Video models | Omni Flash 1.2, Veo 3.1 Lite | Omni 1.2 Flash, Veo 3.1 - Lite | Yes |
| Image models | Nano Banana 3, 2.1, 2 Lite | Same three | Yes |
| Images cost 0 credits | Yes | "Generating will use 0 credits" | Yes |
| 8 s at 720p costs 24 | 3 a second | Two outputs showed 48 | Yes |
| Image default is two outputs | "defaults to two images at a time (x2)" | Manual mode x2 | Yes |
| Agent settings | Confirm, image defaults, video defaults | Same three, plus Memory | Yes |
| Return silent videos | Project setting | Present, off | Yes |
| Pro monthly credits | 1,000 plus 50 a day | 702 remaining, resets 28 Dec | Consistent |
| Default model on "Create videos" page | Nano Banana Pro | Nano Banana 3 | No - help page is stale |
| Agent instructions | "up to three active cards" | Panel is labelled Memory with Add new | Wording differs; same feature |

### 3. Dennis's second audit document

Filed unedited as `01 Evidence\Google Video and Image Audit - supplied by Dennis 2026-12-24.md`.

Agrees with what Claude read first-hand: models and retirement dates, credit prices, daily image caps, edit before
extend, start-plus-end frames capped at 10 s, voices only in Ingredients, speech editing blocked, 3 edit turns,
refund within an hour, eight Nano Banana 3 tools, Storyboard Studio, the five named community tools, watermark toggle.

Not verified by Claude, treat as claims: complaints that Omni 1.2 rewrites prompts and over-blocks; "fall back to
Veo 3.1 Lite when Omni blocks"; everything about the API, Vertex AI and Batch pricing; the tax explanation for the
ZAR price; "6 subject reference images" for Omni; Flow Music credit figures.

Differs from Google's own material: it says to ban on-screen text from video and to drop conversational wording.
Google's help uses a text overlay as its edit example, and the Academy says plain casual language works.

One practical idea from it worth testing in Section 3: if Omni blocks or misreads a prompt, run the same prompt on Veo 3.1 Lite for 10 credits.

### 4. What Section 1 does not prove

Reading is not testing. Nothing here has been run. Sections 2 and 3 do that.
