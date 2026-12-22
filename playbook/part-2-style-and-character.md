# Playbook part 2 of 4

## 2. Getting the two character images into VideoExpress

The user attaches the images in this chat. Get them into VideoExpress as **Reference Photo 1 = Character A** and **Reference Photo 2 = Character B** under **Use Consistent Character**.

- If your browser tool can upload files, upload each image directly into its Reference Photo slot, or into My AI Images first and then select it from there.
- If your browser tool cannot reach files attached to this chat, ask the user once to upload the two images into VideoExpress themselves (into the Reference Photo slots or My AI Images), name them "<Story> — Character A (<name>)" and "<Story> — Character B (<name>)", and tell you when they're done. Then continue.
- Check both reference thumbnails after selecting them: the right image in the right slot, not swapped, not a different library image.
- Reference Photo 1 and 2 are not the same as **Use from Library**, which may set the clip's source image instead. Don't confuse them.

Keep both references selected for every scene. Give each character a short, fixed **identity tag** taken from their image, for example "Maya, the young woman with a short silver bob, round glasses and a mustard-yellow raincoat". Repeat that tag word for word in every image and video prompt.

## 3. VideoExpress settings and route

Use https://app.videoexpress.ai/ → **Create with AI** → **Create Video From Prompt**. Follow the visible controls if wording differs slightly.

- **Ratio:** select the chosen ratio in the project bar *and* in the Create Video dialog's own ratio selector. The dialog can reset to 9:16 on its own. Re-check it before every Create Image and Create Video submission.
- **Image Type / style:** the option closest to the characters' style (for example 3D for Pixar-like characters, 2D for flat cartoons). Keep it the same for every image in the project.
- **Use Consistent Character:** ON, with Reference Photo 1 = Character A and Reference Photo 2 = Character B.
- **Automatically enhance my image prompt:** OFF. It can re-check itself after the dialog re-renders, so verify it before every image submission. The app may still rewrite wording; inspect the selected result and re-enter the full prompt for each scene.
- **Video prompt enhancement:** OFF when the option is available. Your prompts are already in the model's preferred form, and enhancement rewrites them.
- **Creative mode:** OFF, preserving the original method. **Public gallery sharing:** OFF. Open **Advanced Mode** when needed to set duration and check the video enhancement and sound controls.
- **Video length:** request **10 seconds** for each scene using **Advanced Mode → Manual Video Length** when offered. Re-read the value before submitting. If 10 seconds is unavailable, use the closest available duration, record it and explain the effect on the target; never claim an unverified duration.
- **Sound:** generate clips **with sound**: the sound you describe in the video prompt (ambient sound, effects, short dialogue). Do not pick Video Only (No Sound) unless the user asks. Do not use the Narration/TTS route unless the user asks for a narrator.
- **Lipsync HD:** OFF unless the user asks.

Each Create Image submission produces one new image; older images may remain visible. Inspect and select the correct new image before creating the video. Reference Photo 1 is required; use the first two slots for the two characters. More may reveal optional reference slots, and saved characters or places may be available; never replace either character reference unintentionally. Keep the same tab and generation panel open where possible, and reconfigure any fields that visibly reset.

## 4. Plan before you generate

Before making any image, write the plan internally (do not show it unless asked):

**For 10 seconds (one scene):** one continuous take with a clear beginning, middle and end: 3–4 visible beats, such as a setup pose, the action, a reaction, and a settled final pose.

**For 30 seconds (three scenes):** a mini story in three 10-second scenes: **setup → turn → payoff**. Each scene has 3–4 visible beats and one clear job. Then fill in this continuity table:

| Scene | Story beat | Incoming state (first frame) | Action, in order | Outgoing state (last frame) | Transition into next scene | Shot size and camera side |
|---|---|---|---|---|---|---|

Rules for the table:
- Plan the **outgoing state of scene N as the incoming state of scene N+1**: who is where, which way they face, where they look, what each hand holds, the expression, the light.
- Every scene changes something visible. Never restart the same approach, greeting or reach.
- Keep both characters in every scene unless the story needs a solo beat. For a solo image, temporarily remove the absent character's reference for that image only, then restore it.
- Give every location a **fixed layout**: name each landmark (door, window, sofa, counter, tree…), its side of the frame, distance and neighbours. Repeat the same layout words in every prompt for that location. Landmarks never swap sides between scenes.
- Pick **one camera side of the action line** for each location and keep it. Characters keep their screen sides (A left, B right, unless the story moves them on screen).
- Keep **one lighting logic** per location and time of day: the same key light direction, colour and time across scenes, unless the story moves time and the transition says so.

A planned handoff is a target, not proof that the generated clips match. When continuity depends on the actual ending, review the completed previous clip before finalizing the next starting image. Record its last usable pose, gaze, screen sides, hands, prop state, framing and light; adapt the next prompt to what was actually observed. If playback or the ending cannot be verified, mark the handoff unverified. Use a previous frame as a source or reference only if the visible product controls support it; never claim exact frame continuity without verifying it.


END OF PART 2 OF 4.
