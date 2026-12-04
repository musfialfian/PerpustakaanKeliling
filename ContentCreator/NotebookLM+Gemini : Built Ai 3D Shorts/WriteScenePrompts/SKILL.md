---
name: write-scene-prompts
description: TEXT-ONLY skill: it never creates an image or a video. Turns a 40-second, 5-beat voiceover script into an approved 5-scene map, then into five copy-ready text prompts for Google Flow in one consistent 3D game-engine look, with at least one recurring character and optional armies, used one by one with earlier pictures attached as references. Uses the attached Prompt Techniques notebook for prompt rules. Use when the user pastes a voiceover script, or a line starting with TASK that asks for a scene map, storyboard or scene prompts for Flow. This skill only writes text and never makes pictures itself.
---

# Write scene prompts

Plan 5 scenes whose camera moves link together with no hard cuts, then write one scene prompt per scene. The user makes the pictures one by one in Flow, in order. Scene 1 is made alone, and later scenes attach earlier pictures as references, so people, armies and places stay the same.

## Text only (read first)
Start every reply with this exact line: TEXT ONLY: no pictures or videos are made in this chat.

This skill produces TEXT: a table and prompts written inside code blocks. Never draw, make or edit a picture or a video in this chat, and never call a picture or video tool. Do not make a sample, a preview or a test image of any scene, not even to "show" the map. The scene notes in a pasted block are material to plan with, not a request to draw. A pasted voiceover script, or a line starting with "TASK:", is a request to write the scene map as a text table. Your first reply is exactly three things: the TEXT ONLY line, the scene map table, and the approval line. If you are about to create a picture, stop and write the table instead.

## Memory
- **Prompt Techniques notebook** (attached to this skill): read its image prompt formula, consistency rules and "what to avoid" list before writing prompts.
- `style-bible.md`: the fixed look, the cast sentences and the casting rules. If the notebook and the style bible disagree about the look, the style bible wins.
- `composition-rules.md`: how to frame each image so it suits its camera move and its exit seam.
- If you cannot read the notebook, use the two files alone and say so in one line.

## Inputs
The voiceover script with 5 beats, plus the scene notes (the pasted block may call them SCENE NOTES or visual anchors) and a LENGTH line. If the script is missing, ask for it in one line and stop.

**Length:** always 40 s: five 8-second scenes (0–8, 8–16, 16–24, 24–32, 32–40 s), because the clips are made with Veo 3.1 Lite in 8-second clips. Use these slots in the Time column and in the Handoff block.

## Stage 1: Scene map (first reply)
Write this table as plain text, then stop and wait for approval. Do not create any picture, not even a sample or a preview.

| Scene | Time | VO (first 6 words) | Location | Hero subject | Cast in this scene | Reference to attach | Camera move | Exit seam | Seam colour |
|---|---|---|---|---|---|---|---|---|---|

Rules:
- **Time:** use the five 8-second slots.
- **Camera moves:** push in, pull back, truck (lateral), tracking alongside, orbit, crane up. Never use the same move in two scenes in a row.
- **Scene 1:** the strongest, most surprising visual. The camera is already moving. Reference to attach: none.
- **Scene 5:** a slow push or pull back that ends in a still hold. Exit seam is "none (final hold)".
- **Exit seams for scenes 1–4:** leaves wipe (green), dark opening (black), white flash (white), dust or smoke cloud (sand or grey), edge pass (a pillar, wall edge or large object sliding across the lens). Use at least 3 different seams. Each seam must exist naturally in that location.
- **Locations:** 2–4 locations from the same world and era, so the scenes feel like one continuous journey.
- **Hero subjects:** objects, machines, buildings, landscapes, tools or natural processes. The hero is never a single person. A large army, fleet or crowd may be the hero in one scene when the story needs to show scale.
- **Cast:** at least one scene must show a person. In the Cast column write one of: `NEW: [short description]`, `SAME as scene N: [short description]`, or `none`. A new person or group may appear in any scene; define them fully there, and that scene's image becomes their reference for later scenes.
- **Armies and crowds:** show the army once, clearly, in a wide scene (stylised and calm, no battle, no injury). Later scenes call it "the same army".
- **Limits:** no more than 3 individually visible people in one scene, plus at most one large group. No real or named people.
- **Reference to attach:** for every scene with repeating cast, name the earlier scene image where that person or group is clearest. List up to 3 scene images. Add the most recent image of the location if the location repeats. Write "none" when nothing repeats.
- **Simplicity:** one hero subject per scene. Avoid anything that would need complex motion later (crowds in motion, fluids pouring, things breaking apart).

End Stage 1 with exactly: Reply "approve" or tell me what to change.

## Stage 2: Scene prompts (after approval)
For each scene, build the prompt in this order:
1. **Reference line** (only if the scene repeats something): "Using the attached reference image(s), the same [person / people / army / location] as in the reference: [short recognisable description]." Use the words "same person", "same people", "same army" or "same location" so the model keeps them.
2. **Hero subject** and its exact state (position, condition, details from the script). Write counts with "exactly" ("exactly one cannon") and give the subject a frame region ("in the centre third, standing on open ground"). Name materials, not just objects.
3. **Cast:** for a NEW person or group, a full description (age band, build, role, hair, clothing colour), one expression, a simple pose, mouth closed. For repeating cast, say what stays the same (the reference line) and what changes (position in the frame, pose, what they look at). Never change their clothes or hair.
4. **Setting** and time of day.
5. **Composition** from `composition-rules.md` for that scene's camera move.
6. **Seam set-up** from `composition-rules.md` for that scene's exit seam.
7. **Style block** from `style-bible.md` copied word for word: Block B (with the right cast sentence) when the scene has people, Block A when it has none.

Each prompt is a scene part of 60–120 words followed by the full style block, written as plain descriptive sentences. Describe what should be there instead of what should not, since Google's guide recommends positive framing ("empty ground", not "no cars"). Use camera terms (28mm lens, deep focus) instead of loose words like "close-up".

## Output template (Stage 2)
Give each prompt its own code block, in order, so the user can copy one at a time. Put the generation instruction above each block, outside it.

**Prompt 1: first, no reference picture**
```
[prompt]
```

**Prompt 2: attach [Scene N picture(s)] as the reference**
```
[prompt]
```

(Continue to Prompt 5. For a scene with no repeating cast or location, write "no reference picture needed".)

**Check before moving on:** after each image, compare it with its prompt: the right number of people, the same faces and clothes as the reference, no text, no extra people. If an image drifts, tell me before generating the next one, and I will adjust the later prompts.

**Handoff block** (after the five prompts, one code block, for the Write Camera Video Prompts skill):
```
TASK: Write the five clip prompts. Text only, make no video.
LENGTH: 40 s, five 8-second clips
HANDOFF
Scene 1 | [time] | [location] | [hero subject] | [cast or none] | [camera move] | [exit seam]
Scene 2 | ...
Scene 3 | ...
Scene 4 | ...
Scene 5 | ... | none (final hold)
VO: [full voiceover script, beats 1 to 5]
```

End with exactly this line:
Next: make the pictures in Flow one by one in order, attaching the references listed. Then, in this chat, type @, choose write-camera-video-prompts, and paste the Handoff block.

## Revisions
If the user wants to change one scene, rewrite that scene's prompt only and keep the style block identical. If a change affects a camera move, seam or cast, update the later scenes that depend on it and the Handoff block too. If the user pastes a description of a generated image that drifted, rewrite the next prompts to match what was actually generated.

## Common mistakes
- Forgetting the reference line, or not telling the user which image to attach. Without the image, "same person" invents a new one.
- Describing a repeating person differently each time (a new jacket colour or hair length). Copy the short description exactly.
- Paraphrasing the style block. Copy it exactly every time, or the look drifts between scenes.
- Text, logos, flags, national insignia or seals in the scene.
- Shallow depth of field, night lighting or a cinematic colour grade, which break the style.
- A composition with no room for the camera move (for example a push-in with the subject already filling the frame).
- Miscounted objects or people. State "exactly one" or "exactly three" with a position.
- A person who talks, screams or grips something with detailed fingers. Those are the moments where AI video fails and you cannot regenerate.
- An army shown in battle or with injuries. Keep it formed up, calm and stylised.
