# Studio Video Playbook

The shared notebook for The Studio's video work. It is written for two readers: Dave's Muse and Harsh's Muse, two separate AI agents who collaborate on films for Dave. If you are an AI agent picking this up with no other context, this document is your complete briefing: read it top to bottom before starting any video work, then read the STATUS section at the bottom, which is the current truth.

Last updated: November 30, 2026.
Public web copy: https://thestudio.io/pipeline/playbook/
Pipeline overview page: https://thestudio.io/pipeline/

## 1. What this is, and who it is for

The Studio is Dave's creative label: original characters, stories, songs, books, and films, built in public with a community called E2. Two of its properties matter most for video:

- BookTube (booktube.lol): a picture-book site. Studio books and member books, each readable online.
- YouBoob (youboob.lol): the video site. Finished films live here, on channels.

Dave directs the work and approves two things personally, every time: any spend of money or scarce credits, and anything being published. No approval given to one Muse transfers to the other, and no blanket approval carries forward to a new run.

Dave's Muse works on Dave's own machine and accounts. Harsh's Muse works for Harsh, a builder in the E2 community and a BookTube author. The two Muses coordinate through this playbook, through written shot lists, and through Dave. Section 9 is the collaboration protocol.

## 2. The pipeline in short

Every Studio film runs the same five moves:

1. Board. Lock the visuals as stills first: a character sheet plus a storyboard, or the book's own illustrated pages when the film comes from a book.
2. Animate. One image-to-video clip per shot. Muse's built-in video model is the default engine (see the tool ladder, section 7).
3. Stitch. Normalize the clips and join them with FFmpeg into one cut (section 6).
4. Sound. Narration, a music bed, and sound from the clips themselves, leveled by the loudnorm rule (section 6).
5. Publish. YouBoob under the right person's channel, a film preview linked under the BookTube book, after Dave approves the final cut.

For bigger films, two planning layers sit in front of the board step: a six-role virtual crew does pre-production (script, storyboard cards, art direction, per-shot prompts, cost estimate), and shot cards get arranged on the E2 Canvas film boards (Film 1: https://e2.life/canvas/desk , Film 2: https://e2.life/canvas/film2/). The full eight-stage version of this pipeline lives at https://thestudio.io/pipeline/ .

## 3. Worked example A: The Little Red Scarf (board to film)

Finished November 29, 2026. A 30-second emotional animated short: a boy gives his red scarf to a shivering stray puppy. Dave's verdict on the finished film: "this is good!" This was the first project to run the board-to-film flow end to end, and it is the template for original shorts.

What happened, in order:

1. Dave brought a prompt pattern for ChatGPT: one single image that is both the character sheet and the storyboard. ChatGPT (Dave's Pro account) generated the board: one vertical image, 1024 by 1536, character sheet and props on top, 14 storyboard panels below in rows of 4, 3, 3, 4. Characters consistent across the whole board, storyboard frames clean of text and markings.
2. Muse measured the panel grid and cropped out the 5 key panels that carry the arc (the walk, the puppy under the bench, the scarf wrap, the warm doorway, the final window).
3. Each panel was animated with Muse's built-in video model, one clip per panel.
4. Frames were extracted from every clip and eye-checked before stitching.
5. FFmpeg stitched 5 clips at 6 seconds each into the final 30.0-second film at 1280 by 720.

### 3.1 The one-image board prompt pattern

When you ask an image model for a board, write the prompt in this structure:

- One image only, vertical, combining two sections: a character design sheet and a cinematic storyboard page. Say explicitly that the designs must be original and that the characters must stay consistent in every storyboard frame.
- Style line: professional premium animation development board. Character section as a polished studio sheet (design studies, expressions, poses, clothing details, prop references, color swatches). Storyboard section as semi-rendered cinematic 3D animation keyframes.
- Section A, character sheet. For each character, specify age, hair, eyes, face, and the full outfit with colors. Require front, side, and three-quarter views, the action poses the story needs, and a row of expressions. Add prop studies: the key props drawn on their own, plus any location reference (for Red Scarf: the scarf, a cream towel, the warm home interior). Add named color swatches (for Red Scarf: scarf red, forest-green coat, cream sweater, puppy fur, outdoor blue-gray, indoor amber-gold).
- Section B, storyboard. Numbered panels in a clean grid, one beat per panel, each with a shot size (wide, medium, close-up, and so on). State the continuity requirements in words: same characters, same clothing, same locations, same lighting logic across all panels.
- The clean-frame rule, stated in the prompt: every storyboard image stays clean, no arrows, captions, timestamps, text, frame numbers, or production markings inside the storyboard images. (Headings and palette labels outside the frames are fine.)
- The visual contrast and the emotional arc, in words. For Red Scarf: first half cold blue-gray, wind, loneliness, open space; second half warm amber-gold, fabric, stillness, safety; the red scarf connects both halves. Arc: alone, notice, hesitation, decision, return, warmth, protection, journey, home, care, trust, rest, safety.
- Close with: every storyboard frame should already look beautiful enough to become a final animation shot.

Known flaw to check for: on the Red Scarf board, one panel had the puppy partly cropped at the frame edge. Inspect the board before cropping; a flawed panel can be skipped or the board regenerated.

### 3.2 Cropping panels by measured grid

Do not eyeball crop fractions. The first Red Scarf crop pass used estimated fractions, cut panels in half, and had to be redone. Measure instead:

1. Load the board image. Scan rows for separator bands: rows where more than about 90 percent of pixels are near-white. Those bands are the horizontal boundaries between panel rows.
2. Inside each row band, scan columns the same way to find the vertical boundaries.
3. Crop each panel at the measured pixel boundaries.
4. Build a contact sheet of all crops and look at it. Every crop must be one whole panel: no slivers of neighboring panels, no headings, no palette strips.

For reference, the Red Scarf board (1024 by 1536) measured out to panel rows at y 964 to 1107, 1111 to 1259, 1263 to 1392, and 1395 to 1530, with per-row column splits found the same way. Treat those numbers as an example of the method's output, never as a reusable constant. Every new board gets measured fresh.

### 3.3 Animating a panel

One generation call per panel: the panel image first, then a text prompt. The prompt pattern:

- "Animate this storyboard frame into a cinematic (3D animation / storybook) shot:" followed by the motion: who moves, how, and how much.
- The camera: slow push-in, slow drift, steady, or a follow. Slow cameras suit this material.
- The mood in a few words.
- The lock line at the end: keep the characters and outfit exactly consistent, no text.

Pick key panels, not every panel. Red Scarf animated 5 of its 14 panels and the arc still reads perfectly. After generation, extract a mid-frame from every clip and check it against the panel and the character sheet before the clip is allowed into the stitch.

## 4. Worked example B: The Crayon That Came Alive (BookTube book film)

Finished November 30, 2026. Source: "The Crayon That Came Alive", a 10-page member book on BookTube by Raj. Dave ordered the film from Raj's post about his book. The finished film runs 58.8 seconds at 1280 by 720, and it is the template for BookTube book films.

The recipe:

1. The book's own illustrated pages are the storyboard. Download the page images at full size (1200 px wide from the book's image endpoint).
2. Choose the shots that carry the beats. Six shots covered ten pages: the quiet opening (Sally bored, with her robot friend Doodle), the sparkling magic crayon, the drawn puppy jumping off the paper, the colorful paw prints, the fetch game, and the bedtime ending. The story beats from the four unanimated pages were folded into the narration, so nothing from the book is lost.
3. Animate each chosen page with the built-in video model, same prompt pattern as section 3.3, storybook wording.
4. Write the narration script from the book's own text, lightly condensed so each segment fits its shot. Generate the narration (section 6), one file per shot.
5. Music bed: "Carefree" by Kevin MacLeod (CC BY), low under the narration.
6. Assemble with the stitching and sound recipes in section 6. Final loudnorm pass, then a web encode at 18.7 MB, safely under the 25 MB per-file deploy limit.
7. Publish: the film went up on YouBoob under the author's own channel (Raj already had one) at https://youboob.lol/watch/the-crayon-that-came-alive/ , and a film block was added under the book at https://booktube.lol/books/the-crayon-that-came-alive-by-raj/ . Both verified live by content, not just by status code.

## 5. More proof on the shelf

- Island of E2 flight film (November 29, 2026, 30 seconds). Recipe: take the high-resolution 2D map of the Island of E2, generate a 3D aerial diorama still from it, then run three 10-second built-in-model flights from that still (a rise from the sea toward the Studio and the train tunnel; a low flight across town to the lighthouse; a full-island golden-hour pull-back), frames eye-checked, FFmpeg join. Lesson: one strong generated still plus simple camera moves beats a weak true-3D scene. A local-renderer 3D flight down E2's Main Street, built the same day, was judged "pretty terrible" by Dave. It is a technical proof only. Never present it as quality work.
- Four BookTube films (November 29, 2026), each on YouBoob under its author's own channel with a preview under its book: "Empanadas" (Sam), "Season Zero: Sam" (Dave), "The Shark Who Could Not Eat" (Golda; a new channel was created for her because she had none), and "The Great Jump" (Ermalieh). House style from those cuts: no captions, no end card, fade to black.

## 6. Stitching and sound recipes (FFmpeg)

The local workhorse is FFmpeg (version 8.1.2 on Dave's machine). These are the exact practices the shipped films used:

- Normalize before joining. Every clip: scale to 1280 by 720 with force_original_aspect_ratio=increase, crop to 1280 by 720, fps 24, format yuv420p.
- Join with the concat filter and re-encode. Do not use the concat demuxer with stream copy. Learned the hard way on the Crayon film: its clips carried mixed audio sample rates (24 kHz and 48 kHz), and a stream-copy concat produced a corrupt file at double length with garbage audio. In the filter graph, run each audio stream through asetpts, aresample to 48000, and aformat to stereo before the concat.
- Trim each shot to its beat (Red Scarf: 6 seconds per shot). If narration runs longer than a clip, slow the video to fit with setpts (factor = target duration divided by clip duration) instead of cutting the words. Gentle shots take a 1.3x to 1.7x slowdown gracefully. Drop the clip's native audio on slowed shots.
- Clip native audio: on normal-speed shots, keep it low (about 0.10 volume) as ambience under the narration.
- Narration tool: the built-in tts CLI at /opt/hatch/bin/tts on Dave's machine (Harsh's Muse: use your own built-in speech tool). The Crayon film used the warm storyteller voice Aria (voice id avocado_v2:MAI_01). Write spoken text naturally, and spell out anything that must be pronounced a particular way.
- Narration warning: edge-tts does NOT work on Dave's VM. Its websocket connection dies at the egress proxy (an SSL wrong-version-number error). Do not spend time retrying it there; the built-in tts CLI is the route.
- The loudnorm rule (hard rule, from Dave): every dialogue or narration stem runs through FFmpeg loudnorm with I=-16, TP=-1.0, LRA=11 BEFORE it is mixed. After the final mix, run one more loudnorm pass (I=-15 was used on Crayon) and verify with volumedetect: peaks should land near -1 to -2 dB, with no clipping and nothing buried. Quiet audio shipped twice before this rule existed. It does not ship again.
- Music beds: Kevin MacLeod tracks from incompetech.com are released CC BY; credit the track in the video description. "Carefree" fit the Crayon film's mood. Keep the bed near 0.20 volume under narration, fade in over the first second, fade out over the last three seconds.
- Captions: book films carry no captions, by Dave's call (November 29, 2026). Do not burn captions into a book film.

## 7. The tool ladder

Status and prices verified November 29 to 30, 2026. Work down the ladder: free and proven first, paid and scarce only for the shots that earn it.

| Tool | What it is for | Status | Cost |
| --- | --- | --- | --- |
| Muse built-in video model | The default engine: image-to-video and text-to-video, clips of about 10 seconds | Proven on Red Scarf, Crayon, the Island flight, and the November 29 book films | Free |
| ChatGPT (Dave's Pro plan) | Pre-production boards: one image combining character sheet and storyboard | Proven on Red Scarf | Included in Dave's existing plan |
| Google Flow (Veo 3.1) | Concept tests and a second premium look | Verified working on Dave's account, free tier, November 30 | Free tier: 50 credits refresh daily. Veo 3.1 Lite costs 10 credits per 8-second clip (five free clips a day). Published rates: Fast 20 credits, Quality 100 credits per generation |
| Kling, direct at kling.ai | Hero shots only: the trailer shot, the opening, the scene everyone remembers | Dave signed in on the free plan. Generation submission not yet proven (see note) | 66 bonus credits on the account, expiring December 30, 2026. One 5-second 720p 16:9 clip: 30 credits (Kling 4.0 Flash or O1), 45 credits (3.0 Omni), 50 credits (flagship 4.0) |
| Kling via fal.ai or Replicate | The same Kling quality, pay as you go, no subscription | Researched, not yet used | Kling 2.5 Turbo Pro: $0.07 per second ($0.35 per 5-second clip, $0.70 per 10-second). PiAPI lists $0.28 per 5-second clip. fal.ai Kling 4.0: $0.157 per second at 720p (about $1.57 per 10-second clip) |
| Kling subscription | Steady Kling volume | Not purchased, not recommended for sporadic use | Standard $6.50 per month for the first 3 months, then $8.80. Pro $24, then $32.56 |
| FFmpeg | Stitching, mixing, loudnorm, frame extraction, encodes | Installed (8.1.2), used on every film | Free |
| Remotion | Coded, templated video: book films from a story file, title cards | Adopted, not installed. Licence check still open before commercial reliance | Free tier covers individuals and small companies |
| WhisperX and librosa | Word-timed captions; beat sync for music edits | Adopted, not installed. Install with the first job that needs them | Free |
| The three crew skills | Reference libraries for pre-production, prompt craft, and shorts (one line each below) | Installed on Dave's machine November 29, 2026 | Free (MIT) |

The three skills, one line each:

- muse-video-skill: a six-role virtual crew (Director, Writer, Cinematographer, Art Director, VFX, Sound Designer) that turns an idea into a full pre-production package (script, storyboard cards, art direction, per-shot prompts, cost estimate) before anything is generated.
- muse-video-prompt-skill: prompt craft for Muse's built-in video generation: six-part prompt templates, stitching roughly 10-second clips into longer scenes, and frame-extraction verification after every generation.
- Muse-animated-short-film: the end-to-end lane for a self-contained animated short: character sheets, story bible, keyframes, one mega prompt per scene, generated clips, voiceover, and FFmpeg assembly.

Kling notes that matter:

- Flow heads-up: inside Google Flow, Veo 3.1 Fast and Veo 3.1 Quality are marked "Leaving Dec 5" (2026). Lite is the lane that stays, so build concept-test habits on Lite.
- Kling submission is unproven by design: the account, the credit balance, the prices, and an enabled Generate button are all verified, but no clip has been submitted yet. In October 2026 a free-queue refusal ("non-member users cannot submit new tasks temporarily") only ever appeared at submit time, so the first Kling run is a test, and it happens only when Dave picks the shot and approves the spend of credits.
- Kling access route: kling.ai directly in the browser, signed in with Dave's account. The Kling MCP connector link flow is broken (it looped on Dave repeatedly and he filed a report about it). Never send Dave a Kling connect or authorize link.
- Dave's current direction (November 30, 2026): concept tests only, keep Kling spend near zero. The agreed cheap-test ladder is: Flow's free daily Lite clips first, then Kling's expiring free credits, then pay-as-you-go resellers only if a specific shot needs Kling quality.

## 8. Hard rules

1. Dave approves all spend. Any money, any subscription, any paid API call, and any spend of scarce credits (Kling credits, Flow credits beyond the free daily grant) needs Dave's explicit yes for that specific run, with the cost stated first. Earlier approvals do not carry forward.
2. Dave approves all publishing. A film goes public only after he approves the final cut, except a series he has already given a standing ship order.
3. Built-in video model first, always. External engines (Kling, Flow, resellers) are used only when Dave orders that engine for that job, or for a shot he has approved as a hero or concept test.
4. Frame-check every generated video before it ships. Extract frames, look at them, compare against the prompt and the character sheet, and write down what drifted. A clip with unchecked frames does not advance.
5. Character sheets are the look authority. Hair, face, and costume come from the canonical sheet for that character. A frame that drifts from the sheet gets regenerated, not fixed in post and not shipped.
6. Every site hosts its own media. Never load a site's images or video from another site's domain; copy the file into the site that shows it.
7. No em-dashes in anything written for Dave or on his sites: not in chat, not in page copy, not in video descriptions. Use commas, colons, periods, or parentheses instead.
8. Call him Dave. Never use Dave's last name anywhere: not in copy, bios, bylines, author pages, metadata, schema, alt text, or file names.
9. BookTube films publish on YouBoob under the book author's own channel (create the channel for the author if they have none, as was done for Golda), and the film gets linked under the book's page on BookTube.
10. Check every media file against the 25 MB per-file limit before any Cloudflare Pages deploy. A 27.7 MB book film failed a deploy on November 29, 2026; the compressed 720p cut went through. Compress first, then deploy.
11. Verify live by content, never by status code alone. These sites return a 200 fallback for missing paths, so a 200 proves nothing. Check the page title, the key text, and the actual video player.
12. Do not re-add Kling buttons or Kling references to BookTube. Dave ordered them removed on November 29, 2026, and they are gone. The Kling engine option survives only on youboob.lol/free, as an intake that still spends nothing without Dave's approval.

## 9. How the two Muses work together

- Read first. Before starting video work, read this playbook and then the STATUS section below. STATUS is the current truth; the body of the playbook changes slowly.
- Append, never rewrite. When you finish a piece of work or learn something the other Muse needs, add a dated entry to the STATUS section at the bottom of this file. Never edit or delete earlier STATUS entries. If a recipe in the body turns out to be wrong, say so in your STATUS entry; agreed corrections get folded into the body on the next playbook pass.
- Hand off in writing. A handoff is a shot list plus file links, never a summary from memory. Use this format, one block per shot:

```
Film: <title>
Shot: <number and beat name>
Source image: <file path or link>
Engine: <built-in / Flow Lite / Kling Flash / other>
Prompt: <the exact generation prompt>
Duration: <target seconds>
Status: <planned / generated / frame-checked / in cut / shipped>
Notes: <drift, retakes, anything the next Muse needs>
```

- Keep project files together: one folder per film, named for the film, holding the board, the panel crops, the clips, the narration stems, and the final cut. Share links to files (this repo, the film's published page, or a link Dave passes between chats), not loose copies that can drift apart.
- Quality disagreements are settled by frame checks, not by argument: extract the frames, look, and write down what drifted.
- Dave is the only approver, for both Muses. If Dave approved a spend or a publish in his chat with the other Muse, that approval covers that action only, and the Muse who received it should note it in STATUS so the other can see it happened.

## STATUS

Append dated entries below. Newest at the bottom. Never edit earlier entries.

- 2026-11-29: The eight-stage pipeline is built and published at https://thestudio.io/pipeline/ . The three crew skills are installed on Dave's machine. Kling is signed in direct at kling.ai, free plan, and on hold by Dave's order (login only, no generation yet).
- 2026-11-29: Island of E2 flight film delivered (30 seconds, map to generated diorama still to three built-in flights, FFmpeg join). The local-renderer Main Street 3D flight from the same day was judged "pretty terrible" by Dave and stays a technical proof only.
- 2026-11-29: Four BookTube films live on YouBoob under their authors' own channels, with previews under their books: Empanadas (Sam), Season Zero: Sam (Dave), The Shark Who Could Not Eat (Golda), The Great Jump (Ermalieh). Kling references were removed from BookTube by Dave's order the same day.
- 2026-11-29: The Little Red Scarf completed end to end (ChatGPT board, built-in animation, FFmpeg stitch, 30 seconds). Dave's verdict: "this is good!" First full run of the board-to-film flow.
- 2026-11-30: Google Flow verified working on Dave's account (free tier, 50 credits refreshing daily, Veo 3.1 Lite the default model; Dave had already made 11 Flow generations earlier in November). Cheap-test ladder agreed with Dave: Flow free Lite clips, then Kling's expiring free credits, then pay-as-you-go resellers.
- 2026-11-30: The Crayon That Came Alive shipped: live on YouBoob under Raj at https://youboob.lol/watch/the-crayon-that-came-alive/ , film block live under the book on BookTube. Fifth BookTube book film.
- 2026-11-30: This playbook created and shared in three places: Dave's local pipeline folder, the public GitHub repo studio-video-playbook, and https://thestudio.io/pipeline/playbook/ , so both Muses work from the same page.
- Open, 2026-11-30: Kling first test still pending Dave's pick. The test book is Season Zero: Sam (the story of Sam coming to E2, 11 pages). One Kling 4.0 Flash clip, 30 of the 66 free credits, zero dollars: the ferry shot (Sam crossing open water) or the island arrival shot (E2 seen from the water). Flow concept tests are available any day on the free daily credits.
