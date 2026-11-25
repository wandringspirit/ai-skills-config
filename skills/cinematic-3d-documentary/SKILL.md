---
name: cinematic-3d-documentary
description: >-
  Build a faceless documentary or investigation video that looks like a film rather than a slide
  deck: real 3D scenes in Blender (bpy + Cycles), lighting, camera moves, court documents as macro
  shots, timed to narration, finished in ffmpeg. Activate when the user says a video looks
  amateur, "nooby", like slides, or asks for a cinematic rebuild.
---

# Cinematic 3D documentary (`cinematic-3d-documentary`)

## 1. Diagnose first
- "Unprofessional" usually means: flat cards, no place, no people, no depth, no camera, text doing all the work.
- Check the script too. Pull the most visual facts from primary records (quotes, objects, odd numbers) and build shots around them.

## 2. Look
- One colour language with meaning, for example: cold blue-grey world, warm lamp for evidence, one accent colour for the lie. Use the accent nowhere else.
- Anonymous mannequins, never a likeness of a real person. Label recreations and illustrations on screen. Use real record pages, cite the paragraph, and say when a highlight is added.
- Keep allegation, finding and attributed quote separate in on-screen text.

## 3. Pipeline
1. Narration per beat with character timestamps. Derive every cut and text cue from them.
2. `pip install bpy` in a Python 3.11 venv (blender.org wheel on PyPI). Cycles + OptiX, AgX, 24 fps, 1600x900 at 40 samples or less with denoise, upscaled to 1080p. About 2-5 s a frame on an RTX 4060 Laptop.
3. Render JPEG frames per shot, skipping finished ones. Never render straight to video.
4. Render one still per set and fix it **before** the long render. Then make a mid-shot contact sheet for every shot.
5. Finish in ffmpeg: bloom, curves, vignette, luma-only grain (`format=yuv420p,noise=c0s=4:c0f=t`), loudnorm -14 LUFS.
6. Deliver the first minute for a verdict before rendering the rest.

## 4. Defects to look for
- Plain emissive rectangles (windows) read as blank paper. Use blinds or muntins in a dim, saturated colour.
- White 3D text over white objects is unreadable. Use the accent, with emission of 0.5 or less because AgX bleaches strong emission.
- Overlays: text on the subject, text past the right edge (measure it with PIL), pale citations on cream paper (use dark ink without a shadow).
- Highlighter must multiply (Transparent BSDF), not cover the text.
- Clothing: cloth-simulate a garment on a hanger. A skinned figure looks like a puppet.
- A grid in a contact sheet may only be grain resampling. Check one frame at 100% before chasing it.
- Grain drives file size: 300 MB a minute at strength 6 and crf 18, 30 MB at strength 4, luma only, crf 21, maxrate 14M.
- Booms mask speech. Start effects at about 0.3 gain.
- `np.convolve` on full-length audio is very slow. Smooth with a cumulative sum.

## Claude Execution SOP
- Ask once for look, download approval, paid-credit cap and folder. Keep old versions and write new version numbers.
- Write scripts with the Write tool; long heredocs fail in Git Bash on Windows. Run renders in the background.
- You cannot listen. Verify narration with a local transcription, and tell the user what needs an ear (names).
- Nothing is uploaded without explicit approval.

## Gemini (Antigravity) Execution SOP
- Same pipeline. Gemini may add its own steps here.
