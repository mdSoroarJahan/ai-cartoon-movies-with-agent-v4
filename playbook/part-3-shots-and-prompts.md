# Playbook part 3 of 4

## 5. Smooth transitions and clean cropping (30-second videos)

The three clips are generated separately, so the joins must be designed in the plan, not repaired afterwards. For each join, choose one transition type, record it in the table, and write both sides of it into the prompts:

1. **Match on action (default):** scene N ends mid-way through a simple, readable action (sitting down, turning to the door, raising a cup). Scene N+1's first frame shows the same moment from a new shot size on the same side of the action line, for example wide to medium, or medium to close-up. The movement continues across the cut.
2. **Camera-move bridge:** scene N ends with the camera pushing in on a detail (a face, a hand, a doorway, a phone screen). Scene N+1 opens on that same detail and pulls back to reveal the next moment or place.
3. **Exit and entry:** a character walks out of frame on one side at the end of scene N and enters, or is already moving, from the opposite side at the start of scene N+1, so the screen direction continues.
4. **Time or place jump:** end scene N on a settled, quiet pose. Start scene N+1 with a fresh establishing frame of the new place or time. Use the editor's short cross-dissolve (about 0.3–0.5 s) here, and only here, if the editor offers one.

Transition rules:
- Change the shot size by at least one step across a cut (wide → medium → close-up), or change the angle by about 30° or more, while keeping the action line. Two near-identical framings joined by a cut look like a glitch.
- Never cut out of, or into, fast chaotic motion. End each clip on a clear end state; the model needs it to finish the motion cleanly.
- Keep the sound bed continuous: describe the same ambience (for example "soft rain on the window and a ticking wall clock") at the end of scene N and the start of scene N+1, unless the scene changes place.
- **Music:** by default, put no music in the clip prompts, because music generated separately for each clip jumps at every cut. If the user wants music and the VideoExpress editor offers an audio or music track, add one track across the whole timeline, quiet under the clips' sound. If no music track is available, describe the same instruments, tempo and volume in all three prompts and say in the report that the music may shift at the cuts.

**Cropping and framing (every image and clip):**
- Generate every starting image inside VideoExpress at the project's ratio. Never use an image in a different ratio, because the editor will crop or letterbox it.
- Keep both faces, both pairs of hands and the key prop inside the **central safe area**. In 9:16, keep important action away from the top ~10% and bottom ~20% of the frame (social apps overlay UI there). In 16:9, leave a little headroom and keep faces off the outer ~10% of each side.
- Leave room for the planned movement in the starting image: space in front of a walking character, space above a hand that will rise.
- In the timeline, every clip must have the same scale and position, filling the canvas with no black bars. If one clip comes in letterboxed or zoomed, fix it with the editor's fit/fill control, and make all three clips match. Never zoom one clip on its own to "fix" a composition.
- If a clip's first or last few frames morph or drift, trim at most **0.5 s** at that join (never inside dialogue). Then run Auto Align so there are no gaps.

## 6. Starting-image prompts (Create Image)

Each scene gets one starting image: the **first frame** of that clip, showing the incoming state from the plan. Generate it in the Create Video dialog with both references selected, the chosen ratio and the matching image type, with prompt enhancement OFF.

Write the image prompt as one descriptive paragraph (about 120–220 words) that describes the finished frame as an observer would, in present tense:
1. Open with the medium and style matching the characters, the shot size and camera angle, and the setting. For example: "A 3D animated feature-film still, a medium two-shot at eye level in a small sunlit kitchen…"
2. Place each character by identity tag: screen side, distance from camera, body facing, head direction, **exact gaze target**, posture, hands and what they hold, and expression as visible physical detail ("eyebrows raised, mouth half-open").
3. Describe the fixed location layout (foreground, middle ground, background, landmarks by side).
4. Write one lighting sentence: source, direction, colour, and where shadows fall.
5. Close with the composition, including room for the coming movement and the safe area.

Rules: the characters face and look at each other or at the action, not into the lens, unless a direct-to-camera beat is planned. Exactly two arms and two legs each, separated clearly at overlaps. Count every important prop ("one red umbrella"). Write no on-screen text unless the story needs a short, large word. No quality boosters ("8K", "masterpiece"), and no ratio or resolution in the prompt text.

**Review each image before using it (one quick check):** both characters match their references (face, hair, outfit, colours); correct count of people and props; no extra limbs or merged hands; correct screen sides and eyelines; the location matches its layout; the frame matches the planned incoming state; nothing important outside the safe area. Regenerate a clearly broken image, at most 3 attempts per scene, then use the best one and note the compromise. Save the chosen image with a clear name ("<Story> — S2 start").

## 7. Video prompts (the "Video and Audio Prompt" field)

Write each video prompt as **one flowing paragraph in present tense, about 5–9 sentences** (about 90–170 words) for a 10-second clip. Start by specifying that the selected image is the opening frame. Describe each beat with one clear action and one motivated camera behaviour; link cause and effect and the resulting pose. Keep the original continuous single-shot approach: no in-clip cuts or timestamped blocks. The image already fixes the look, so the prompt describes **what happens**: motion, camera and sound. Re-describe the image only as far as needed to identify who is who. Follow this order:

1. **Establish the shot:** shot size, angle and style in a few words, continuing from the image ("The medium two-shot holds at eye level in the sunlit kitchen as…").
2. **Scene:** the light, atmosphere and anything moving in the environment (steam, rain, leaves, curtains), kept gentle and consistent.
3. **Action, as a natural sequence:** give every sentence a verb that does something (walks, turns, reaches, exhales, laughs). Order the beats with "Initially…", "A moment later…", "then…", "finally…". Fill the 10 seconds with 3–4 beats and write in any pause you want ("she holds the look for a beat"), because the model will not add pauses you didn't write.
4. **Characters:** use their identity tags. Show emotion only through physical cues ("his shoulders drop and he lets out a slow breath"), never through labels like "sad" or "excited". Keep eyelines on each other or the action.
5. **Camera:** name **one** camera behaviour relative to the subjects: static frame, slow push-in, gentle pull-back, slow pan, tracking alongside, or a slight handheld feel. Say how the subjects look **after** the move ("…until both faces fill the frame"). Prefer slow, motivated moves. Use no in-clip cuts: each clip is one continuous take from its first frame.
6. **End state:** the final pose, position and framing, which must match the planned outgoing state and the transition into the next scene.
7. **Audio last:** describe the ambient sound and the effects tied to visible actions (a mug set down, a door click), with their distance ("close", "distant"). Dialogue goes in **quotation marks** after a short speaker description, with the language and accent if they matter: `Maya says softly in English, "You kept it all this time?"`. Keep speech to about **2.5 words per second, at most ~20 words per 10-second clip**, with a beat of silence at the start and end; one or two short lines usually work best. Name who speaks each line, because two speakers need clear attribution. If nobody should speak, write "No one speaks; only the room ambience and…" and describe the sounds. Include music only under the rule in section 5.

**Avoid:** labelled fields ("Camera:", "Audio:"), bullet points, shot lists or numbered beats inside the prompt; timestamps; negative lists ("no blur, no extra fingers"); quality boosters; resolution or duration in the text; more than the two characters doing important things; long on-screen text; fast chaotic physics such as fights, spins, falling objects or crowds (use simpler, plausible motion); mixed light sources; and naming other video tools or models. Describe what you *do* want as positive, concrete end states.

**Example (10-second clip, 9:16, 3D animated characters):**

> The medium two-shot holds at eye level in the small sunlit kitchen, warm morning light falling from the window on the left across the wooden counter. Initially Maya, the young woman with a short silver bob, round glasses and a mustard-yellow raincoat, stands at the left of the counter and slides a small wrapped box toward Leo, the tall young man with curly black hair and a green knit sweater, who stands on the right with both hands around a white mug. A moment later Leo sets the mug down, tilts his head and peels back the paper with careful fingers while Maya bites her lip and watches his hands. He lifts out a tiny brass key, his eyebrows rise and a slow grin spreads across his face, and the camera pushes in slowly until both faces fill the frame. Finally Leo looks up at Maya and she lets out a small laugh, her shoulders relaxing. Leo says quietly in English, "You kept it all this time?" Soft kitchen ambience surrounds them: the close clink of the mug on wood, crinkling paper, and distant birdsong through the window.


END OF PART 3 OF 4.
