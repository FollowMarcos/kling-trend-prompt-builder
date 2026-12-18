# Build pattern reference

This is the labeled template used by most of the community prompts (the "SCENE CONTEXT" family). Headings are written in capitals on their own line, with a blank line before the content.

## Section order

1. SCENE CONTEXT
2. STYLE (some prompts put STYLE here, right after SCENE CONTEXT; others put it near the end, before QUALITY. Either position is fine; near the end is the most common.)
3. CHARACTERS
4. LOCATION MAP
5. FIRST FRAME (with a COMPOSITION line)
6. OPTICS
7. CAMERA LIFE (or CAMERA AND FRAMING)
8. SHOTS
9. PHYSICS
10. LIGHTING
11. AUDIO
12. STYLE (if not placed earlier)
13. QUALITY
14. POSITIVE CONSTRAINTS

Optional sections seen in the set:
- RULE: one sentence stating a special visual or story rule (e.g. "when the white lamps die, a red emergency strobe pulses twice a second").
- GEOGRAPHY LOCK / screen-direction lock: who is on which side of the frame and which way the action travels.
- SOUND VIEW or another named alternate view, when the idea has one.

## What goes in each section

SCENE CONTEXT
- One paragraph: "<N>-second <medium and art style in a few words> <kind of scene> in <location>: <premise in one or two sentences, including the core gimmick or rule>."
- "Exactly <N> characters: <NAMES>." when the cast is fixed.
- "Tone: <two or three adjectives, often a turn such as 'quiet confidence, then absolute scale'>."

STYLE
- Describe the actual look directly: medium (hand-drawn 2D, ink, watercolour, 3D...), linework (weight, variation), shading (number of tones, hard edges or gradients), palette (named colours), backgrounds (painted, gouache, ink-wash), effects (how fire, smoke, energy, debris are drawn), motion (on twos, bursts on ones, smears, held poses), texture.
- Never define the style by pointing at a reference video or another work the generator cannot see. If a reference image supplies the style, the prompt may say the style comes from that image only if the user wants that; otherwise describe it.

CHARACTERS
- One entry per character: NAME IN CAPITALS: role, approximate age, build, hair, face, clothing, props, powers, and how they move or fight when relevant.
- A character whose look comes from a reference image is NOT described. Refer to it only by its slot (e.g. "@image1") and say to keep its face, hair, clothing and proportions exactly as in that image.

LOCATION MAP
- Layout, key props, surfaces, weather, time of day, light sources, and where each character starts. Include scale when it matters.

FIRST FRAME
- COMPOSITION: the message is <what the first image communicates>. Camera at <height in metres>, <FOV in degrees>, tilted <degrees>. <Where the big mass, medium mass and small details sit, using thirds and diagonals>. Lit pocket: <the brightest or most readable spot>. Contrast pair: <e.g. big vs small, hide vs show, angular vs curved>.

OPTICS
- Assign a field of view to each kind of shot, e.g. "Ground-level upshots at 100� to 107�. Fight tracking at 63� and 84�. Macro at 47�."

CAMERA LIFE
- Describe the camera as a physical presence: handheld or locked, jolts on impact, whip pans, crash zooms, focus pulls, lens getting hit by debris or water. Say when the camera holds perfectly still (usually impact frames or the silent beat). Calm or quiet scenes get calmer camera language.

SHOTS
- Timed beats: "0:00-0:03 Camera <position/move>. <Action, staging, lighting detail>."
- Time ranges start at 0:00, follow each other with no gaps or overlaps, and end exactly at the duration.
- Each beat starts with the camera, then the action, and keeps screen direction consistent.
- Impacts may use impact frames (flat two-colour silhouettes, negatives).
- Put a short held beat of "total silence" just before the climax when it suits the idea.
- Dialogue goes inside the beat where it is spoken: "<NAME> says in <language>: ?<line>?" (or quotes for non-Japanese lines), with the delivery.
- End on a clear final image, often a held pose or a pull-back.

PHYSICS
- The rules of the scene's gimmick and of materials: how the power behaves, how things break, weight, follow-through of hair and cloth.

LIGHTING
- "Lock: <key light sources, direction, colour contrast, and how the light changes across the scene>."

AUDIO
- Music: one specific instrument or ensemble, or no music; how it builds; where it drops to silence.
- Sound effects tied to beats, ambience, voices, and the language of any dialogue.

QUALITY
- Resolution (e.g. 4K or 1080P), stable faces, hair and outfits, well-drawn hands, consistent colours and screen direction, readable action, style held in every shot.

POSITIVE CONSTRAINTS
- Written as things that must hold, e.g.:
  - The first two seconds are a complete hook: the action is already underway in the first frame.
  - The drawing style described in STYLE is held in every single frame.
  - Every frame is asymmetric: the subject sits on a third, the action line runs on a diagonal.
  - Each character keeps exactly the described look (or the look of its reference image) in every shot; damage only accumulates.
  - Consistent screen direction.
  - All signs, screens and labels show abstract colour blocks and simple pictograms.
  - Every spoken line is in <language>.
  - Shots are joined by hard cuts unless a move is described as continuous.
  - No subtitles, no on-screen text, no logos or watermarks.

## Other build styles in the set (use only if the user asks)

- Style-first shot list: STYLE, CHARACTERS, LOCATION, optional GEOGRAPHY LOCK, timed beats, AUDIO.
- Prose shot list: opening intent paragraph, prose character descriptions, numbered titled shots, an animation-and-editing paragraph, a film-look paragraph.
- Deep style bible: one long style section split into linework, colour, backgrounds, effects, motion, camera and texture, then location, characters, sound and timeline.
