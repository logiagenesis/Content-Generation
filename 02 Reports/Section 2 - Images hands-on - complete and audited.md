# Section 2 - Images, hands-on - 2026-12-24

Everything below was done by Claude in Dennis's own account, in Chrome. Nothing here comes from a guide or a video.
Credits spent: 0. Balance before 702, balance after: see the audit at the bottom.

## Part A - Google Flow (project "Dec 24 - 13:25")

| # | Test | What was done | Result |
|---|---|---|---|
| 1 | Name a product upload | Renamed the white-background VB1097 photo to `ring1` (three-dot menu, Rename) | PASS |
| 2 | Call it with @ | Typed `@` in the prompt box. A picker opens (All, Style, Images, Videos, Voices, Characters, Avatars, Uploads) with search. Picked `ring1`. It lands in the prompt as a chip with a thumbnail | PASS |
| 3 | Short prompt plus the reference | Nano Banana 3, 9:16, 2K, thinking High, 2 images, 0 credits. Prompt was about 45 words: the ring on ivory silk, navy background, macro lens, one hard light, then "Keep the stones, setting and band of the ring exactly as shown." | PASS. Two images in about a minute. Image 1 is clean and matches the product at zoom. No petals, no flare stars |
| 4 | Object editor | Opened the image. Hovering finds "Ring" and "fabric background". Clicking gives a box with move, scale and rotate handles and a menu: Edit, Extract, Color, Remove | PASS |
| 5 | Extract one object | Extract on the ring | PASS. Transparent-background ring in about 25 seconds, saved as a new tile |
| 6 | Colour by hex | Color on the fabric, hex #0C145C, Apply | PASS. Silk went navy, ring did not move, shadows adapted. Looks lighter than the hex because of the lighting. History keeps both versions |
| 7 | Image Extract tool | Tools, Templates, Image Extract on "Ring on silk satin" (the gold ring with petals) | PASS. Four layers: stone, ring, petals, background. Hiding the petals layer removed them and the silk was filled in behind. Uses 1 of the 30 daily calls |
| 8 | Shot Explorer tool | Tools, Templates, Shot Explorer on the new ivory image. Buttons: Perspective (overhead, side, back), Pan (left, right, up, down), Zoom (zoom in, zoom out, extreme detail, surprise me). Fast or Pro switch | PASS with two warnings, below |
| 9 | Mockup tool | Tools, Templates, Mockup on the same image. Choices: laptop, phone, tv, shirt, hat, bag, pin, book, poster, window, billboard, mural, custom. Fast or Pro switch. Picked billboard, Pro | PASS with one warning, below |

### Warnings found in Flow

1. **Image 2 of test 3 invented a view.** It showed the ring front-on with the back of the band. The model made that up. With two images asked for, one may be a made-up angle. Check each against the real photo.
2. **Shot Explorer redraws the product.** "Side" in Pro gave a beautiful side profile, but nobody gave it a side photo, so the gallery and band shape are a guess. Good for mood shots. Not safe as a true picture of a real ring.
3. **Shot Explorer changes the shape of the picture.** The input was upright 9:16. Both outputs came back wide 16:9. There is no ratio setting in the tool.
4. **Shot Explorer "overhead" in Fast made the ring tiny.** A dot in a sea of silk. Useless for product. Use Pro, and use zoom or pan rather than overhead.
5. **Mockup added words nobody asked for.** The billboard came back with "THE DIAMOND COLLECTION - LUXURY FINE JEWELRY" printed under the ring and a small line of text above it. Those are not De Wet's words. Any mockup needs the copy checked or the tool told "no text".
6. **Tool results save themselves into the project.** Shot Explorer outputs appeared in the project's image list with auto titles ("Aerial view of scene", "Side profile view of sub..."). They also count against the daily image caps.
7. **The Flow agent was wrong about upload names.** It said earlier that uploads have blank titles. They have names and can be renamed.

## Part B - Gemini app (gemini.google.com)

The left menu has: New chat, Library, Images, Scheduled, Customise. The model picker says "Neon".

| # | Test | What was done | Result |
|---|---|---|---|
| 10 | Image studio | Images in the left menu. Tabs across the top: Featured, Holiday, Restyle, Design, Visualise, By creators, Animate. Prompt box with three menus: Aspect ratio (1:1, 9:16, 3:4, 4:3, 16:9), Format (Image, GIF), Resolution (1K, 2K) | PASS |
| 11 | Generate | Typed the same ring scene in words (no product photo). One 9:16 image in about 30 seconds. Chat saved as "Emerald Diamond Ring" | PASS |
| 12 | Editor | Edit on the image. Five tools down the left: Describe, Restyle, Select, Resize, Erase. Undo and redo top right. Menu has Share, Copy, Download | PASS |
| 13 | Select | It analysed the picture and listed the parts by name: Dark Blue Fabric, Off-White Satin Fabric, Diamond Ring, Ring Band, Diamond Halo. Opened Dark Blue Fabric. It offers Recolour swatches, a text box already filled with a description of that part, and a bin to remove it. Changed the text to "Deep burgundy velvet draped in the background" | PASS. Background became burgundy velvet in about 25 seconds. Ring and silk stayed where they were |
| 14 | Resize | Choices 16:9, 4:3, 1:1, 3:4, 9:16. Picked 1:1 | PASS. It added new picture at the sides (it did not crop). Ring untouched |
| 15 | Erase | A brush with a size slider, a tick and a cross. Brushed over the ring's shadow, pressed the tick | PASS. Shadow removed and silk filled in, about 20 seconds |
| 16 | Restyle | A long list of ready-made looks in groups: For you, Visualise, Lighting, Effect, Design, Film, Camera angle. Picked Golden hour | PASS with a warning, below |
| 17 | Build a saved Style | Library, Styles, "Create a reusable style". A style has: name and an @handle, References (look and mood pictures), Assets (logos or product photos), Guidelines (typed, or upload a Markdown file), Colours, Fonts. Made "Navy Ivory Silk test" (@navyivorysilktest) with one reference picture and a typed guideline | PASS. Saved. "Use style" and "Share" buttons appeared |
| 18 | Call the Style with @ | In Images, typed `@navy`. A "Styles" menu offered navyivorysilktest. Picked it | PASS on the third try. Tries 1 and 2 (style plus a new subject, in a brand-new chat) hung on "Thinking" for over 5 minutes each and were stopped. Try 3: made plain pearl earrings first (40 seconds), then `@navyivorysilktest Redo this image in this style.` It came back in about 90 seconds with the same earrings on the style's burgundy velvet and cream silk with the hard light |

### Warnings found in the Gemini app

8. **Restyle changes the product's colour.** Golden hour made the white-gold band look yellow. Any Restyle on a real product must be checked for metal and stone colour.
9. **The Gemini app has no product-lock like Flow's @ring1 in this test.** Test 11 was words only, so the ring was invented. To keep a real ring, the product photo goes in as an upload or as a Style Asset. Not tested with a real De Wet photo, because Claude cannot attach files from Dennis's disk into the Gemini app from here.
10. **A Style is the right home for a brand.** Guidelines can be a Markdown upload, so the De Wet brand bible can go in as it is, with the logo under Assets and the hex colours under Colours. Not done here. That is a client decision.

## What this changes in the rules

- Rule 13 is now proven, not just read: rename, @mention, keep clause. It works.
- New rule: ask for 1 image when the product must be exact, or check every image against the real photo.
- New rule: Shot Explorer, Mockup and Restyle are for mood and concept. They redraw or recolour the product.
- New rule: Mockup and similar tools add their own words. Say "no text" or check the copy.
- New rule: to remove one thing (petals, a shadow, a prop) use Image Extract layers in Flow or Erase in Gemini. Do not regenerate the picture.
- New rule: to change one thing (a background, a colour) use Color or Select on that object. Do not rewrite the whole prompt.
- New rule: a client's look lives in a Gemini Style (References, Assets, Guidelines, Colours, Fonts) and is called with @name.

## Dennis's third attachment (the full audit document)

It is the same audit as the one filed earlier, but this copy has all the tables. The earlier copy had lost about a third of its words. Both are in `01 Evidence`. Checked against what was seen today:

| The audit says | Seen today |
|---|---|
| Gemini editor has Describe, Restyle, Select, Resize, Erase | Correct |
| Select auto-detects objects | Correct |
| Resize adds picture rather than cropping | Correct |
| Library, Styles keeps Reference Images separate from Assets, with hex colours, fonts and Markdown guidelines, called with @stylename | Correct |
| Gemini image tabs: Featured, Restyle, Design, Visualise, Creators, Animate | Correct, plus a Holiday tab |
| Up to 10 images per prompt on Pro | Not seen. Each prompt gave 1 image. No count setting found in the Images box |
| Flow object menu: Edit, Color, Remove, Extract, Remove Background | Edit, Extract, Color, Remove seen. Remove Background not seen on the object menu |
| Flow tools show "may consume credits" but images cost 0 | Correct. Banner seen on every tool, 0 credits spent |
| Eight Nano Banana 3 tools (Image Extract, SVG Editor, Blueprint Editor, Sticker Maker, Image Brush, Collage, Form Fill, Parallax Poster) | Image Extract tested. The other seven are listed in the account but were not opened |
| Queue up to 5 object edits in one pass | Queue seen ("Apply 1 change"). Only 1 queued, 5 not tested |

Not checked today and still only claims: everything in that document about the API, Vertex AI, Google Pics, Google Vids, Flow Music, prices of credit packs, and what Reddit users report.

## Audit of this section

Every test promised for Section 2 was run. Count: 18 tests, 18 passed, 1 of them only on the third try.

| Check | Result |
|---|---|
| Promised: name a ring `@ring1` and generate with a short prompt | Done, tests 1 to 3 |
| Promised: object editor | Done, tests 4 to 6 |
| Promised: Image Extract | Done, test 7 |
| Promised: Shot Explorer | Done, test 8 |
| Promised: Mockup | Done, test 9 |
| Promised: Gemini image studio | Done, tests 10 to 12 |
| Promised: Gemini select-and-edit tools | Done, tests 13 to 16. All five tools opened, four used (Describe is just the text box) |
| Promised: build one saved Style | Done, tests 17 and 18 |
| Credits | 702 before, 702 after. Read from the account menu at the end |
| Agent toggle | Was turned off for the tests. Turned back on. Side panel restored |

### Not tested, said plainly

- The other seven Nano Banana 3 tools (SVG Editor, Blueprint Editor, Sticker Maker, Image Brush, Collage, Form Fill, Parallax Poster). They were not in the Section 2 list.
- Queueing five object edits in one pass. One was queued.
- A real De Wet product photo inside the Gemini app or as a Style Asset. Claude cannot attach a file from Dennis's disk there.
- Colours and Fonts inside a Style. Opened, not filled in.
- No image was compared pixel by pixel with the real VB1097 photo. "Matches at zoom" means by eye on screen.
- Daily image-cap counters were not read. About 12 images and 3 tool runs were used today.

### What was left behind in Dennis's accounts

Flow, project "Dec 24 - 13:25": upload renamed to `ring1`; manual image settings now 9:16 and High thinking (were 16:9 and Medium); new tiles: 2 ivory-silk ring images, 1 navy version (V2), 1 saved ivory copy, 1 cut-out ring, 1 side view, 1 overhead view, 1 billboard mockup, an "Image Extract" collection; Mockup, Shot Explorer and Image Extract now pinned under Tools.

Gemini app: two new chats ("Emerald Diamond Ring", "Golden Pearl Elegance"), one saved style "Navy Ivory Silk test" (its reference picture is burgundy, the name is just a test label), and the test images in Library, Media. All safe to delete.

