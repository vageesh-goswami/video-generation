# The Last Crossing: 60-Second Fantasy Film Prompts

Dec 17, 2026 · @KindleTales

A 60-second photorealistic fantasy film in 14 shots: a gate captain gives up his sword to save a child as an ice warden breaks the last bridge to the fortress. Original characters and world; the original prompt’s camera, light and sound direction kept.

## What changed from the original

The story, shot order, lenses, lighting and sound design are kept. Everything borrowed from an existing franchise is replaced with original designs that don’t share its signature looks.

| Original | Now | Why |
| --- | --- | --- |
| Jon Snow | **Kael Ardent**, gate captain: cropped grey-streaked hair, clean-shaven, dented steel breastplate, deep green wool cloak | Existing character tied to a real actor’s face |
| The Night King | **The Hollow Warden**: white bone mask, hood of frozen black cloth, slate-plate armour | Existing character |
| Longclaw | **Emberline**: broad sword, bronze crossguard, amber stone pommel | Existing named weapon |
| Ice sword | Black ice glaive | Distinct silhouette |
| Winterfell | **Stonehold** | Existing place |
| “Both kings” (Shot 05) | Both fighters | Neither is a king now |
| Shot 04: Mara visible over Jon’s shoulder | Reverse angle over the Warden’s shoulder, so Mara is actually in frame | Fixed a geography error |
| No beats inside shots | Timed beats in every shot | Models place actions better |
| Shots 09–11 overloaded | Shot 09 gains a second (taken from Shot 12), and dense shots get tighter beats; split options given | Less rushing and skipping |
| No reference step | Reference image prompts for every character and the bridge | Faces and costumes hold across 14 clips |

Mara, her mother, both dialogue lines and the title stay as you wrote them.

## Format and shot plan

The film runs exactly 60 seconds at 24 fps (1,440 frames), in a 2.39:1 frame. Generate in 16:9 and crop to 2.39:1 in the edit; every shot keeps the action inside the central widescreen band.

Generate each shot at the nearest length the model allows, then trim to the timecode. On Kling 4.0, Seedance 2.5 or Wan 3.0, generate the exact length. On Veo 3.1 (4, 6 or 8 s), use the “Veo” column.

| Shot | Time | Length | Veo | Title | Emberline | Mara’s scarf | Bridge |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 | 00:00–00:04 | 4 s | 4 s | The crossing | Sheathed | On | Whole |
| 02 | 00:04–00:08 | 4 s | 4 s | Kael turns back | Drawn | On | Whole |
| 03 | 00:08–00:12 | 4 s | 4 s | The Warden arrives | Drawn | On | Whole |
| 04 | 00:12–00:16 | 4 s | 4 s | He sees the gate | Drawn | On | Whole |
| 05 | 00:16–00:21 | 5 s | 6 s | The first clash | Drawn | On | Whole |
| 06 | 00:21–00:25 | 4 s | 4 s | Frost splits the stone | Drawn | On | Cracking |
| 07 | 00:25–00:28 | 3 s | 4 s | Mara falls | Drawn | On | Gap opens |
| 08 | 00:28–00:32 | 4 s | 4 s | One clear swing | Raised | On | Gap |
| 09 | 00:32–00:37 | 5 s | 6 s | Kael drops Emberline | Dropped, sliding | On | Gap |
| 10 | 00:37–00:43 | 6 s | 6 s | The rescue | On the bridge | Falls away | Gap |
| 11 | 00:43–00:48 | 5 s | 6 s | The bridge gives way | Falls with the span | Gone | Collapsing |
| 12 | 00:48–00:53 | 5 s | 6 s | The Warden waits | Gone | Gone | Gone |
| 13 | 00:53–00:56 | 3 s | 4 s | “Did you win?” | Gone, hands empty | Gone | Gone |
| 14 | 00:56–01:00 | 4 s | 4 s | “You made it.” | Gone, hands empty | Gone | Gone |

Each shot prompt opens with a STATE line taken from this table, so the model knows where the sword, the scarf and the bridge are.

## Master header

Paste this word for word above every shot prompt. It carries your original master direction with the new cast and world.

```
MASTER HEADER
STYLE: Photorealistic live-action fantasy film, 24 fps, natural motion blur, framed for a 2.39:1 widescreen crop with all action inside the central band. Looks like footage filmed at night on a full-size stone bridge with live performers, practical torches, physical costumes and restrained visual effects. Every shot plays in real time: people take real steps, shift their weight and react to sounds; boots grip or slide on ice; cloaks lag behind turns; hands make firm contact with props and people. Camera movement reveals real depth between foreground and background. Handheld shots have the small adjustments of an operator finding footing; locked shots stay still; focus changes follow a person or object.
KAEL ARDENT: gate captain in his early forties, cropped dark-brown hair greying at the temples, clean-shaven with a weathered face, a thin old scar through his left eyebrow, brown eyes. Steel-grey quilted gambeson under a dented steel breastplate, a deep green wool cloak with a bronze clasp, brown leather gloves. His sword Emberline: a broad straight steel blade with a bronze crossguard and a round amber stone in the pommel.
THE HOLLOW WARDEN: very tall and gaunt, his face hidden behind a smooth mask of weathered white bone with two narrow eye slits that glow faint cold white, long frost-white hair hanging from a hood of frozen black cloth, armour of overlapping dark slate plates rimed with frost. He carries a long glaive whose blade is black ice with a frosted core. He moves slowly and deliberately.
MARA: a girl of about eight, dark hair in two braids, a worn brown wool coat, a dark red scarf.
MARA'S MOTHER: dark hair pulled back, a dark wool cloak, tired eyes.
GEOGRAPHY: the gate of Stonehold, a stone fortress, stays screen right; refugees move right toward it. The Warden comes from the far bank at screen left. The camera stays on the same side of the bridge. The bridge is narrow, with low stone parapets above a deep ravine.
LIGHT: cold moonlight from high screen left catching snow, armour edges and cracks in the stone; warm amber braziers at the gate lighting the right side of the bridge; local torch flicker on faces and walls. Detail held in dark wool, steel and shaded faces. Skin with pores, wind-reddened patches and slight moisture. Snow and breath move with the wind.
EFFECTS: realistic falling snow, drifting ice dust and fragments with real weight. The Warden's frost makes a brief cold-white reflection on nearby stone and metal, kept local to the action.
SOUND: quiet, natural dialogue with lips synced to the exact words; wind and room tone continuous across cuts.
NEGATIVE: no still images with digital zoom, no frozen bodies, no floating footfalls, no rubbery faces or waxy skin, no changing faces or costumes, no duplicate weapons, no extra fingers, no weapons passing through bodies, no glowing outlines, no large energy blasts, no heavy teal-orange grade, no extreme slow motion, no intertitles, captions, text or watermarks, no gore.
```

## Shots 01–07

```
SHOT 01 | 00:00–00:04 | 4 s | THE CROSSING
STATE: bridge whole; Emberline sheathed at Kael's hip; Mara wearing her red scarf.
CAMERA: high wide establishing shot, 24mm, descending slowly toward the bridge and tilting just enough to keep the ravine in the lower half of the frame; near rock moves across frame faster than the distant gate.
[00:00–00:02] Refugees hurry left to right across the bridge, torches bobbing with each step.
[00:02–00:04] Mara falls two paces behind, her red scarf snapping once in the wind. End with the gate still visible at right and the bridge stretching back into blue darkness at left.
LIGHT: moonlight reveals the ravine rim and the parapet; the gate throws a narrow patch of amber onto the ice; snow passes the lens at several depths.
SOUND: wind rising from below, uneven boots scraping ice, breath, the clatter of a carried bundle.
```

```
SHOT 02 | 00:04–00:08 | 4 s | KAEL TURNS BACK
STATE: bridge whole; Kael draws Emberline in this shot; Mara wearing her red scarf.
CAMERA: waist-height medium tracking shot, 50mm, tracking left alongside Kael as refugees pass him moving right; ease to a stop when he does; finish on his profile with his sword hand visible.
[00:00–00:02] Kael walks left against the crowd and pulls Emberline clear of its scabbard.
[00:02–00:04] He stops; the green cloak settles a beat after his shoulders. He raises his eyes toward screen left.
LIGHT: a refugee's torch sweeps amber across Kael's cheek and moves away; moonlight catches the bare steel; his breath drifts sideways.
SOUND: the crowd's footfalls recede; the scrape of the blade leaving the scabbard comes forward.
```

```
SHOT 03 | 00:08–00:12 | 4 s | THE WARDEN ARRIVES
STATE: bridge whole; Emberline drawn; a fallen soldier's gloved hand half-buried in snow on the stones.
CAMERA: low 35mm angle just above the stones. Begin with the half-buried hand soft in the near foreground; the Warden's boot lands beyond it; tilt smoothly up from the boot and ice glaive to his bone mask.
[00:00–00:02] The Hollow Warden takes one deliberate step out of the snow haze; his slate armour shifts with the step.
[00:02–00:04] Camera tilts to his mask as he stops, glaive hanging at his side. The hand in the foreground stays still.
LIGHT: a cold rim light shows the frost on his hood and the edges of the mask; the eye slits glow faintly, the light contained within them.
SOUND: the wind drops almost to silence; one heavy footstep, then a small crackle of ice.
```

```
SHOT 04 | 00:12–00:16 | 4 s | HE SEES THE GATE
STATE: bridge whole; Emberline drawn; Mara wearing her red scarf, several strides behind Kael, nearer the gate.
CAMERA: 85mm over the Warden's left shoulder, from the established side of the bridge; his frozen hood fills the near left edge. Looking right: Kael in the midground, Mara beyond him, the open amber gate in the distance. Focus starts on the gate, then racks down to the half-buried hand in the lower foreground.
[00:00–00:02] The Warden's mask turns a few degrees, looking past Kael toward the open gate; Mara is visible behind Kael, the red scarf catching a pulse of amber light.
[00:02–00:04] Focus racks down to the half-buried hand; its fingers slowly curl against the stone.
LIGHT: cold blue light holds the Warden's hood in silhouette through the focus change; warm amber in the distance.
SOUND: a fingertip clicks on stone; Mara takes a short, startled breath.
```

```
SHOT 05 | 00:16–00:21 | 5 s | THE FIRST CLASH
STATE: bridge whole; Emberline in Kael's hands; Mara wearing her red scarf.
CAMERA: 35mm side-on medium wide, both fighters visible head to boot, the Warden at left and Kael at right; one small camera jolt when the blades meet.
[00:00–00:02] Emberline and the ice glaive collide once in the centre of the frame; both recoil from the contact.
[00:02–00:04] Kael loses his footing and stumbles right along the parapet, past Mara, ending closer to the gate than she is.
[00:04–00:05] The Warden takes one measured step forward.
LIGHT: a brief cold-white reflection crosses both faces at the moment of contact and vanishes; Kael's boots kick a thin spray of ice across the stone.
SOUND: a bright steel ring with a short echo, boots scraping, the cloak brushing the parapet.
```

```
SHOT 06 | 00:21–00:25 | 4 s | FROST SPLITS THE STONE
STATE: bridge cracking; Emberline in Kael's hand; Mara wearing her red scarf, now between the Warden and Kael.
CAMERA: ground-level 28mm tracking close-up. Start at the blade of the ice glaive at left; move right along the bridge surface, following the frost through the joints of the stones.
[00:00–00:01] The glaive strikes the roadway.
[00:01–00:03] Frost shoots ahead of the camera in branching lines; a fracture opens between Kael and Mara.
[00:03–00:04] A stone at the edge of the fracture shifts downward.
LIGHT: a cold pulse lights loose ice and passing snow from below for a moment; the warm gate light stays visible in the distance; small pieces of mortar drop into the opening.
SOUND: a hard impact turning into a deep stone groan; smaller cracks travelling left to right.
```

```
SHOT 07 | 00:25–00:28 | 3 s | MARA FALLS
STATE: a gap has opened in the bridge; Emberline in Kael's hand; Mara wearing her red scarf.
CAMERA: steep overhead, 35mm, holding both sides of the fracture in one frame with the ravine beneath.
[00:00–00:01] A slab tilts under Mara and she drops out of sight.
[00:01–00:03] She catches the left lip with both hands. Kael stops at the right lip and looks down; the Warden stands a pace behind her on the left. The short distance between Kael's hand and her wrist is easy to read.
LIGHT: amber catches the red scarf above the dark ravine; ice crumbs fall past her into blue haze.
SOUND: a slab grinding loose, Mara's gasp, one piece of ice hitting far below after a delay.
```

## Shots 08–14

```
SHOT 08 | 00:28–00:32 | 4 s | ONE CLEAR SWING
STATE: gap in the bridge; Kael at the right lip raising Emberline; Mara hanging from the left lip, scarf on.
CAMERA: tight 85mm profile of Kael facing left, pushing in a few inches; the Warden soft across the gap; Emberline visible at the edge of frame.
[00:00–00:02] Kael raises Emberline. Across the gap, the Warden's glaive is low.
[00:02–00:03] The scrape of Mara's glove slipping; Kael's eyes drop toward her hands and the raised sword stops.
[00:03–00:04] Hold on his expression.
LIGHT: amber grazes his cheek; cold light reflects up from the ice under his eyes; his breath crosses the light.
SOUND: a single low musical note, the scrape of Mara's glove, Kael's breathing.
```

```
SHOT 09 | 00:32–00:37 | 5 s | KAEL DROPS EMBERLINE
STATE: gap in the bridge; Kael lets go of Emberline in this shot; his hands are empty after it; Mara hanging from the left lip, scarf on.
CAMERA: 50mm low side close-up at the right lip, one continuous move: start on Kael's glove around the hilt, tilt down with the falling sword, then follow his empty hand toward the gap.
[00:00–00:02] Kael opens his fingers. Emberline hits the stones flat and slides toward the fractured centre, the amber pommel catching one glint.
[00:02–00:03] He drops to his knees on the stones and reaches across the gap.
[00:03–00:05] He catches Mara's wrist just as her fingers leave the edge. Hold on his grip taking her weight.
LIGHT: the gap stays blue and dark behind their hands.
SOUND: two distinct steel clatters, Kael's breath on contact, the low note cutting out as he catches her.
```

```
SHOT 10 | 00:37–00:43 | 6 s | THE RESCUE
STATE: gap in the bridge; Emberline lying on the bridge; Kael's hands empty, gripping Mara; her scarf falls away in this shot.
CAMERA: 50mm close side angle. Open on Kael's glove sliding across wet ice under her weight, then tilt up with Mara as he pulls her onto the gate-side stones; the Warden soft across the gap.
[00:00–00:02] Kael braces his forearm on the right lip, his glove sliding on the ice, and brings his second hand in.
[00:02–00:04] Mara's chest clears the ledge; her scarf snags on the broken edge, slips loose and falls, turning once in the wind as it drops into the dark.
[00:04–00:06] Her knees, then both boots, come onto solid stone.
LIGHT: warm light reaches her face as she comes over the ledge; her braids and coat stay the same through the pull.
SOUND: stretched cloth, heavy breathing, a boot scraping the lip, then a deep crack under the bridge.
```

```
SHOT 11 | 00:43–00:48 | 5 s | THE BRIDGE GIVES WAY
STATE: bridge collapsing; Emberline lying on the central span; Kael's hands empty; Mara without her scarf.
CAMERA: locked 24mm wide shot from just outside the gate, on the established side, showing Kael, Mara, the empty centre of the bridge and both banks.
[00:00–00:02] Kael gathers Mara into his arms and starts uphill to the right.
[00:02–00:04] Behind them the central span breaks away in heavy sections, Emberline tumbling with the nearest slab.
[00:04–00:05] Kael and Mara reach the amber light at the gate as the bridge disappears behind them.
LIGHT: large stone sections fall first, then smaller ice fragments and dust; moonlight reveals the dust spreading below the surviving parapets.
SOUND: heavy masonry breaking and falling, the impact echoing up from the ravine, Kael's running footsteps audible over the rumble.
```

```
SHOT 12 | 00:48–00:53 | 5 s | THE WARDEN WAITS
STATE: the central bridge is gone; the Warden stands alone on the far bank.
CAMERA: locked 85mm long shot across the ravine; the Warden on the left, open dark space on the right where the bridge stood.
[00:00–00:02] The Warden stands motionless, facing Stonehold.
[00:02–00:05] Behind him, three gaunt figures in frost-covered rags rise slowly out of the snow haze, one at a time, each movement heavy.
LIGHT: cold moonlight picks out each figure's edges as it rises; the last bridge dust crosses the lower frame and thins.
SOUND: the collapse fades into wind; from the gate behind the camera, Mara's mother calls, "Mara!"
```

```
SHOT 13 | 00:53–00:56 | 3 s | "DID YOU WIN?"
STATE: inside the gate; Kael's hands empty; Mara without her scarf.
CAMERA: 50mm close-up at Mara's eye level; Kael's green cloak soft in the foreground; her eyes in focus.
[00:00–00:01] Kael sets Mara down; she glances at his empty sword hand.
[00:01–00:03] She looks up and asks quietly, "Did you win?" Lips synced to the line; hold her expression for the answer.
LIGHT: warm torchlight on her face; a trace of blue from the open gate edges her hair; melting snow darkens her bare collar.
SOUND: clear, close dialogue; gate chains begin moving under the last word.
```

```
SHOT 14 | 00:56–01:00 | 4 s | "YOU MADE IT."
STATE: inside the gate; Kael's hands empty; Mara without her scarf; her mother approaching.
CAMERA: 50mm medium close-up on Kael with Mara at the edge of frame; a small pan as she runs to her mother; reply and embrace in one continuous shot.
[00:00–00:02] Kael sees Mara's mother approaching, looks back at Mara and says softly, "You made it." Lips synced to the line.
[00:02–00:04] Mara takes two quick steps into her mother's arms; her mother folds both arms around her. Behind them, the descending gate closes off the strip of blue moonlight. Cut to black at 01:00.
LIGHT: warm torchlight stays on the embrace as the blue light disappears.
SOUND: Kael's soft line, two quick footsteps, the rustle of wool, the heavy gate landing on the cut.
```

## Reference image prompts

Run these in an image model before any video, approve them, and attach the right ones to every shot. Faces and costumes drift less across 14 clips when each shot starts from the same references.

```
REFERENCE 1: KAEL ARDENT
Photorealistic character sheet, three views side by side (front, three-quarter, side), night exterior light: cold moonlight from the left, warm torchlight from the right. A gate captain in his early forties, cropped dark-brown hair greying at the temples, clean-shaven weathered face, a thin old scar through his left eyebrow, brown eyes. Steel-grey quilted gambeson under a dented steel breastplate, deep green wool cloak with a bronze clasp, brown leather gloves. Holding a broad straight steel sword with a bronze crossguard and a round amber stone in the pommel. Skin with pores and wind-reddened cheeks. Plain dark background, no text.
```

```
REFERENCE 2: THE HOLLOW WARDEN
Photorealistic practical-costume character sheet, three views side by side, cold moonlight. A very tall gaunt figure, face hidden behind a smooth mask of weathered white bone with two narrow eye slits glowing faint cold white, long frost-white hair hanging from a hood of frozen black cloth, armour of overlapping dark slate plates rimed with frost. Holding a long glaive with a blade of black ice and a frosted core. Plain dark background, no glow beyond the eye slits, no text.
```

```
REFERENCE 3: MARA AND HER MOTHER
Photorealistic portraits side by side, warm torchlight. Left: a girl of about eight, dark hair in two braids, a worn brown wool coat, a dark red scarf. Right: her mother, dark hair pulled back, a dark wool cloak, tired eyes. Natural skin texture, plain dark background, no text.
```

```
REFERENCE 4: THE BRIDGE AND STONEHOLD
Photorealistic wide night view, 16:9. A narrow stone bridge with low parapets over a deep snowy ravine. At the right end, the gate of a stone fortress lit by warm amber braziers; at the left, the far bank fading into blue snow haze. Cold moonlight from high left, falling snow, ice on the stones. No people, no text.
```

## Production notes

### Order of work

1. **Lock the references.** Run Reference 1 to 4 and approve them.
2. **Test Shot 09 first.** It has the hardest physical action (letting go, kneeling, a catch across a gap). If it works, the rest will.
3. **Generate in order,** using the previous shot’s last frame as the start image where the shot continues the same action (05→06, 07→08, 09→10, 10→11, 13→14).
4. **Edit to the timecodes,** crop to 2.39:1, and carry wind and room tone across every cut.

### If a dense shot falls apart

| Shot | Split into | Cut point |
| --- | --- | --- |
| 09 | 09a: hand opens, sword falls and slides (2 s); 09b: he kneels, reaches and catches her wrist (3 s) | On the second steel clatter |
| 10 | 10a: his glove slides, second hand comes in, the scarf falls (4 s); 10b: her knees and boots reach the stone (2 s) | As the scarf leaves frame |
| 11 | 11a: he lifts her and starts uphill (2 s); 11b: the span collapses behind them as they reach the gate (3 s) | On the first heavy crack |

### Troubleshooting

| Problem in a render | Fix |
| --- | --- |
| Kael’s face changes between shots | Attach Reference 1; start from the previous shot’s last frame; never reword the KAEL line |
| The Warden shows a face or a skin texture under the mask | Keep “face hidden behind a smooth mask”; attach Reference 2 |
| Two swords, or the sword is back in his hand after Shot 09 | Keep the STATE line; add “his hands are empty” in the beat |
| The scarf appears after Shot 10 | Keep “Mara without her scarf”; regenerate or paint it out |
| A weapon passes through a body | Simplify the beat to one clear contact; regenerate |
| Frost turns into a big energy blast | Keep “brief, local reflection”; describe the frost as cracks in the stone, not light |
| Hands fail on the catch | Frame tighter on the two hands; regenerate, or use the Shot 09 split |
| Lip-sync misses “Did you win?” or “You made it.” | Keep each line alone in its beat; regenerate or dub the recorded line |
| Screen direction flips (gate on the left) | Repeat the GEOGRAPHY line in the shot; mirror the shot only if nothing reads backwards |

### Checklist

- [ ] Exactly 60 s at 24 fps, cropped to 2.39:1, cut to black at 01:00
- [ ] Same faces and costumes in all 14 shots; the Warden’s mask never shows a face beneath
- [ ] Emberline drawn in Shot 02, dropped in Shot 09, never back in Kael’s hands after that
- [ ] Scarf on until Shot 10, gone from Shot 10 on
- [ ] The gate always screen right, the Warden always from screen left
- [ ] Cold-white frost reflections stay brief and local; no glow beyond the Warden’s eye slits
- [ ] Both dialogue lines synced; “Mara!” heard offscreen in Shot 12
- [ ] No text, captions, watermarks or gore
- [ ] No names, logos or designs borrowed from an existing film, show or game
