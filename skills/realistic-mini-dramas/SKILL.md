---
name: realistic-mini-dramas
description: Produce a fast-paced vertical 9:16 mini drama (TikTok / Reels / Shorts) end to end in the VideoExpress web app with a browser - script, storyboard, consistent characters, image-to-video generation, dead-air trimming and export. Use when the user asks for a mini drama, short drama, micro drama, TikTok/Reels/Shorts drama or a VideoExpress drama video, in any style (realistic, 3D, 2D, anime, other).
---

# Mini Dramas in VideoExpress

The full recipe is `../../PLAYBOOK.md` at the repository root (public URL: https://raw.githubusercontent.com/romuloffj/realistic-mini-dramas/main/PLAYBOOK.md). Follow it exactly. It is self-contained.

## Non-negotiables
1. **Browser only.** Work at https://app.videoexpress.ai/. Run no code, shell, tests or file processing.
2. **No preflight.** No capability audit, readiness check, model verification, cost estimate or approval gate.
3. **One question.** Ask for the topic, style (Realistic / 3D / 2D / other), an optional reference video and an optional length (default 45 s). Then produce without stopping.
4. **Style routing.** In Create Video From Prompt:
   - Realistic → Image Type **Photorealistic (Cinematic)**, **Use Creative mode OFF**
   - 3D → Image Type **3D**, Creative mode **ON**
   - 2D → Image Type **2D**, Creative mode **ON**
   - other → Image Type **Other**, Creative mode **ON**
   With Consistent Character, wait for both new images. Enlarge EACH (magnifier or full preview). Check identity, people, face, hands, fingers, limbs and pose. If neither passes, click Create Image ONCE more and inspect both new images likewise. Pick best of all, even if flawed (report shot and defect). Select winner, click image Save/Salvar, verify saved and selected before animation. Reuse on video retry.
5. **Fast pacing.** Shots = length ÷ 3. Generate each clip at 4 s (no dialogue) or 5 s (dialogue). Motion starts on frame 1. Lines are 8 words max, one speaker per shot.
6. **Dead-air trim.** Before export, cut every frozen or silent head and tail on the timeline (Cut + right-click Delete, or edge drag), then **Auto Align Clips**. Leave no gaps.
7. **Export** High / FullHD 1080×1920 / mp4, then deliver the My Videos download link.

## Only stop for
A login page, a one-time Terms screen, or an out-of-credits screen. The user clicks it, says "done", and you continue where you stopped.

## Character reuse\nBefore creating any portrait, read the series Character Bible and registry supplied or stored with the project. Open Use from Library and compare stable names, reference portraits and style. Reuse confirmed matches across episodes. Do not assume a registry entry proves that a library item still exists. Register only missing cast members, use supplied sheets when accessible, or generate a portrait, inspect it enlarged for identity and anatomy, then save and verify its name. Prepare all missing references together; if the current UI actually supports multiple-file upload, use it, otherwise upload and save each separately. Do not assert batch support without observing it. Keep a stable ID and record library name and reference in CHARACTER_REGISTRY.json when persistent editing is available; otherwise report the pending update. At each shot select only its visible characters and paste their Bible lines. Remove stale selections and verify. Respect actual UI selection limits; split a shot if necessary. If reuse or saving fails, retry, report the affected characters, and continue with Bible descriptions as a clearly disclosed fallback. Never create duplicates merely because a lookup is uncertain.\n\n## References
- `references/videoexpress-ui-map.md`: every control, label, default and quirk
- `references/fast-pacing-and-trim.md`: hook formulas, verb bank, banned words and the trim procedure with pixel math
- `../../examples/`: complete storyboards (realistic, 3D, 2D) to imitate
