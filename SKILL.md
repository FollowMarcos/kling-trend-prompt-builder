---
name: kling-trend-prompt-builder
description: Use when turning a user's idea into a video-generation prompt built like the Kling 4.5 community trend prompts (labeled sections, timed shots, designed first frame, camera specs, physics, lighting lock, audio, positive constraints), in any art style, asking for any necessary details the idea leaves out.
---

# Kling-style prompt builder

Turns a user's idea into a video-generation prompt built the way the Kling 4.5 community trend prompts are built: labeled sections, exact timing, a designed first frame, camera specs, the scene's gimmick, a lighting lock, designed audio, and continuity locks. It works for any art style.

The full template, with what goes in each section, is in `references/build-pattern.md`. Read it before writing a prompt.

## 1. Read the idea
Collect everything the user gave: text, reference images, reference videos, earlier prompts. Pull out whatever is already decided. Never ask for something the user already provided.

## 2. Check the necessary details
These are necessary:
- **Premise:** what happens, and how it ends.
- **Duration:** in seconds.
- **Art style:** the look itself (medium, line, shading, palette, era or reference). If the user only says a broad word like "anime", that is enough to proceed; expand it into a concrete description.
- **Characters:** who is in the scene. For each one, either a description or a reference image slot. If a character comes from a reference image, do not ask for its looks.
- **Location:** where it happens.

These can take a default, stated in one short line when delivering:
- **Aspect ratio:** default 16:9.
- **Dialogue:** default no dialogue, only sound effects, ambience and music, unless the idea implies speech.
- **Dialogue language:** if there is dialogue and no language is given, default to the language the user writes in, and say so.
- **Reference slots:** none unless the user names them.

If any necessary detail is missing and cannot be inferred from what the user gave, ask for all the missing ones together in one short message, and do not write the prompt yet. Do not invent a premise, duration, style, cast or location the user did not give or clearly imply. If the user answers only some of them, ask again only for what is still missing.

## 3. Find the gimmick
Identify the one clear rule, power, twist or visual device of the idea (for example a shadow that fights on its own, sound drawn as light, a coin flip). State it in SCENE CONTEXT and give it rules in PHYSICS. If the idea has no gimmick, use its central action instead; do not force one.

## 4. Plan the timing
- Split the duration into timed beats, usually 2 to 6 seconds each, shorter for fast inserts.
- The beats start at 0:00, have no gaps or overlaps, and end exactly at the duration.
- Open with a hook: the action is already underway in the first frame.
- Vary shot sizes and angles. Put a short held, silent beat just before the climax when it suits the idea.
- Give each spoken line enough time, and never rush it.
- Lock screen direction and the characters' sides.

## 5. Write the prompt
Use the labeled template in `references/build-pattern.md`, in this order:

SCENE CONTEXT, CHARACTERS, LOCATION MAP, FIRST FRAME, OPTICS, CAMERA LIFE, SHOTS, PHYSICS, LIGHTING, AUDIO, STYLE, QUALITY, POSITIVE CONSTRAINTS.

Rules:
- Describe the art style directly in STYLE. Never write "in the style of the reference video" or point back to a source video for the look.
- A character with a reference image is referred to only by its slot (for example "@image1"), with no description of appearance, name or gender unless the user gives them. Say to keep its look exactly as in the image in every shot.
- When characters stand on the ground, say their feet rest on the surface, never sunk into or below it.
- Keep dialogue in the language decided in step 2, written inside the beat where it is spoken.
- Write constraints as positive locks: what must hold in every frame.
- Adapt CAMERA LIFE to the scene: energetic handheld language for action, calmer language for quiet scenes.
- Use another build style from the reference only if the user asks for it.

## 6. Deliver
- Send the full prompt in one code block.
- Under it, give the settings: mode (text-to-video, image-to-video or reference-to-video), duration, resolution, aspect ratio, audio on or off, and reference slots in upload order.
- If there is dialogue that is not in the user's language, give a one-line meaning of each line.
- Mention any defaults you chose in one short line.
- When revising, send the full revised prompt, never a diff, and say in one line what changed.
