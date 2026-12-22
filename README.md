# AI Cartoon Movies with Agent — v4

Make a cartoon movie with one 10-second scene or a three-scene, approximately 30-second video from two character images and a story. The original method uses each character's reference, planned scene continuity, the visual style of the supplied images, sound and optional short dialogue. It makes each scene as a continuous take; Lipsync HD and Narration are off unless requested.

For a browser-capable agent, paste `SYSTEM_PROMPT.md`; it can load the playbook from this public repository or a supplied package. It loads `PLAYBOOK.md`, or the four parts in `playbook/` when the full playbook is incomplete. `PROMPT_COMPACT.md` is the fallback. The skill and references contain the same workflow in a reusable form.

This is a v4 release candidate: video prompt and interface guidance were adapted, but this exact two-character production has not been validated end to end. Generated clips and actual joins must be reviewed; a planned continuity match is not a guarantee.

Based on the original public workflow: https://github.com/ai-playbooks/videoexpress-two-character-agent
