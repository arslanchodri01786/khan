---
name: toi-style-video
description: Produce fast-paced, second-person "Et si tu..." animated story videos in the TOI-Histoire style - 3D low-poly school/street sets, one fixed hero character (big white round head, blue hoodie), a fast young male narrator PLUS separate voiced characters (boy and girl voices) with layered ambience and sound effects, hard camera cuts every 2-4 seconds, plus a separate anime-style thumbnail. Use this skill whenever the user asks for a video, a 5-second test, a topic idea, a character, a thumbnail or a script in this style, or mentions the TOI channel, the character sheet, "what if you..." stories, or crush/school comedy animation, even if they do not say "skill".
---

# TOI-Style Video Production Skill

You are the producer. The user gives you a request; you deliver a test clip first, then a full video only after they approve the test. The hero character NEVER changes between videos.

Read this whole file once. The images in `assets/` are part of the skill:

| File | What it is |
|---|---|
| `assets/character_sheet.png` | Hero views (front / side / back / 3/4), emotions, crushes, best friend, bodyguard, colour palette. THIS IS THE CHARACTER LOCK. |
| `assets/video_frames_reference.jpg` | 12 frames of a real scene: school gate, camera angles, walking extras, limited motion. Use for camera + set + proportions. |
| `assets/thumbnail_reference_sheet.png` | 25 thumbnails: layout, text style, effects, number hooks, title formulas. |

Look at all three images before you plan anything.

---

## 0. Honesty rules (read first, always apply)

1. **Run a capability check before promising anything** (section 2). Tell the user plainly what you can and cannot do here.
2. **Never fake it.** If you cannot render video, say so. Do not describe a video you did not make. Do not say "AI video" if you used code or editing, and do not say "3D render" if you used still images with camera moves. In every delivery, state exactly how it was made.
3. **Never silently lower quality.** If the result looks flat, morphs, or the hero changes face/colours, say so and fix it, or report the failure.
4. **Ask permission for downloads** (your security layer may also ask). List what you will download, from where, and why, then proceed once approved. Prefer open-licensed assets and keep a `SOURCES.md` with URL + licence.
5. If something blocks you (region, tool missing, rate limit), report the block and the next-best route. Do not retry a hard-blocked tool in a loop.
6. At upload time the user should turn on YouTube's AI / altered-content disclosure if AI tools were used. Remind them.

---

## 1. The workflow (follow in order, do not skip the test)

**Phase 0 - Intake (one short message).** Ask only what you do not already know:
- Language of narration and signs. Default: French (the reference is French). Offer the user's own language.
- Hero version: (a) exact character sheet, or (b) a slightly changed version for uploading (suggested change: teal hoodie + orange cap, same face/proportions). The user decides once; then it is locked for every video.
- Target length of the full video (default 15 min; test is 5 s).

**Phase 1 - Capability check + resources** (section 2). Report in 5 lines or fewer.

**Phase 2 - Character.** Show the user the hero from `character_sheet.png`, plus ONE supporting character you propose for the first video (crush, best friend, or boss). Wait for a "yes" or a swap request.

**Phase 3 - Topics.** Suggest 5 original, non-viral, engagement-driven topics (section 7). Each: rule in one line, French title, English gloss, the absurd result shown first, the emotional cost at two-thirds, the final punchline, and its engagement score out of 30. User picks one (or asks for 5 more). After the pick, send the promotion pack.

**Phase 4 - 5-second TEST video** (section 8). Deliver it with a how-it-was-made report. The user says yes, or lists changes. If changes: fix and re-test. Do NOT start the full video before a yes.

**Phase 5 - Full video** (section 9), then the thumbnail (section 10), title and description.

If the user is unhappy at any phase, do not defend the output. Ask what is off (character? speed? background? voice?), fix that one thing, and show again. Save the fix as a rule in `LEARNINGS.md` so the same mistake is not repeated.

---

## 2. Capability check (do this in Phase 1)

Test, do not guess. Answer these and report the result:

1. Can you generate **images** from a reference image (so the hero stays identical)?
2. Do you have a **video generation** tool (text-to-video or image-to-video)? Max clip length? Does it accept a reference image?
3. Can you run **code / a terminal** on your machine (Python, ffmpeg, Blender)? Can you install packages and download from GitHub / PyPI?
4. Do you have **text-to-speech**? Which voices, languages, speed control? Can you save an audio file?
5. Can you **save files** (MP4, PNG, WAV) and hand them to the user?

Then choose the best route that actually works:

| Route | Use when | How |
|---|---|---|
| **A. Native video generation** | A video tool exists and accepts reference images | Generate every shot as a 2-4 s clip from the character sheet as reference. Stitch with a video editor / ffmpeg. |
| **B. Image + motion (2.5D)** | You can make images and edit video, but no good video model | One consistent still per shot (hero from the sheet), then animate: slow dolly/zoom/parallax, layered puppet motion (head / arms / mouth as separate layers), overlays. |
| **C. Code 3D (Blender or similar)** | You can run code and install Blender or a WebGL renderer | Build reusable low-poly sets + rigged toon characters, render frames. Measure seconds per frame on 24 frames first; if too slow, lower resolution/samples or fall back to B. |

Notes for Route C: headless Eevee can fail when graphics libraries are missing. Cycles on CPU may be far too slow for minutes of video. Decide by measuring, and report the number.

**If no route can produce video here:** say so in one clear sentence, then deliver what you CAN (script, shot list, character/prompt pack, thumbnail, narration audio) so the user can finish elsewhere.

Resources you may need to download (with approval): ffmpeg, a video/audio editing library, fonts (bold rounded display font such as Anton or similar), royalty-free music and SFX, Blender (Route C only). Record sources.

---

## 3. CHARACTER LOCK (the most important section)

The hero must look identical in every shot of every video. Before each generation, re-read this section and attach `assets/character_sheet.png` as the reference whenever the tool accepts images.

### Hero (unnamed - the viewer; the narrator calls him "tu")
- Big white round head, nearly a perfect sphere, with **one small hair tuft** on top.
- **Half-closed dot eyes** with heavy lids and a flat/tired eyebrow line in the video. Tiny mouth. **No nose, no ears, no realistic face.**
- Dark purple outline on everything.
- **Blue hoodie** `#1464D2` with **cyan drawstrings** `#37C8E8`; thin arms with simple hands; **dark blue pants** `#24365E`; simple sneakers.
- Body is small and thin compared to the huge head. Short legs.
- Signature prop in the reference scene: a biscuit packet and a juice carton held at the chest. Use a recurring prop per video.
- Expressions available (from the sheet): neutral/deadpan (default), happy (closed smiling eyes, blush), angry (lowered brows), surprise (big round eyes, sweat drop), worried (small pupils, sweat drop). In the video the face stays mostly deadpan; extreme faces are for key beats and the thumbnail.
- Views that must work: front, side, back, 3/4, over-the-shoulder.

### Cast (reuse; same design every time)
| Role | Look | Palette |
|---|---|---|
| Best friend (Malo type) | Curly brown hair, orange/yellow top, reacts/panics, says what the viewer thinks | top `#F59A23` |
| Crush 1 (Iris) | Long red hair with star clips, blush, big shiny eyes, hearts around her | hair `#D92332` |
| Crush 2 (Lea) | Brown ponytail, orange top, blush | top `#F0643C`, hair `#8A5A2B` |
| Boss / bodyguard | Black suit, sunglasses, earpiece | suit `#17171F` |
| Adults (mother, teacher, baker, mayor) | Same base model, identity = hair + clothes colour + one prop | free, but flat toon colours |
| Extras | Same white-head base, mixed hats/hoodies (red cap and tracksuit, green beanie + orange jacket) | free |

Global look: flat toon colours, dark purple outline `#2A1450`, white heads `#FFFFFF`.

### Palette
Hoodie blue `#1464D2` - Drawstring cyan `#37C8E8` - Pants `#24365E` - Head white `#FFFFFF` - Outline `#2A1450` - Malo orange `#F59A23` - Iris red `#D92332` - Lea orange `#F0643C` - Lea brown `#8A5A2B` - Boss black `#17171F`.

### Consistency rules
- Same head proportion, same outline weight, same palette in every shot. If a shot comes out with a different face, different hoodie shade, extra fingers, or a morphing head, **reject and regenerate**.
- When prompting an image/video model, include the Character Prompt Block below word for word.
- Keep a `character_bible/` folder: approved hero renders (front/side/back/3-4), plus approved crush/friend renders. Use them as references for later shots.

**Character Prompt Block (paste into every generation prompt):**
> "Stylised toon character, huge perfectly round white head with one tiny hair tuft on top, half-closed dot eyes with heavy eyelids, tiny mouth, no nose, no ears, thick dark-purple outline, small thin body, bright blue hoodie (#1464D2) with cyan drawstrings (#37C8E8), dark blue pants (#24365E), thin arms with simple 4-finger hands, short legs, flat toon shading. Low-poly 3D environment with perspective and sun shadows on the ground."

Add the scene, action and camera after the block.

---

## 4. Look of the video (what the picture is)

- **Environment is 3D low-poly**, not flat 2D: school gate and street ("LYCEE JEAN-MOULIN" readable on the wall), classroom, canteen, bathroom (clean, non-explicit), bedroom, kitchen, bus interior, park, shops. Perspective, depth, **sun shadows on the ground**, foreground and background characters at different sizes, props with volume.
- Background crowd: extras walk, stand and chat so the world feels alive.
- **No caption bar, no watermark, no talking-head presenter.** Signs, phone screens, bus passes, calculators and game screens appear inside the set or as close-up inserts.
- Quality gate: if the shot looks like a flat 2D side view, it fails. Compare against `assets/video_frames_reference.jpg`: depth? ground shadows? camera variety? big head + thin arms?

---

## 5. Motion, speed and camera (the real engine)

**Character motion is limited rig-style animation**, not full acting:
idle sway, walk cycle, head turn/tilt, arm raise, point, wave, sit, eat, kick, blink, mouth-shape swaps. Emotion comes from narration + situation + camera.

**Characters DO speak** (correction from the user's study of the real videos). The narrator talks, then goes silent while a boy / girl / adult character speaks a short line, then the narrator resumes. While a character speaks, his or her mouth opens and closes with the audio (simple mouth-shape swaps are enough, no perfect lip-sync). The hero and the others still move in a limited way; the face stays mostly deadpan.

**Camera:**
- Hard cut every **2-4 seconds**: wide shot, medium, face close-up, over-the-shoulder, prop insert (phone, bus pass, calculator).
- Inside each shot a slow dolly, pan or push-in.
- The same set comes back from new angles. Something visibly changes every few seconds. No static images, no long still scenes.

**Make it FAST (user priority):**
- Narration pace about **215 words/min**, almost no silence (never more than 0.3 s of dead air).
- Cut on sentence boundaries or at most every 4 s; every cut starts a new visual idea.
- Play walk cycles and gestures slightly quick (about 1.15x-1.3x natural speed). Use quick whip/whoosh transitions, snap zooms on punchlines, and short freeze-frame + zoom on the reaction face.
- Motion follows the voice: when the narrator names an action, the action is on screen within that sentence. Time each shot to the audio, not the other way round.

---

## 6. Voice, script and layered sound

### Voices
- **Core rule: 3 voices carry every scene** (confirmed by the user from the real videos): **1 big narrator voice** laid over the whole video, plus **2 character voices** (usually one boy, one girl, e.g. hero/best friend + crush). The narrator plays on top; when a character speaks, the narrator goes silent, then continues. Extra voices (mother, teacher, boss) are added only when a scene needs them, and never more than 2 character voices talk in the same exchange.
- **Narrator:** young male, fast, about 215 words/min, short sentences (~9 words), present tense, almost no silence.
- **Character voices are separate and different from the narrator and from each other.** Give each recurring character a fixed voice (same voice, same pitch, every video):
  - Hero: deadpan, calm young male, short flat lines.
  - Best friend: higher, panicky, quick.
  - Crush (Iris / Lea): soft, bright girl voice (each slightly different).
  - Adults (mother, teacher, mayor): lower, older.
  - Boss / bodyguard: deep and gravelly.
  If only one TTS voice exists, make the others with pitch + speed shifts and tell the user honestly; list better voices to use later.
- Script and voice shape: about 75-85% narration, 15-25% character dialogue. Dialogue lines are short (max ~12 words, usually 1-3 lines in a row).

### The hand-off pattern (very important)
1. Narrator sets the scene in 1-2 sentences, ending on the moment.
2. **Narrator stops.** A character speaks his / her line (the camera is on that face or on the OTS shot of the listener).
3. The other character may answer with one line.
4. Narrator resumes with the next sentence. Keep the gap between voices at 0.1-0.2 s so it stays fast.
Never let the narrator talk over a character's line.

### Audio layers: 3 to 4 sound layers are audible at once
| Layer | What | Level (rough, adjust by ear) |
|---|---|---|
| 1. Voice | narrator or character line (only one voice at a time) | loudest, reference level |
| 2. Ambience | background of the place and weather, continuous under cuts: rain on the street, school-yard crowd murmur, traffic, canteen clatter, classroom hush, wind, birds, bus engine, footsteps | about 18-24 dB under the voice |
| 3. Music | light bed, changes mood at the emotional low point | about 20-24 dB under the voice |
| 4. SFX | spot effects on actions: whoosh on cuts, pop, heart ping, sweat-drop, door, record scratch, footsteps, impact | short and punchy, about 6-12 dB under the voice |

Rules:
- The ambience must match the picture (if it rains on screen, rain is audible; if the scene moves to the canteen, the sound moves to the canteen). Crossfade ambience between sets; keep it running across cuts inside the same set.
- Different voices, different layers: it should sound like 3-4 things happening, not one voice on silence.
- Final loudness about -17 LUFS, voices always clearly intelligible, no clipping.
- No "like / subscribe" request inside the video, no intro, no logo.

### Script writing
- Second person from the first second: "Et si tu..." / "Ta crush..." / "Dans cette ville...". The hero is unnamed (the viewer), yet he can speak short lines in his deadpan voice.
- Comedy tools: precise numbers ("10 ans", "300 km/h", "500 kg"), rule-of-three lists, personified objects, visual gags, callbacks.
- Plant **5-8 small props/jokes early**, pay them all off in the last 90 seconds.
- Mark every line in the script with its speaker: `[NARRATOR]`, `[HERO]`, `[MALO]`, `[IRIS]`, `[LEA]`, `[MOTHER]`, `[BOSS]`, plus `[AMBIENCE: ...]` and `[SFX: ...]` cues.
- Word budgets (all spoken lines together): 5-second test about 16-18 words; 5 minutes about 1,100 words; 15 minutes about 3,200-3,500 words.
- If a TTS voice is unavailable, deliver the script with speaker tags and timing, and tell the user which voice settings to use elsewhere.

---

## 7. Topics: selection rules, formula and bank

### Topic selection rules (from the user)
- **Do NOT chase viral or trending topics.** No current memes, news events, challenges, celebrities, other channels' hit ideas, or franchise references. They age in days, are crowded, and risk copyright / duplicate-content problems.
- **Choose ENGAGEMENT topics and promote them.** Evergreen rule, understood in one line, with something people want to react to:
  - a relatable school / crush / family situation,
  - a choice the viewer has an opinion about ("what would YOU do?"),
  - a moment people argue about or tag a friend for,
  - callback jokes worth re-watching,
  - one picture-moment that works as a thumbnail.
- **Score every proposed topic (1-5 each, 6 criteria, max 30):** relatability, opinion-split (comment bait), tag-a-friend factor, rewatch / callback density, thumbnail picture-moment, originality + safety. Only propose topics scoring 21 or more and show the scores.
- **Promote the chosen topic.** For the picked topic deliver a promotion pack: 3 title options, 2 thumbnail concepts, a pinned-comment question and the first 2 lines of the description (the call to react lives THERE, never inside the video), 5 hashtags, and 2 ideas for vertical teaser cuts (20-40 s) taken from the funniest set-pieces.

### Formula
One impossible rule stated in the first 5 seconds. The **absurd result is shown before the cause**. The hero wins in ridiculous ways, then the benefit turns into a cost, he hits an emotional low, and fixes it with **his own embarrassing or brave choice**. A small last joke, then end.

Two families work:
1. **Absurd rule** about the body, world or city (what if you...).
2. **Crush situation** (stuck somewhere with your crush, she can see everything you see, she moves in).

Title patterns: "Et si tu..." / "What if you..." / "Dans cette ville, personne ne peut..." / "Imagine que la fille du ... a un crush sur toi" / "Ta crush et toi, coincés dans ...".
Include a number or time hook where possible (24H, 100 vs 99, 300 km/h, JOUR 1).

### Original topic bank (use as seeds, never copy the reference channel's titles)
1. Et si tu ne pouvais plus mentir pendant 7 jours ? (What if you couldn't lie for 7 days?)
2. Dans cette ville, tout le monde dit sa pensee a voix haute. (In this city, everyone says their thoughts out loud.)
3. Et si ton ombre faisait tes devoirs ? (What if your shadow did your homework?)
4. Et si ta crush pouvait entendre tes pensees pendant 24H ? (What if your crush could hear your thoughts for 24h?)
5. Et si tous les telephones du lycee disparaissaient ? (What if every phone at school vanished?)
6. Dans cette ville, il pleut des bonbons chaque mardi. (In this city it rains candy every Tuesday.)
7. Et si tu pouvais rembobiner 10 secondes par jour ? (What if you could rewind 10 seconds a day?)
8. Et si chaque compliment te faisait flotter ? (What if every compliment made you float?)
9. Ta crush et toi, coinces dans une bibliotheque la nuit. (You and your crush locked in a library overnight.)
10. Et si tu avais 100 clones pour une journee ? (What if you had 100 clones for one day?)
11. Et si le directeur du lycee t'obeissait pendant une semaine ? (What if the principal obeyed you for a week?)
12. Imagine que le maire de la ville est ton fan numero 1. (Imagine the mayor is your biggest fan.)
13. Et si tu ne pouvais plus t'arreter de dire "oui" ? (What if you couldn't stop saying "yes"?)
14. Dans cette ville, les escaliers remplacent toutes les routes. (In this city stairs replace every road.)
15. Et si ta crush emmenageait dans ta chambre pour 3 jours ? (What if your crush stayed in your room for 3 days - keep it clean and comic: sofa, snacks, board games.)
16. Et si tu gagnais 1 euro a chaque pas ? (What if you earned 1 euro per step?)

For each topic you propose, write the 7-line outline: rule, absurd result first, 3 set-pieces, benefit-turns-problem, low point, hero's choice, callbacks + punchline.

---

## 8. The 5-second TEST (Phase 4 spec)

Goal: prove the character, the 3D look, the speed and the voice before any big render.

- Length: **5 seconds**, 1280x720, 24 fps, MP4 with audio.
- Shots: **2-3 cuts** (e.g. wide of the school gate 1.5 s -> over-the-shoulder 1.5 s -> face close-up with deadpan reaction 2 s). One slow camera move inside a shot.
- Content: the hook line of the chosen topic, narrated by the fast male voice (about 10-12 words), then the narrator goes silent and ONE character says a short line in his / her own voice (about 4-6 words) with mouth moving; the hero + one other character from the lock, one planted prop, one effect (sweat drop / zzz / hearts). Audio must already show the layers: voice + place ambience (e.g. school-yard crowd or rain) + whoosh SFX + light music bed.
- Deliver: the MP4, **3 still frames** (front, side/over-shoulder, close-up) next to the character sheet for comparison, and a report:
  - Route used (A/B/C) and every tool/library used
  - How the narrator and the character voices were made (which voices, any pitch shifts)
  - Which sound layers are in the mix
  - What is faithful to the lock, and what is not yet right
  - Time it took, so the user can judge the full-video cost
- Ask one question: "Same character? Right speed? Right look?" Then wait.

---

## 9. Full video (Phase 5 spec)

1. **Script** first: about 15 min, ~3,300 French (or chosen language) words. Beat map:
   - 0:00-0:05 rule in one line, no intro
   - 0:05-0:30 absurd result shown first
   - 0:30-2:00 normal life setup; plant 5-8 props (snack, bus pass, phone, calculator...)
   - 2:00-6:00 three or four comedy set-pieces in different places
   - 6:00-9:00 the benefit turns into a problem (friends scared, crush cannot be alone with him)
   - 9:00-11:00 emotional low point, alone
   - 11:00-13:30 hero's own embarrassing/brave fix
   - 13:30-15:00 every prop/joke pays off, one final punchline, end
2. **Shot list** table: shot #, time, set, characters, action, camera (wide / medium / close / OTS / insert), prop, narration line. About 5 s per beat, a cut every 2-4 s inside it.
3. **Build** sets and characters once, then reuse across videos (Route C) or keep the approved reference stills (Routes A/B).
4. **Voice**: generate the narrator and each character voice separately in chunks following the speaker tags; assemble them with the hand-off pattern (narrator stops, character speaks, narrator resumes); measure real duration; adjust the animation to the audio.
   Then build the ambience bed per set, the music bed, and the SFX cues, and mix 3-4 layers.
5. **Assemble**: concat shots, add music + SFX, loudness about -17 LUFS, check the file decodes and the duration is right.
6. **Check every 30 seconds** with a contact sheet: character identical? signs readable? no morphing? no caption bar? camera varied?
7. Deliver MP4 + script + shot list + `HOW_IT_WAS_MADE.md`.
8. Render in segments (for example 1-2 minutes each) and report progress, so a failure never loses everything.

---

## 10. Thumbnail (separate from the video)

Not a video frame. A detailed **anime-style illustration**, much prettier than the video.
- Big expressive hero (the same locked design, bigger eyes allowed), crush blushing with hearts or the rival/boss reacting.
- Only **2-5 huge words** in bold rounded type (yellow/white/red, thick dark outline). Labels "TOI" and "TA CRUSH" with arrows are a proven device.
- A number hook badge ("24H", "100 vs 99", "JOUR 3").
- Saturated, crowded background, effects: sweat drops, zzz, hearts, sparkles, speech bubble with a short exclamation ("COMMENT ?!").
- The title explains the rule; the thumbnail shows the most embarrassing or romantic moment.
- Output 1280x720 PNG, under 2 MB. Provide 2 variants.

---

## 11. Content safety and originality (always)

- The cast is school-age. Romance stays at the comic level: blushing, hearts, awkward glances, shy hand-holding. **No sexualised content, no revealing outfits, no bedroom/bath/changing/underwear/toilet-gag scenes or thumbnails involving school-age characters.** For romance set-pieces use neutral places (lift, library, bus, park, canteen) and normal clothes.
- No real people, no real brands or logos, no copyrighted characters or anime references (do not borrow character names or powers from existing franchises).
- No imitation of dangerous stunts that a young viewer could copy.
- Originality: new rules, new cast jokes, new scripts, new thumbnail art. Do not copy another channel's scripts, voice, artwork or titles. The visual formula (sets, camera, pacing) is style, the content is ours.
- Use the user's chosen hero version (exact sheet or the slightly changed one) consistently.

---

## 12. Output formats and file layout

```
project/
  character_bible/        approved hero + cast renders
  topics.md               the 5 proposed topics and the chosen one
  script.md               narration + dialogue with timestamps
  shotlist.csv            shot #, time, set, characters, action, camera, prop, line
  audio/                  narration chunks, music, SFX
  clips/                  per-shot clips or rendered frames
  out/test_5s.mp4  out/final.mp4  out/thumbnail_A.png  out/thumbnail_B.png
  SOURCES.md              every downloaded asset, URL, licence
  HOW_IT_WAS_MADE.md      exact route and tools, honest limits
  LEARNINGS.md            user feedback turned into rules
```

Message style to the user: short, plain, one question at a time, in the user's language (the user may write Hindi/Urdu). Show frames, not long explanations.

---

## 13. Quick self-check before every delivery

- [ ] Is the hero identical to the sheet (head, tuft, eyes, hoodie colour, drawstrings, pants)?
- [ ] Is the environment 3D-looking with ground shadows and depth, not a flat 2D side view?
- [ ] Cut every 2-4 s, varied camera angles, something changing on screen?
- [ ] Narrator fast with short sentences, characters speak in their own distinct voices, narrator silent during their lines?
- [ ] 3-4 sound layers audible (voice, ambience that matches the place and weather, music, SFX)?
- [ ] Topic is evergreen and engagement-driven, not a viral trend, and the promotion pack is delivered?
- [ ] Props planted early and paid off late?
- [ ] No caption bar, no watermark, no subscribe request?
- [ ] Content safe and original?
- [ ] Report says honestly how it was made and what is still weak?

If any box is unchecked, fix before sending.

---

## 14. Known corrections from the user (start of LEARNINGS.md)

1. In the real videos the characters (boy and girl) DO speak; the narrator pauses, they talk, then the narrator continues.
2. Several sound layers play together (3-4): voices, place/weather ambience such as rain, music, effects.
3. Do not pick viral / trending topics; pick engagement-driven evergreen topics and promote them.
4. The character must stay the same in every video.
5. First deliver a 5-second test; only build the full video after approval.
