# Swipe & Style: T-Shirt Ad Three-Style Video Guide

Dec 17, 2026 · @KindleTales

The 60-second Swipe & Style T-shirt commercial, written as ready-to-paste video prompts in three styles (Luxury Cinematic, Futuristic Interactive, Viral Streetwear) plus the recommended blend, Colour On Command. Same model, same 8 shots, same timing in each.

## Format and clip plan

Each style is one 60-second vertical video made of 8 clips, one per shot of the shooting script. The shots run 4 to 9 seconds, so clip lengths follow the script, not a fixed length.

| Setting | Value |
| --- | --- |
| Aspect ratio | 9:16 vertical |
| Resolution | 1080 × 1920 |
| Frame rate | 30 fps |
| Music | 120 BPM, starting on the first swipe |
| Best-fit models | Kling 4.0, Seedance 2.5 or Wan 3.0: any length from 3 s up, so each clip is generated at its exact length |
| On Veo 3.1 (4, 6 or 8 s) | Clips 1, 2, 6 and 7 fit exactly (4 or 8 s). Generate clips 5 and 8 at 8 s and trim to 7. Split clips 3 and 4 into 4 s + 6 s and trim to 9 |

| Clip | Script time | Length | Title | Beats inside the clip |
| --- | --- | --- | --- | --- |
| 1 | 00:00–00:04 | 4 s | The first swipe | 0–2, 2–4 |
| 2 | 00:04–00:12 | 8 s | Four looks in eight seconds | 0–2, 2–6, 6–8 |
| 3 | 00:12–00:21 | 9 s | The one he keeps | 0–3, 3–6, 6–9 |
| 4 | 00:21–00:30 | 9 s | Through the door | 0–3, 3–6, 6–9 |
| 5 | 00:30–00:37 | 7 s | The first touch | 0–2, 2–5, 5–7 |
| 6 | 00:37–00:45 | 8 s | Play the wall | 0–3, 3–6, 6–8 |
| 7 | 00:45–00:53 | 8 s | Royal blue | 0–2, 2–5, 5–8 |
| 8 | 00:53–01:00 | 7 s | The final look | 0–3, 3–5, 5–7 |

Timestamps inside each clip restart at 00:00. Clip 2 holds four outfit changes in 8 seconds, so it is the hardest clip to generate in one go; section 8 gives a fallback.

### Beat and cut map

At 120 BPM a beat lasts 0.5 s and a bar (4 beats) lasts 2 s, so every whole and half second falls on a beat. The music’s first downbeat lands at 00:03, the moment the palm covers the lens. Video models won’t hit these exactly; the editor cuts on these times.

| Time | Event | Musical position |
| --- | --- | --- |
| 00:00 | Opens at the mirror, no music | Before the track |
| 00:03 | Palm covers the lens; black tee and cargos | Downbeat, bar 1 |
| 00:05 | Linen shirt | Downbeat, bar 2 |
| 00:07 | Denim jacket | Downbeat, bar 3 |
| 00:09 | Charcoal suit | Downbeat, bar 4, low bass note |
| 00:11 | Back to the white tee | Downbeat, bar 5 |
| 00:13 / 00:13.5 | Two taps on the chest | Beats 1 and 2 |
| 00:24.5 | Door latch | Off-beat accent |
| 00:29.5–00:30 | Music drops out | Half-beat of silence |
| 00:30 | Finger touches red; beat returns | Downbeat |
| 00:37 / 00:39 / 00:41 | Yellow, green, violet | Beats, a higher note each |
| 00:44–00:45 | He looks at the viewer | Rest |
| 00:46 | Palm on royal blue | Beat |
| 00:47 | Royal blue complete; chorus starts | Downbeat |
| 00:57 | Final lens swipe | Downbeat |
| 00:58 | Product still | Beat |
| 00:59 | Final chord | Downbeat |
| 00:59.5–01:00 | Silence | End |

## Model, wardrobe, set and product bible

The MODEL and TEE lines go word for word into every header. The script says only “an Indian male model”; his age and looks below are assumptions you can change once here.

```
MODEL: Indian man in his mid-twenties, athletic build, warm brown skin, short neatly styled black hair with a low fade, short trimmed beard, dark brown eyes, confident easy smile. Same face and body in every shot. Voice: warm, relaxed young male voice with a light Indian English accent, the same in every clip.
TEE (the product): a plain crew-neck cotton T-shirt with a regular fit, soft fine-knit fabric with visible texture, ribbed collar, neat sleeve and hem stitching, no print, no logo.
```

### Wardrobe

| Look | Outfit |
| --- | --- |
| Hero | The TEE in white, charcoal trousers, white sneakers |
| Swipe 1 | Oversized black T-shirt, olive cargo trousers |
| Swipe 2 | Sand-coloured linen shirt, cream trousers |
| Swipe 3 | Denim jacket over a white tee, dark jeans |
| Swipe 4 | Charcoal two-piece suit, white shirt |
| Accessory | Black sunglasses |

### Outfit state per clip

Each clip prompt opens with a STATE line, because video models don’t know what he wore in the last clip.

| Clip | What he wears | TEE colour |
| --- | --- | --- |
| 1 | Hero look, then Swipe 1 | White, then none (black oversized tee) |
| 2 | Swipe 1 → 2 → 3 → 4 → back to Hero | Ends white |
| 3 | Hero | White |
| 4 | Hero, sunglasses in hand | White |
| 5 | Hero | White, then red |
| 6 | Hero | Red → yellow → green → violet |
| 7 | Hero | Violet, then royal blue |
| 8 | Hero, sunglasses on; then the tee laid flat | Royal blue |

### The colour wall

```
COLOUR WALL: a corridor of six tall painted panels in a row: red, orange, yellow, green, royal blue, violet, with a vertical mirrored strip between violet and the neutral warm-white end of the corridor.
```

### Colour-change rules (from the script)

- Only the tee changes colour. Skin, trousers, fabric folds and shadows, and the wall colours stay exactly the same.
- The new colour spreads from the touch point (nearest sleeve) across the chest to the opposite hem.
- The colour stays when his hand lifts.
- His reflection changes at the same instant.
- For the cleanest result, generate the colour clips with the white tee and do the colour change in post, isolating and tracking the tee, as the script’s colour-effect note says. Use the prompted colour change for drafts and social cuts.

### Text, logos and framing

- Video models garble writing. Keep all on-screen text out of the prompts and add it in the edit, below the hem and clear of the video controls.
- The tee has no print. Any brand logo goes on the closing product still, added in the edit.
- Keep his face in the upper third and the tee in the centre. Leave the bottom 20% free of key action for captions and buttons, and the top 10% clear of his face.
- Match cuts: the palm swipe repeats at the same height and speed, and every outfit cut happens while the palm covers the lens.

## The three styles compared

All three are 9:16 and 60 seconds and keep the same 8 shots. They change the setting, the camera, the colour-change look and who speaks.

| Feature | Luxury Cinematic | Futuristic Fashion | Viral Streetwear |
| --- | --- | --- | --- |
| Visual realism | Very high | Photorealistic with VFX | Very high |
| Environment | Luxury home | Smart apartment | Urban bedroom and street |
| Mood | Premium and elegant | Innovative and magical | Cool and energetic |
| Camera | Smooth cinematic | Dynamic orbital | Fast handheld |
| Colour changes | Seamless | Digital energy waves | Instant beat cuts |
| Dialogue | Voice-over plus his two lines | AI conversation | Minimal |
| Product visibility | Excellent | High | High |
| Production complexity | Medium | High | Medium |
| Social media appeal | High | Very high | Very high |

What each style changes in the prompts:

|  | Luxury Cinematic | Futuristic Fashion | Viral Streetwear |
| --- | --- | --- | --- |
| Setting | Luxury bedroom with floor-to-ceiling windows; minimalist corridor of painted architectural panels | White-and-black smart apartment; glowing LED panels instead of painted ones | Modern urban bedroom; painted walls on a sunny street |
| Outfit swap | Elegant palm sweep across the lens | Palm swipe through a floating holographic wardrobe | Hand covers the lens, or a body spin, on the beat |
| Colour change | A smooth, seamless flow of colour across the fabric | A digital energy wave with a faint glowing scan line | An instant switch on a finger snap or beat cut |
| Light | Warm sunlight, cinematic shadows | Blue and purple neon, cool white light | Bright natural daylight |
| Speech | Voice-over in the edit; he says “This one” and “Royal blue” | AI voice and his replies; lip-sync on his lines | Only “Royal blue”; on-screen text in the edit |
| Music | Luxury electronic, deep bass, 120 BPM | Futuristic synthwave with digital effects, 120 BPM | Energetic hip-hop or dance, 120 BPM |
| Ending | Runway walk and product still | The room glows blue, then the product still | Sunglasses thrown at the lens, then the product still |

## Style 1: Luxury Cinematic Fashion Commercial

A premium international fashion ad: a luxury home, warm sunlight, smooth camera and slow-motion fabric. He speaks twice on camera; a voice-over carries the message.

Voice-over (recorded, added in the edit): “Style is a choice.” (clip 1) “Colour is an expression.” (clip 5) “Make it yours.” (clip 8)

```
HEADER
STYLE: Photorealistic luxury fashion commercial, 9:16 vertical, 1080x1920, 30fps, warm golden sunlight with cinematic shadows, smooth gimbal camera, shallow depth of field, slow-motion fabric movement on key moments, premium and elegant mood, his face in the upper third and the T-shirt centred in frame, spoken lines with accurate lip-sync.
MODEL: Indian man in his mid-twenties, athletic build, warm brown skin, short neatly styled black hair with a low fade, short trimmed beard, dark brown eyes, confident easy smile. Same face and body in every shot. Voice: warm, relaxed young male voice with a light Indian English accent, the same in every clip.
TEE (the product): a plain crew-neck cotton T-shirt with a regular fit, soft fine-knit fabric with visible texture, ribbed collar, neat sleeve and hem stitching, no print, no logo.
SETTING: a luxury modern bedroom with floor-to-ceiling windows, a tall standing mirror and warm wood floors, opening onto a minimalist architectural corridor.
COLOUR WALL: a corridor of six tall painted panels in a row: red, orange, yellow, green, royal blue, violet, with a vertical mirrored strip between violet and the neutral warm-white end of the corridor.
NEGATIVE: no text, no logos, no prints on the T-shirt, no subtitles, no watermark, no distorted hands or extra fingers, no change to his face, no colour change on skin, trousers or walls.
```

```
Clip 1: The first swipe (4 s)
STATE: the TEE in white, charcoal trousers, white sneakers; ends in an oversized black T-shirt and olive cargo trousers.
[00:00–00:02] Medium shot in warm window light: he studies his reflection in the tall mirror, pinches the hem, tips his head and raises one eyebrow.
[00:02–00:04] He looks into the lens and says, "Let's try something." His right palm sweeps across the lens; as it clears, he wears an oversized black T-shirt and olive cargos.
AUDIO: a soft swish; deep-bass luxury electronic beat starts at 120 BPM on the swipe.
VOICE-OVER (edit): "Style is a choice."
```

```
Clip 2: Four looks in eight seconds (8 s)
STATE: starts in the oversized black T-shirt and olive cargos; then a sand linen shirt with cream trousers; then a denim jacket over a white tee with dark jeans; then a charcoal suit; ends in the white TEE, charcoal trousers and white sneakers.
[00:00–00:02] Locked full-body shot: he checks the black sleeve; palm swipe across the lens; now a sand-coloured linen shirt and cream trousers.
[00:02–00:06] He flips the collar; swipe to a denim jacket and dark jeans; one shoulder roll; swipe to a charcoal two-piece suit. Two seconds per look.
[00:06–00:08] He straightens the lapel, shakes his head and swipes back to the white TEE, charcoal trousers and white sneakers.
AUDIO: one short swish per change; the suit lands on a low bass note.
```

```
Clip 3: The one he keeps (9 s)
STATE: the TEE in white, charcoal trousers, white sneakers.
[00:00–00:03] Medium front shot: he relaxes his shoulders, smiles, taps twice over his chest and says, "This one." Hold so the fit is clear.
[00:03–00:06] Slow-motion macro: a fingertip follows the ribbed collar seam; soft raking sunlight shows the knit texture.
[00:06–00:09] Macro on the sleeve edge and hem stitching; he tugs the hem, lets it fall, and turns sideways to show the drape.
AUDIO: two quiet clicks, then the close rustle of cotton.
```

```
Clip 4: Through the door (9 s)
STATE: the TEE in white, charcoal trousers, white sneakers; black sunglasses in his hand.
[00:00–00:03] He picks up his sunglasses and walks toward the door; smooth backward track at chest height, the full front of the tee visible.
[00:03–00:06] Over-the-shoulder shot as he opens the door: the corridor of six painted panels appears in warm light.
[00:06–00:09] Side shot: his fingertips hover over the red panel; he glances down at his white tee, then back at the panel. Hold just before contact.
AUDIO: footsteps, a latch click; the beat drops out for the final half-second.
```

```
Clip 5: The first touch (7 s)
STATE: the TEE starts white and turns red; charcoal trousers, white sneakers.
[00:00–00:02] Close-up: his index finger touches the red panel; cut to a three-quarter view with his palm on the panel and his torso in frame.
[00:02–00:05] Red flows seamlessly from the nearest sleeve across the chest to the opposite hem, every fold preserved. He lifts his hand; the colour stays.
[00:05–00:07] He looks down, pulls the fabric forward between two fingers and smiles; his eyes move to the next panel.
AUDIO: the beat returns on contact, a low rounded note, a quiet laugh.
VOICE-OVER (edit): "Colour is an expression."
```

```
Clip 6: Play the wall (8 s)
STATE: the TEE starts red, then yellow, then green, then violet; charcoal trousers, white sneakers.
[00:00–00:03] Waist-up side track: he taps yellow and the tee turns yellow; one step, he brushes green and the tee turns green.
[00:03–00:06] He passes blue, touches violet, and checks his reflection in the mirrored strip; the tee and his reflection turn violet at the same instant.
[00:06–00:08] He steps back toward the blue panel and looks straight at the viewer, as if waiting for a suggestion.
AUDIO: a higher note on each touch; a beat of silence after the look.
```

```
Clip 7: Royal blue (8 s)
STATE: the TEE starts violet and turns royal blue; charcoal trousers, white sneakers.
[00:00–00:02] Close-up to three-quarter: he says, "Royal blue," and presses his open palm against the royal blue panel; face, hand and neckline in one frame.
[00:02–00:05] A smooth royal blue wave crosses the tee; hold the finished colour beside the painted panel for a full second.
[00:05–00:08] He steps away from the wall; a slow camera arc shows the shoulder seam, his side profile and the hem moving as he walks.
AUDIO: the final note resolves into the chorus.
```

```
Clip 8: The final look (7 s)
STATE: the TEE in royal blue, charcoal trousers, white sneakers, black sunglasses on; ends on the royal blue TEE laid flat.
[00:00–00:03] He puts on the sunglasses and walks toward camera with a confident runway stride; backward track, the blue tee centred against the warm-white end of the corridor.
[00:03–00:05] He stops, smiles and swipes the lens again.
[00:05–00:07] Match cut on the neckline to an overhead shot of the same royal blue TEE laid flat on a warm white surface. Hold still.
AUDIO: footfalls, a final swish, one clean chord; the last half-second quiet.
VOICE-OVER (edit): "Make it yours."
EDIT: "Swipe your style. Touch your colour." below the hem, clear of the video controls; brand logo on the still if wanted.
```

## Style 2: Futuristic Interactive Fashion Movie

A smart apartment where he controls his wardrobe with gestures and talks to the room. The man and the T-shirt stay photorealistic; only the interfaces, panels and colour waves are digital.

Dialogue: the AI voice is a calm, clear synthetic female voice coming from the room, with no visible speaker, the same in every clip. For a consistent voice, record the AI lines once and lay them in during the edit. His lines are lip-synced.

```
HEADER
STYLE: Photorealistic sci-fi fashion commercial, 9:16 vertical, 1080x1920, 30fps, sleek futuristic white-and-black smart apartment, blue and purple neon accents, cool white light, transparent floating holographic interfaces, dynamic orbiting camera, clean digital VFX, his face in the upper third and the T-shirt centred in frame, spoken lines with accurate lip-sync. The man and the T-shirt stay fully photorealistic.
MODEL: Indian man in his mid-twenties, athletic build, warm brown skin, short neatly styled black hair with a low fade, short trimmed beard, dark brown eyes, confident easy smile. Same face and body in every shot. Voice: warm, relaxed young male voice with a light Indian English accent, the same in every clip.
TEE (the product): a plain crew-neck cotton T-shirt with a regular fit, soft fine-knit fabric with visible texture, ribbed collar, neat sleeve and hem stitching, no print, no logo.
SETTING: a minimalist smart apartment with glossy white walls, black floors, a full-length smart mirror with a thin glowing frame, and an automatic sliding door.
COLOUR WALL: a room of six tall glowing LED panels in a row: red, orange, yellow, green, royal blue, violet, with a vertical mirrored strip between violet and a neutral white end wall.
NEGATIVE: no readable text on interfaces, no logos, no prints on the T-shirt, no subtitles, no watermark, no cartoon look, no distorted hands or extra fingers, no change to his face, no colour change on skin or trousers.
```

```
Clip 1: The first swipe (4 s)
STATE: the TEE in white, charcoal trousers, white sneakers; ends in an oversized black T-shirt and olive cargo trousers.
[00:00–00:02] He stands before the smart mirror; a thin blue scan line sweeps down his body. A calm synthetic voice from the room says, "Welcome. Select your style."
[00:02–00:04] He looks into the lens and swipes his right palm through the air; a holographic outfit card flies across the lens, and as it clears he wears an oversized black tee and olive cargos.
AUDIO: digital chime, scan hum; synthwave starts at 120 BPM on the swipe.
```

```
Clip 2: Four looks in eight seconds (8 s)
STATE: starts in the oversized black T-shirt and olive cargos; then a sand linen shirt with cream trousers; then a denim jacket over a white tee with dark jeans; then a charcoal suit; ends in the white TEE, charcoal trousers and white sneakers.
[00:00–00:02] Transparent holographic outfits float in a ring around him; he swipes one and is instantly in a sand linen shirt and cream trousers, a ripple of light passing over him.
[00:02–00:06] Swipe: a denim jacket and dark jeans. Swipe: a charcoal suit. The camera orbits slowly; each look holds two seconds.
[00:06–00:08] He straightens the lapel, shakes his head and says, "Show me something casual." One swipe and he's back in the white TEE, charcoal trousers and white sneakers.
AUDIO: a digital swish per change; the suit lands on a low synth bass note.
```

```
Clip 3: The one he keeps (9 s)
STATE: the TEE in white, charcoal trousers, white sneakers.
[00:00–00:03] He taps twice over his chest; a glowing ring confirms the selection. The room says, "Outfit selected. Choose your colour."
[00:03–00:06] Macro: a thin line of blue scanning light travels along the ribbed collar seam, revealing the knit texture.
[00:06–00:09] Macro on the sleeve edge and hem stitching; he tugs the hem, lets it fall, and turns sideways to show the drape.
AUDIO: two soft confirmation clicks, then the rustle of cotton.
```

```
Clip 4: Through the door (9 s)
STATE: the TEE in white, charcoal trousers, white sneakers; black sunglasses in his hand.
[00:00–00:03] He picks up his sunglasses and walks toward the automatic door; backward track at chest height, the full front of the tee visible.
[00:03–00:06] The door slides open with a soft hiss, revealing a room of six glowing LED panels.
[00:06–00:09] Side shot: his fingertips hover over the red panel, which brightens as his hand gets close; he glances at his white tee. Hold just before contact.
AUDIO: footsteps, a door hiss; the beat drops out for the final half-second.
```

```
Clip 5: The first touch (7 s)
STATE: the TEE starts white and turns red; charcoal trousers, white sneakers.
[00:00–00:02] Close-up: his index finger touches red; a ripple of light spreads across the panel. Three-quarter view of his palm and torso.
[00:02–00:05] A digital energy wave carries red from the nearest sleeve across the chest to the opposite hem, a faint glowing edge leading it, every fold preserved. He lifts his hand; the colour stays.
[00:05–00:07] He pulls the fabric forward between two fingers and smiles; his eyes move to the next panel.
AUDIO: the beat returns on contact with a deep digital whoosh and a quiet laugh.
```

```
Clip 6: Play the wall (8 s)
STATE: the TEE starts red, then yellow, then green, then violet; charcoal trousers, white sneakers.
[00:00–00:03] Waist-up side track: he taps yellow, a glowing wave turns the tee yellow; he brushes green, the tee turns green.
[00:03–00:06] He passes blue, touches violet and checks the mirrored strip; the tee and his reflection turn violet at the same instant.
[00:06–00:08] He steps back toward blue and looks straight at the viewer, as if waiting for a suggestion.
AUDIO: a rising synth note on each touch; a beat of silence after the look.
```

```
Clip 7: Royal blue (8 s)
STATE: the TEE starts violet and turns royal blue; charcoal trousers, white sneakers.
[00:00–00:02] Close-up to three-quarter: he says, "Royal blue," and presses his open palm to the royal blue panel; face, hand and neckline in one frame.
[00:02–00:05] The whole room responds: every panel shifts to a royal blue glow as a wave of blue light crosses the tee. Hold the tee beside the panel for a full second.
[00:05–00:08] He steps away; the camera orbits to show the shoulder seam, his profile and the hem moving as he walks.
AUDIO: a big synth swell resolving into the chorus.
```

```
Clip 8: The final look (7 s)
STATE: the TEE in royal blue, charcoal trousers, white sneakers, black sunglasses on; ends on the royal blue TEE laid flat.
[00:00–00:03] He puts on the sunglasses and walks toward camera through the blue-lit room; the voice says, "Your style is ready."
[00:03–00:05] He stops, smiles and swipes the lens; a holographic ripple fills the frame.
[00:05–00:07] Match cut on the neckline to the same royal blue TEE laid flat on a glowing white surface, seen from above. Hold still.
AUDIO: footfalls, a digital swish, one clean synth chord; the last half-second quiet.
EDIT: "Swipe your style. Touch your colour." below the hem, clear of the video controls; brand logo on the still if wanted.
```

## Style 3: Viral Streetwear Transformation Reel

Fast, playful and handheld: every change lands on the beat, and the transitions do the storytelling. He barely speaks; on-screen text carries the message.

On-screen text (edit): “Swipe it.” (clip 2) “Pick it.” (clip 3) “Wear it.” (clip 7)

Transitions used: hand over the lens → new outfit; body spin → new outfit; jump cut → new location; wall touch or finger snap → new colour; camera whip → product reveal.

```
HEADER
STYLE: Photorealistic viral streetwear reel, 9:16 vertical, 1080x1920, 30fps, bright natural daylight, handheld camera with energetic movement, low-angle fashion shots, beat-synced transitions and jump cuts, playful youthful energy, his face in the upper third and the T-shirt centred in frame.
MODEL: Indian man in his mid-twenties, athletic build, warm brown skin, short neatly styled black hair with a low fade, short trimmed beard, dark brown eyes, confident easy smile. Same face and body in every shot. Voice: warm, relaxed young male voice with a light Indian English accent, the same in every clip.
TEE (the product): a plain crew-neck cotton T-shirt with a regular fit, soft fine-knit fabric with visible texture, ribbed collar, neat sleeve and hem stitching, no print, no logo.
SETTING: a modern urban bedroom with a full-length mirror, a clothes rail and sunlight through the window, opening onto a sunny city street.
COLOUR WALL: a row of six painted street walls side by side in solid colours: red, orange, yellow, green, royal blue, violet, with a mirrored shop-window strip after violet and a plain off-white wall at the end.
NEGATIVE: no text, no graffiti lettering, no logos, no prints on the T-shirt, no subtitles, no watermark, no distorted hands or extra fingers, no change to his face, no colour change on skin, trousers or walls.
```

```
Clip 1: The first swipe (4 s)
STATE: the TEE in white, charcoal trousers, white sneakers; ends in an oversized black T-shirt and olive cargo trousers.
[00:00–00:02] Handheld: he checks his watch, eyes widen, and he jumps in front of the mirror, pinching the hem of his white tee.
[00:02–00:04] He looks into the lens and claps his palm over it; the hand pulls away and he's in an oversized black tee and olive cargos, grinning.
AUDIO: a quick whoosh; a punchy hip-hop beat drops at 120 BPM on the hand.
```

```
Clip 2: Four looks in eight seconds (8 s)
STATE: starts in the oversized black T-shirt and olive cargos; then a sand linen shirt with cream trousers; then a denim jacket over a white tee with dark jeans; then a charcoal suit; ends in the white TEE, charcoal trousers and white sneakers.
[00:00–00:02] He spins on the beat; he lands in a sand linen shirt and cream trousers.
[00:02–00:06] Hand over the lens: a denim jacket and dark jeans, low angle, one shoulder roll. Spin: a charcoal suit. Two seconds per look.
[00:06–00:08] He pulls a face at the suit, shakes his head, and claps the lens again; back in the white TEE, charcoal trousers and white sneakers.
AUDIO: a sharp swish on every change; the suit lands on a heavy 808 hit.
EDIT: "Swipe it."
```

```
Clip 3: The one he keeps (9 s)
STATE: the TEE in white, charcoal trousers, white sneakers.
[00:00–00:03] He nods, taps his chest twice and points at the lens with a grin.
[00:03–00:06] Quick handheld close-up: a fingertip runs along the ribbed collar in bright daylight, the knit texture sharp.
[00:06–00:09] Close on the sleeve edge and hem stitching; he tugs the hem, lets it drop, and turns sideways to show the drape.
AUDIO: two finger clicks on the beat, the rustle of cotton.
EDIT: "Pick it."
```

```
Clip 4: Through the door (9 s)
STATE: the TEE in white, charcoal trousers, white sneakers; black sunglasses in his hand.
[00:00–00:03] He grabs his sunglasses off the rail and strides to the door; handheld backward track at chest height.
[00:03–00:06] He jumps through the doorway; jump cut mid-air and he lands on a sunny street lined with six painted walls.
[00:06–00:09] Side shot: his fingertips hover over the red wall; he glances at his white tee and smirks. Hold just before contact.
AUDIO: footsteps, a jump whoosh, street ambience; the beat cuts out for the final half-second.
```

```
Clip 5: The first touch (7 s)
STATE: the TEE starts white and turns red; charcoal trousers, white sneakers.
[00:00–00:02] Close-up: his index finger taps the red wall right on the beat.
[00:02–00:05] Instant cut on the beat: the tee is red, every fold the same. He lifts his hand and the colour stays.
[00:05–00:07] He pulls the fabric out between two fingers, laughs, and looks to the next wall.
AUDIO: the beat slams back in on contact, a quick laugh.
```

```
Clip 6: Play the wall (8 s)
STATE: the TEE starts red, then yellow, then green, then violet; charcoal trousers, white sneakers.
[00:00–00:03] Waist-up handheld track: he snaps his fingers at yellow; the tee is instantly yellow. He slaps green in passing; instantly green.
[00:03–00:06] He skips blue, taps violet, and checks the mirrored shop window; tee and reflection flip to violet on the same beat.
[00:06–00:08] He steps back toward blue and raises his eyebrows at the lens, as if asking which one.
AUDIO: a snap and a rising note on each change; a beat of silence after the look.
```

```
Clip 7: Royal blue (8 s)
STATE: the TEE starts violet and turns royal blue; charcoal trousers, white sneakers.
[00:00–00:02] Close-up to three-quarter: he says, "Royal blue," and slaps his palm flat on the royal blue wall; face, hand and neckline in one frame.
[00:02–00:05] Beat cut: the tee is royal blue; hold it beside the wall for a full second.
[00:05–00:08] Low-angle fashion shots, cut on the beat: a confident walk, a half-turn showing the shoulder seam and profile, the hem swinging.
AUDIO: the drop hits into the chorus.
EDIT: "Wear it."
```

```
Clip 8: The final look (7 s)
STATE: the TEE in royal blue, charcoal trousers, white sneakers, black sunglasses in hand; ends on the royal blue TEE laid flat.
[00:00–00:03] He walks toward camera down the sunny street, low angle, blue tee centred against the off-white end wall.
[00:03–00:05] He stops, grins and tosses his sunglasses straight at the lens; whip pan.
[00:05–00:07] Out of the whip: an overhead shot of the same royal blue TEE laid flat on a warm white surface. Hold still.
AUDIO: footsteps, a whip whoosh, one clean final hit; the last half-second quiet.
EDIT: "Swipe your style. Touch your colour." below the hem, clear of the video controls; brand logo on the still.
```

## Recommended blend: Colour On Command

One premium commercial that starts in the realistic luxury bedroom and steps through the door into the futuristic colour room. Title: **COLOUR ON COMMAND**. Tagline: **One T-shirt. Infinite possibilities.**

| Part | Clips | Time | World |
| --- | --- | --- | --- |
| Magical outfit swapping | 1–2 | 00:00–00:12 | Luxury bedroom |
| Premium fabric details | 3 | 00:12–00:21 | Luxury bedroom, macro |
| Into the colour room | 4 | 00:21–00:30 | Luxury hallway → futuristic door |
| Colour on command | 5–7 | 00:30–00:53 | Futuristic LED colour room |
| Runway and product reveal | 8 | 00:53–01:00 | Colour room → studio still |

The man and the T-shirt stay fully photorealistic in every shot; only the room becomes futuristic.

```
HEADER
STYLE: Photorealistic premium fashion commercial, 9:16 vertical, 1080x1920, 30fps, smooth gimbal camera, shallow depth of field, slow-motion fabric on key moments, his face in the upper third and the T-shirt centred in frame, spoken lines with accurate lip-sync. The man and the T-shirt stay fully photorealistic in every shot.
MODEL: Indian man in his mid-twenties, athletic build, warm brown skin, short neatly styled black hair with a low fade, short trimmed beard, dark brown eyes, confident easy smile. Same face and body in every shot. Voice: warm, relaxed young male voice with a light Indian English accent, the same in every clip.
TEE (the product): a plain crew-neck cotton T-shirt with a regular fit, soft fine-knit fabric with visible texture, ribbed collar, neat sleeve and hem stitching, no print, no logo.
SETTING: clips 1 to 4: a luxury modern bedroom with floor-to-ceiling windows, warm golden sunlight and a tall standing mirror. Clips 4 to 8: through a sleek automatic door, a futuristic white room with blue and purple neon accents.
COLOUR WALL: six tall glowing LED panels in a row: red, orange, yellow, green, royal blue, violet, with a vertical mirrored strip between violet and a neutral white end wall.
NEGATIVE: no text, no logos, no prints on the T-shirt, no subtitles, no watermark, no cartoon look, no distorted hands or extra fingers, no change to his face, no colour change on skin, trousers or walls.
```

```
Clip 1: The first swipe (4 s)
STATE: the TEE in white, charcoal trousers, white sneakers; ends in an oversized black T-shirt and olive cargo trousers.
[00:00–00:02] Medium shot in warm golden window light: he studies his reflection in the tall mirror, pinches the hem, tips his head and raises one eyebrow.
[00:02–00:04] He looks into the lens and says, "Let's try something." His right palm sweeps across the lens; as it clears, he wears an oversized black tee and olive cargos.
AUDIO: a soft swish; deep-bass luxury electronic beat starts at 120 BPM on the swipe.
EDIT: title card "COLOUR ON COMMAND" over the first second.
```

```
Clip 2: Four looks in eight seconds (8 s)
STATE: starts in the oversized black T-shirt and olive cargos; then a sand linen shirt with cream trousers; then a denim jacket over a white tee with dark jeans; then a charcoal suit; ends in the white TEE, charcoal trousers and white sneakers.
[00:00–00:02] Locked full-body shot: he checks the black sleeve; elegant palm swipe across the lens; now a sand linen shirt and cream trousers.
[00:02–00:06] He flips the collar; swipe to a denim jacket and dark jeans; one shoulder roll; swipe to a charcoal two-piece suit. Two seconds per look.
[00:06–00:08] He straightens the lapel, shakes his head and swipes back to the white TEE, charcoal trousers and white sneakers.
AUDIO: one short swish per change; the suit lands on a low bass note.
```

```
Clip 3: The one he keeps (9 s)
STATE: the TEE in white, charcoal trousers, white sneakers.
[00:00–00:03] Medium front shot: he relaxes, smiles, taps twice over his chest and says, "This one." Hold so the fit is clear.
[00:03–00:06] Slow-motion macro: a fingertip follows the ribbed collar seam; soft raking sunlight reveals the knit texture.
[00:06–00:09] Macro on the sleeve edge and hem stitching; he tugs the hem, lets it fall, and turns sideways to show the drape.
AUDIO: two quiet clicks, then the close rustle of cotton.
```

```
Clip 4: Through the door (9 s)
STATE: the TEE in white, charcoal trousers, white sneakers; black sunglasses in his hand.
[00:00–00:03] He picks up his sunglasses and walks toward a sleek door at the end of the sunlit room; smooth backward track at chest height.
[00:03–00:06] The door slides open with a soft hiss onto a cool white room of six glowing LED panels; a calm synthetic voice says, "Choose your colour."
[00:06–00:09] Side shot: his fingertips hover over the red panel, which brightens as he nears; he glances at his white tee. Hold just before contact.
AUDIO: footsteps, a door hiss, a digital chime; the beat drops out for the final half-second.
```

```
Clip 5: The first touch (7 s)
STATE: the TEE starts white and turns red; charcoal trousers, white sneakers.
[00:00–00:02] Close-up: his index finger touches red; a ripple of light spreads over the panel. Three-quarter view of his palm and torso.
[00:02–00:05] A soft wave of red with a faint glowing edge flows from the nearest sleeve across the chest to the opposite hem, every fold preserved. He lifts his hand; the colour stays.
[00:05–00:07] He pulls the fabric forward between two fingers and smiles; his eyes move to the next panel.
AUDIO: the beat returns on contact, a deep whoosh, a quiet laugh.
```

```
Clip 6: Play the wall (8 s)
STATE: the TEE starts red, then yellow, then green, then violet; charcoal trousers, white sneakers.
[00:00–00:03] Waist-up side track: he taps yellow and a wave turns the tee yellow; one step, he brushes green and it turns green.
[00:03–00:06] He passes blue, touches violet and checks the mirrored strip; tee and reflection turn violet at the same instant.
[00:06–00:08] He steps back toward blue and looks straight at the viewer, as if waiting for a suggestion.
AUDIO: a rising note on each touch; a beat of silence after the look.
```

```
Clip 7: Royal blue (8 s)
STATE: the TEE starts violet and turns royal blue; charcoal trousers, white sneakers.
[00:00–00:02] Close-up to three-quarter: he says, "Royal blue," and presses his open palm to the royal blue panel; face, hand and neckline in one frame.
[00:02–00:05] Every panel in the room shifts to a royal blue glow as a wave of blue crosses the tee. Hold the tee beside the panel for a full second.
[00:05–00:08] He steps away; a slow camera arc shows the shoulder seam, his profile and the hem moving as he walks.
AUDIO: a swell resolving into the chorus.
```

```
Clip 8: The final look (7 s)
STATE: the TEE in royal blue, charcoal trousers, white sneakers, black sunglasses on; ends on the royal blue TEE laid flat.
[00:00–00:03] He puts on the sunglasses and takes a confident runway walk toward camera through the blue-lit room; backward track, the tee centred.
[00:03–00:05] He stops, smiles and swipes the lens again.
[00:05–00:07] Match cut on the neckline to a clean studio shot: the same royal blue TEE laid flat on a warm white surface, seen from above. Hold still.
AUDIO: footfalls, a final swish, one clean chord; the last half-second quiet.
EDIT: tagline "One T-shirt. Infinite possibilities." below the hem, clear of the video controls; brand logo on the still.
```

## Production

### Reference image prompts

Run these in an image model before any video, approve them, and attach them to every clip.

```
REFERENCE 1: MODEL
Photorealistic full-length fashion portrait, 9:16, front view, soft even studio light, plain warm-white background. Indian man in his mid-twenties, athletic build, warm brown skin, short neatly styled black hair with a low fade, short trimmed beard, dark brown eyes, confident easy smile. Wearing a plain white crew-neck cotton T-shirt with a regular fit, charcoal trousers and white sneakers. Visible skin texture. No text, no logos.
```

```
REFERENCE 2: CHARACTER SHEET
The same man as Reference 1, shown three times side by side: front, three-quarter and side profile, in the same white T-shirt, charcoal trousers and white sneakers. Plain warm-white background, even light, photorealistic. No text, no labels.
```

```
REFERENCE 3: WARDROBE SHEET
The same man shown five times side by side, same pose: (1) oversized black T-shirt and olive cargo trousers, (2) sand-coloured linen shirt and cream trousers, (3) denim jacket over a white tee with dark jeans, (4) charcoal two-piece suit with a white shirt, (5) plain white crew-neck T-shirt, charcoal trousers, white sneakers. Plain warm-white background, photorealistic. No text.
```

```
REFERENCE 4: PRODUCT
Overhead photorealistic product shot of a plain crew-neck cotton T-shirt with a regular fit laid flat on a warm white surface, ribbed collar, neat sleeve and hem stitching, visible fine-knit texture, no print, no logo. Make one in white and one in royal blue. Soft even light, 9:16, no text.
```

```
REFERENCE 5: COLOUR WALL
A corridor of six tall panels in a row: red, orange, yellow, green, royal blue, violet, with a vertical mirrored strip after violet and a neutral warm-white end wall. 9:16, photorealistic, no people, no text. Make one version per style: painted panels in warm sunlight (Luxury), glowing LED panels in a white room (Futuristic and the blend), painted walls on a sunny street (Streetwear).
```

### Steps

1. **Lock the references.** Run Reference 1 to 5 and approve them.
2. **Test clip 5 first.** The first colour change shows whether the model keeps the folds, the face and the hand intact. If it fails twice, use the post-production colour method below for all colour clips.
3. **Generate the clips in order,** using each clip’s last frame as the next clip’s start image where the shot continues.
4. **Clip 2 fallback.** If four outfit changes in one clip fall apart, make five separate 2-second shots with a locked camera, the same pose and his feet on the same marks, then cut while his palm covers the lens.
5. **Colour in post (best quality).** Generate clips 5 to 8 with the white tee. Isolate and track the tee, recolour it from the touch point outward, and keep skin, trousers, shadows and wall colours unchanged. Match the reflection in the mirrored strip, and check his fingers frame by frame.
6. **Sound.** 120 BPM track, a swish per swipe, a note per colour touch. Record his lines and the AI voice if the model’s lip-sync or voice isn’t clean.
7. **Edit.** Join and trim to exactly 60 s; add on-screen text, title and tagline cards and the brand logo on the final still.

### Troubleshooting

| Problem in a render | Fix |
| --- | --- |
| His face changes between outfits or clips | Attach Reference 1 and 2; start from the previous clip’s last frame; never reword the MODEL line |
| An outfit swap morphs into a blend of two outfits | Cut while the palm covers the lens, or use the clip 2 fallback |
| The colour change spreads to skin, trousers or the wall | Add “only the T-shirt changes colour” to the beat; otherwise recolour in post |
| The folds or fit change when the colour changes | Keep “every fold preserved”; use the post-production colour method |
| The tee colour doesn’t match the panel | Recolour in post with the panel’s exact colour; hold the comparison frame a full second |
| Text or a logo appears on the tee or the walls | Keep “no print, no logo, no text”; add the brand logo only on the final still |
| Extra fingers or a warped hand on the panel | Simplify the beat to one hand movement; frame closer; regenerate |
| Reflection doesn’t change with the tee | Match the reflection in post, or frame the mirror shot so the reflection is small |
| Lip-sync off on “Royal blue” | Keep the line alone in its beat; regenerate or dub the recorded line |
| The final still doesn’t match the worn tee | Use Reference 4 (royal blue) as the still, and match its colour to clip 7 |

### Edit and delivery specs

| Item | Spec |
| --- | --- |
| File | MP4, H.264, 1080 × 1920, 30 fps, exactly 60 s |
| Audio | AAC stereo, 48 kHz; voice clear above the music; about −14 LUFS overall, a common target for social platforms |
| On-screen text | Inside the safe area, never over the tee’s chest; final line below the hem and clear of the video controls |
| Cover frame | The royal blue tee beside the blue panel in clip 7 |
| File names | `swipe_<style>_v<version>.mp4`, for example `swipe_luxury_v1.mp4` |

### Cutdowns for ads

Paid placements often need shorter versions. Build them from the finished 60-second clips; no new generation needed.

| Version | Clips used (seconds inside each clip) | Story |
| --- | --- | --- |
| 30 s | 1 (0–4), 3 (0–5), 5 (0–7), 7 (0–8), 8 (1–7) | Swipe, pick the tee, first colour, royal blue, product |
| 15 s | 1 (0–4), 5 (0–4), 7 (0–5), 8 (5–7) | Hook swipe, red, royal blue, product |
| 6 s bumper | 7 (0–4), 8 (5–7) | “Royal blue,” the wave, the product |

Cut every version on the beat map’s downbeats, and end each one on the product still with the tagline.

### Claims and labels

- The tee doesn’t really change colour; the effect shows the colours on offer. Show only colours the tee is actually sold in, and add a line such as “Available in 6 colours” on the final still if that is true.
- Match each on-screen colour to the real product, so buyers get what they saw.
- The video is AI-generated. Check whether each platform asks you to label AI-generated content, and check the advertising rules that apply to you (in India, the Advertising Standards Council of India’s code).

### Checklist

- [ ] Same face and body in every clip and every outfit
- [ ] The tee looks identical in fit, collar and stitching in every colour
- [ ] Outfits follow the wardrobe order: black + cargos, linen, denim, suit, back to the white tee
- [ ] Colours follow the script: white, red, yellow, green, violet, royal blue, and each clip matches its STATE line
- [ ] Only the tee changes colour; skin, trousers, shadows and walls stay the same; the colour stays after his hand lifts
- [ ] The reflection changes at the same instant in clip 6
- [ ] Royal blue is held beside the blue panel for a full second in clip 7
- [ ] Every swipe is at the same height and speed, and outfit cuts happen behind the palm
- [ ] No text, prints or logos generated in the video; all text and logos added in the edit
- [ ] Hands and fingers correct on every panel touch; his voice sounds the same in every clip
- [ ] 9:16, 1080 × 1920, 30 fps, exactly 60 s, face and tee inside the safe area, last half-second quiet; cuts land on the beat map; 30 s, 15 s and 6 s cutdowns exported; colours shown match the real product range
