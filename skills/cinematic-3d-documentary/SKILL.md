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
- **Avoid the "AI-made" look.** Owners reject it at once. Its signs: egg-head mannequins, endless crowds of identical figures, tunnels of floating UI cards, a pen signing a fake contract, glowing Bebas Neue, heavy bloom. They are stock-3D metaphors with nothing real in them.
- Build on real material, as newsroom investigations do (Bloomberg Originals, NYT Visual Investigations): licensed photos of the actual places (Wikimedia Commons CC BY/BY-SA, credited on screen and in a credits CSV), the real record pages, and precise data graphics instead of metaphors. Examples: one dot per 1,000 people; masked rows with the fields the filing lists, counting to the exact figure.
- Editorial type: a serif plus a mono (IBM Plex Serif and Mono), small tracked mono datelines and citations, a left grid at 120 px. Reveal quotes word by word from the narration timestamps. No glow.
- Grade photos into one look: desaturate, keep the accent hue, soft shoulder, cool shadows. Add a dark scrim behind text. Slow, eased moves of 10-15 %, via PIL affine on a 2880 px copy so motion stays smooth.
- Keep 3D only where it adds something real, such as macro shots of the actual court page.
- One colour language with meaning, for example: cold blue-grey world, warm lamp for evidence, one accent colour for the lie. Use the accent nowhere else.
- Anonymous mannequins, never a likeness of a real person. Label recreations and illustrations on screen. Use real record pages, cite the paragraph, and say when a highlight is added.
- Keep allegation, finding and attributed quote separate in on-screen text.

## 2b. Hook (cold open) for retention
- Don't start with a scene-setting dateline. In the first 10 s give the stakes plus the paradox, e.g. "the biggest bank paid $175M for 4M customers… the bank checked… they were invented in days".
- Then the single best moment from the record (a quote), word-synced.
- Then 3-4 rapid teasers of later beats, each on a fresh cut every 2-4 s. Each is a stand-alone curiosity gap ("a professor she called her genius", "a list bought for 2.3 cents a name"). This opens loops the viewer must stay to close.
- State the outcome (verdict, sentence) to make the stakes real, then the title, then go straight into chapter one. Keep it to about 60-90 s.
- Reuse existing narration takes where the words fit, and record only the new lines, to save credits. Derive every cut from the alignment timestamps (a `plan` step that writes cut and cue times to JSON).
- Text over photos: add a local dark band behind each text block, not only a side scrim. Secondary lines on a grey photo need the main ink colour, not grey.

## 2c. Main body (after the hook)
- Structure it as parts with short chapter cards ("PART TWO / Five days in August", about 2.6 s, a music dip and a low boom). Each card is a fresh start that resets attention.
- Change the picture every 3-8 s. A long beat stays alive through staged reveals inside one shot (cue every line, number or bar from the narration timestamps).
- Recurring devices help viewers keep track: a day strip (SUN 1 … SUN 8) for a week-long sequence, the same dot scale (1 dot = 1,000 or 100 people) for every count, and bars on one shared scale.
- Record pages can be 2D instead of Blender, which is much faster. Render the PDF page with pymupdf at 4x and find the phrase boxes with `page.search_for`. Then grade text to dark ink on warm paper, apply an affine push-in with about 1° tilt, wipe in a multiply highlighter per line box, and blur by distance from the highlighted line for shallow focus, plus a lamp falloff. Frame the move so every highlight stays in shot (check stills).
- Before putting any quote on screen, check its exact wording in the filing. Narration often paraphrases. Show the record's spelling and brackets ("Ur gonna need to block off ur day.", "[P]e[r]fect."), mark a cut with "…", and label paraphrases and reconstructions (an invoice, a website) as such.
- Reuse existing narration takes. A 65 s music bed can be looped from shifting offsets with 4 s crossfades, dipped at chapter cards and faded at the end.
- Join hook and body with an ffmpeg concat filter (re-encode), not stream copy.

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
- On a curved page, the highlighter mesh must follow the page surface (per-vertex z), or part of it slides under the paper and leaves a dark band. Frame the move so the highlighted phrase stays fully in shot.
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
