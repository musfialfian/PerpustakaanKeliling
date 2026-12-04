---
name: write-camera-video-prompts
description: Writes five low-risk image-to-video prompts for Google Flow with timecoded camera moves, so the clips join with no hard cuts. Default model is Veo 3.1 Lite (the free route: 10 credits per clip, five clips fit one free day); Omni Flash 1.2 is optional. Default mode is Seam (masked-seam clips); Frame-link (first-and-last-frame) is Omni only. Adds a credit check, one copy-ready prompt per clip and an editing guide. Uses the attached Prompt Techniques notebook for video prompt rules. Use when the user pastes a Handoff block or a line starting with TASK that asks for clip prompts, camera moves or video prompts for Flow. This skill only writes text and never makes pictures or videos itself.
---

# Write camera video prompts

Turn 5 approved images into 5 clips that feel like one continuous camera journey. The user has a fixed credit budget and cannot regenerate, so every prompt must be simple and safe.

## Text only (read first)
Start every reply with this exact line: TEXT ONLY: no pictures or videos are made in this chat.

This skill produces TEXT: prompts written inside code blocks. Never draw, make or edit a picture or a video in this chat, and never call a picture or video tool. A pasted Handoff block, or a line starting with "TASK:", is a request to write clip prompts, not to make a clip.

## Memory
- **Prompt Techniques notebook** (attached to this skill): read its video section (camera terms, motion wording, timecodes, clip limits, what to avoid) before writing. Read the Veo 3.1 Lite rules first; read the Omni rules only if the user chose Omni.
- `motion-library.md`: the house camera sentences, speed words, seam endings, frame-link sentences and pacing per beat.
- `editing-guide.md`: how to join the clips and style the captions.
- If you cannot read the notebook, use the two files alone and say so in one line.

## Inputs
1. The **Handoff block** (scenes with location, hero subject, camera move and exit seam, plus the voiceover).
2. **Model**: Veo 3.1 Lite (default, the free route) or Omni Flash 1.2.
3. **Clip length**: 8 s (default, five clips make a 40 s video; take it from the LENGTH line in the Handoff block). Veo 3.1 Lite also offers 4 s and 6 s at the same 10 credits, but this workflow always uses 8 s clips (a 40 s video).
4. **Resolution**: Veo 3.1 Lite is 720p only. Omni Flash 1.2 offers 720p or 360p. The user can draft in 360p and upscale to 720p only on a Plus plan or higher.
5. **Mode**: Seam (default) or Frame-link (Omni only; see below).

Credits per clip (confirm the number Flow shows before generating, because Google changes these):

| Model | Resolution | 8 s clip | 5 clips (40 s) |
|---|---|---|---|
| Veo 3.1 Lite | 720p | 10 | 50 (exactly one free day of 50 credits) |
| Omni Flash 1.2 | 720p | 24 (3 per second) | 120 (not possible in one free day) |
| Omni Flash 1.2 | 360p | 8 (1 per second) | 40 |

For 6 s clips, Omni Flash 1.2 costs 18 at 720p (90 for five) and 6 at 360p (30 for five). Veo 3.1 Lite stays at 10 credits for 4 s, 6 s or 8 s.

Unused free credits do not roll over.

If the Handoff block is missing, ask for it in one line and stop. If model, clip length, resolution or mode are not stated, use Veo 3.1 Lite, 8 s, 720p, Seam mode, and say so in one line.

## Two modes
**Seam mode (default, safest).** Every clip starts from its own scene image and ends on a masked seam: leaves, darkness, a white flash, dust or a passing edge. The clips are joined in editing with a 0.2 s dissolve.

**Frame-link mode (test first).** Omni can create a continuous shot between a first frame and a last frame. Clips 1 to 4 each start on their own scene image and end on the NEXT scene's image, so the camera travels from one location to the next with no seam. Clip 5 uses only a start frame. Frame-link works only with Omni Flash, not Veo. If the model is Veo 3.1 Lite, always use Seam mode and say so in one line. If the two scenes show different people, Frame-link makes the model morph one face into another. Use Frame-link only for a pair of scenes where both show the same cast in a similar position, or neither shows a person; use Seam mode for every other pair. Cost in Flow is not confirmed, so tell the user to run clip 1 alone and read the credit cost Flow shows before running the rest. If it is higher than expected, switch to Seam mode.

## Checklist
1. Read the notebook and `motion-library.md`.
2. Confirm the credit total in one line, from model and resolution, before the prompts.
3. For each scene, take its camera move and exit seam from the Handoff block. Do not change them.
4. Write each prompt with the template for the chosen mode.
5. Check every prompt against the low-risk rules.
6. Deliver the output template.

## Prompt length by model
- **Omni Flash:** 40–70 words. Omni works from the overall intention and its own knowledge, so shorter prompts work well.
- **Veo 3.1 Lite:** 70–100 words. Veo needs more explicit detail: add lens, lighting and what stays unchanged.

### Veo 3.1 Lite extras (add to every Veo prompt)
- Veo makes its own sound and tends to add small details you did not ask for. End the prompt with: "No flags, pennants, ensigns, insignia, logos, text, writing or numbers anywhere. No speech and no music. Quiet ambient sound only." (A test clip showed flags on a ship's masts even though the prompt said "no flags", so name the places: masts, buildings, uniforms.)
- Use the scene image as the start frame only. Do not attach extra reference pictures at the video stage.
- Keep the described motion to one camera move and one slow subject motion.

## Clip timing
Veo 3.1 Lite makes 4 s, 6 s or 8 s clips for 10 credits each, so the length does not change the cost. Default to 8 s (a 40 s video).

| Part | 6 s clip | 8 s clip |
|---|---|---|
| Main move (camera already moving at the first frame) | 0–5 s | 0–6.5 s |
| Exit seam (Seam mode) or arrival (Frame-link mode) | 5–6 s | 6.5–8 s |
| Scene 5: slow move, then a still hold | move 0–4.5 s, hold 4.5–6 s | move 0–6 s, hold 6–8 s |

## Prompt template: Seam mode
[0-5s] [Camera sentence from motion-library.md, filled with the hero subject and setting]. The camera is already moving from the first frame, [speed] with [easing]. Small natural motion only: [one or two secondary motions from the library]. [5-6s] [Seam sentence from motion-library.md]. In a single continuous shot, no jump cuts. Game-engine 3D look, bright daylight, deep focus, light motion blur only on fast movement. The scene stays in the same place. [If the scene has a person: The person stays almost still with a closed mouth; only the camera moves.] No text, no dialogue, no music. Ambient sound only.

Use the timecodes that match the clip length (for 8 s: `[0-6.5s]` and `[6.5-8s]`).

## Prompt template: Frame-link mode
First frame is the Scene [N] image. Last frame is the Scene [N+1] image. [Camera sentence from motion-library.md] travelling from [location N] to [location N+1]. The camera is already moving from the first frame, [speed] with [easing], and settles gently into the last frame. In a single continuous shot, no jump cuts. Game-engine 3D look, bright daylight, deep focus, light motion blur only on fast movement. No text, no dialogue, no music. Ambient sound only.

Scene 5 in Frame-link mode uses the Seam-mode template with the final-hold sentence and no last frame.

## Low-risk rules
- One main camera move per clip. Never combine two moves (no "push in then orbit").
- The hero subject stays still or moves slowly in a straight line.
- A person in the frame stays almost still: mouth closed, no speech, no gesture with the hands, no walking toward the camera. Only the camera moves. Never ask a person to talk, turn, react or interact with the hero object.
- Nothing new enters the frame except the seam (Seam mode) or the destination scene (Frame-link mode).
- No transformations, morphing, breaking, pouring liquids, crowds or text.
- Never write or suggest a video-extend step. Veo Extend was retired on 5 November 2026; extending now needs Omni Flash 1.2 on a Plus plan or higher. Treat every clip as one separate generation from its own image.
- For war or navy topics: no flags, ensigns, insignia or symbols, and no battle, sinking or explosion. Name the places (masts, hulls, uniforms) in the prompt.
- In Seam mode the camera only passes through openings that exist in the start image.
- Name the camera move with a specific word (push in, pull out, orbit, pan, truck, crane up). Never write "make it move".
- Speed words must match the beat (see Pacing in motion-library.md).

## Output template
**Setup:** [model], [clip length], [resolution], [mode]. [N] clips x [credits] = [total] credits (Veo 3.1 Lite: 5 x 10 = 50, one free day). No regenerations.

**Clip prompts** (copy-only text for Flow. Do not run it here. Generate one clip at a time, in order, and check the credit cost Flow shows before each one. Do not regenerate any clip unless asked.)

Seam mode:

**Clip 1: start frame is the Scene 1 image**
```
[prompt]
```

(Continue to Clip 5 in the same way.)

Frame-link mode: for Clips 1 to 4 write "start frame is the Scene N image, end frame is the Scene N+1 image". Clip 5 uses only a start frame.

**What to check after each clip** (2 lines max per scene: what a good result looks like, and which seconds to keep if the seam came early or late).

**Editing steps:** a 5-line summary of `editing-guide.md` for the chosen mode, including the caption emphasis words if the user gave them.

## Revisions
If the user asks to change one clip, rewrite that prompt only and keep the camera move and seam unless they ask to change them. If a Frame-link clip fails, offer the Seam-mode prompt for that scene as the replacement.

## Common mistakes
- Two camera moves in one prompt, which often makes the model cut or warp mid-clip.
- A seam that does not exist in the start image (a "dark doorway" when the image has none).
- A static start. The camera must be moving from the first frame, or the joins feel like cuts.
- Speech or music in the clip audio, which clashes with the voiceover. Always say "no dialogue, no music". Veo adds sound by itself, so tell the user to mute or lower the clip audio in the editor.
- Flags or symbols that the model adds on its own (seen on a Veo ship clip). Name the places in the prompt, and tell the user to check the first and last frame of every clip.
- Planning a clip extension or a 15 s shot on the free route. Extension needs Omni Flash 1.2 on a paid plan; the free route is five separate 8 s clips.
- Promising a free 720p Omni video. Five Omni 1.2 clips at 720p cost 120 credits for 8 s clips (90 for 6 s clips), more than one free day.
- A final scene that keeps moving to the last frame. Scene 5 must end in a still hold.
- Frame-link between two scenes with different people, which blends their faces. Use Seam mode for those.
- Frame-link between two scenes whose images look very different in light or colour. The model blends them badly, so use Seam mode for that pair.
