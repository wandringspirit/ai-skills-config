---
name: ruthless-video-auditor
description: >-
  Ruthless pre-release audit of a narrated documentary or faceless YouTube video: hook, story, facts and
  allegation wording, stillness and pacing, visuals, type at phone size, sound, captions, credits and the
  publishing package. A measured regression script plus a frame-by-frame human-style review, run in rounds
  (audit, fix, re-audit) until a full round has zero findings. Activate when the user asks to audit, review,
  critique or "find every problem" in a video, or says it is boring, still, amateur or not market standard.
---

# Ruthless video auditor (`ruthless-video-auditor`)

## 1. Rules of the audit
- Judge the finished file, never the builder's intentions. Look at full-size frames, not only a contact sheet.
- Fix the limits before round 1 and write them down. Never loosen a limit to pass. If a check itself is wrong, log why and correct the check.
- Every finding has: ID, severity (blocker, major, minor), timestamp, evidence, fix. "Looks fine" is not evidence.
- A round counts only if every check ran on the final file. A check that crashed is a finding.
- What you cannot judge (voice match by ear, a name's pronunciation, legal clearance, whether the hook really holds viewers) goes on an owner-check list. Never mark it passed.
- An audit of your own fixes is weaker than an independent one. Say so, and offer a fresh pass.

## 2. Blocking checks on motion (owners notice this first)
Narration over a picture that sits still is boring. These block release:
- **STILL:** no still picture over 2.0 s while someone speaks. Measured on the grain-averaged 320x180 picture: a frame moves only if more than 0.5 % of it changes by more than 12/255 within 0.5 s. Grain, compression and a barely visible drift do not count.
- **EVENT:** a clear new visual event (cut, reveal, new element, camera change) at least every 4.0 s of speech. Steady motion alone is not an event.
- **EMPTY:** at least 35 % of the frame's tiles hold picture. A mostly black frame with one small line of text fails even if it technically moves.
- A deliberate hold needs a written reason and stays under 2.5 s.
- Fix with content: new shots, licensed photos of the real places, record pages, graphics that build with the words, real camera moves. Jitter, wobbling text or background noise used to pass the check is itself a blocker.

## 3. Limits used by the script
| Area | Limit | Basis |
|---|---|---|
| Loudness | -14 LUFS ±1 | Common YouTube target; YouTube publishes no spec (rule of thumb) |
| True peak | -1 dBTP or lower | EBU R 128 maximum true peak level |
| Voice over bed | 15 dB average | House rule; WCAG 2.2 SC 1.4.7 (AAA) asks for 20 dB |
| Silence | 2 s | House rule |
| Shot length | median 5 s, longest 10 s | House rule |
| Main text / labels / sources / credits | 44 / 30 / 22 / 20 px at 1080p | House rule for phones |
| Contrast | 4.5:1, or 3:1 from 48 px | WCAG 2.2 SC 1.4.3 |
| Safe area | 5 % margins | EBU R 95 style title safe |
| Reading time | 20 characters a second, 1 s minimum | Netflix English timed text guide (20 cps adults) |
| Captions | 42 characters, 2 lines, 20 cps | Netflix English timed text guide |
| Cue sync | text no more than 0.4 s before or 0.8 s after the word | House rule |
| Encode | H.264 1080p24 at 8 Mbps or more, AAC 48 kHz, fast start | YouTube recommended upload settings |
| Chapters | from 00:00, three or more, 10 s or longer | YouTube Help |
| Title | 70 characters or fewer | Rule of thumb; YouTube only says keep it short |

## 4. Review by eye and by reading (the script cannot do this)
1. **Hook:** stakes and paradox within 10 s; the title and thumbnail promise is met within 30 s (YouTube reports how many viewers remain at 0:30); each teaser is paid off later.
2. **Story:** every part opens a question and closes one; no beat repeats the hook without adding something; the ending lands a line, then stops.
3. **Facts:** each figure, date and event has a passage in a primary record. Quote exactly. If the source says "in substance", the screen says so.
4. **Allegation, finding, verdict:** label each. Civil complaints are allegations. State conviction, sentence and appeal status as of a date, checked the same day on the docket. Say who is *not* a defendant.
5. **Pictures:** do they show the thing being said? Real places, records and data beat metaphors. No fake exhibits; label recreations. Illustration photos must not imply that the people in them are involved.
6. **Frames at 100 %:** at least one per shot, plus the first and last frame of each shot. Check collisions, cropped subjects, unreadable type, muddy grading, a repeated photo.
7. **Sound:** cuts land with the voice, effects do not mask words, the bed changes between parts.
8. **Policy:** YouTube bars monetising mass-produced or template-like "inauthentic content", naming image slideshows and scrolling text with minimal narrative, and generic AI templates. The film needs original reporting, commentary and design. Disclose realistic altered or generated content.
9. **Rights:** licence row, on-screen credit and description credit for each photo; note changes made; share-alike terms flagged for the owner.
10. **Package:** title accurate and front-loaded; thumbnail readable at 168 px wide; description with sources, chapters, credits, AI use and allegations note.

## 5. Loop
1. Run `audit_video.py --selftest`, then the script on the current cut. Save the numbers as the "before".
2. Do the review in section 4. Write `08_audit/round_NN.md`: numbers, findings, decisions.
3. Fix, re-render only the affected shots, rebuild, and use a new version number.
4. Repeat everything, including slow checks. Stop when a full round has zero open findings.
5. Report before and after figures, what is waived and why, and the owner checks.

Reference implementation: `C:\Projects\money-investigations\tools\audit\audit_video.py`. The builder writes a manifest (shots, words, texts with boxes and times, cues, photos, stems), and the script checks the finished file against it.

## 6. Sources
- YouTube monetisation policy (inauthentic and reused content): https://support.google.com/youtube/answer/1311392
- YouTube audience retention, intro = first 30 s: https://support.google.com/youtube/answer/9314415
- YouTube chapters: https://support.google.com/youtube/answer/9884579
- YouTube upload encoding: https://support.google.com/youtube/answer/1722171
- YouTube title and thumbnail tips: https://support.google.com/youtube/answer/12340300
- YouTube GenAI disclosure: https://support.google.com/youtube/answer/14328491
- YouTube end screens (last 5-20 s): https://support.google.com/youtube/answer/6388789
- Netflix English timed text guide: https://partnerhelp.netflixstudios.com/hc/en-us/articles/217350977
- WCAG 2.2 contrast: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- EBU R 128: https://tech.ebu.ch/docs/r/r128.pdf

## 7. Lessons from real rounds
- **Check that the report is newer than the film.** An audit started before the encode finished can write a report full of "No such file". Discard it, say so in the round log and run everything again.
- **Preflight first.** Text, citations, contrast, captions and package can be checked on frames drawn from the builder, before a long render. Only motion, brightness, sound and the file itself need the finished film.
- **Render one part per shot** and keep the parts, so a fix redraws only its own shots and an interruption loses nothing.
- **A clean clip does not prove a clean film.** A 28 s clip passed with zero findings; the full film then had 18.
- **Before trusting or changing a detector, print its raw signal around the finding.** Decide whether the film or the check is wrong. Add a self-test for every correction.
- **A message card or panel must arrive with its words.** An empty box waiting for the voice reads as a mistake.
- **Look for scan borders** at the edges of archive photos, and check each on-screen figure against the paragraph cited beside it.
- **A bar or plate must be fully open before its text appears.** If both start on the same cue, the text hangs past the edge for a moment. Start the bar about 0.2 s earlier, in the shared function, and look at arrivals at 12 frames a second.
- **Count photo uses across the whole film, from the shot list.** Limit: 3 shots per photo, and pictures a viewer takes for the same one count together. Looking scene by scene misses this. An exception needs a written reason.
- **Check that each picture shows what the words name.** "Car loans" over an office tower is a finding.
- **A clean script is not a clean round.** Rounds 3 and 4 had zero scripted findings and still had things to fix by eye.
- **Type must not lie on readable lettering in a photo.** Code, contracts, labels and signs pass a contrast check and still make the words hard to read. Look at the last frame of every shot with type; move the crop, add a band behind the words or change the photo.
- **Never show one photo as a panel and as the background behind it.** Check this again after every picture swap: a fix can bring in a new fault.
- **If a number moves and its input did not, find out why.** Word error rate went from 1.3 % to 2.8 % on an identical soundtrack: the transcriber had invented a sentence over silence. Compare audio checksums and measure the voice track before you blame the film. Write it down and keep it counted.
- **Check pictures before the slow encode.** Join the finished parts without re-encoding and run the motion check on that copy.

## Claude Execution SOP
- Read the project's guide, claim ledger, script and builder first. Confirm that the user asked for fixes, not only a report.
- Keep the audit fast: one low-resolution decode for motion and darkness, independent checks in parallel. Never drop a check to save time.
- Use local transcription for words and sync. You cannot listen, so list what needs an ear.
- New version numbers; keep old files. Nothing is uploaded or bought without explicit approval.

## Gemini (Antigravity) Execution SOP
- Same limits, loop and report. Gemini may add its own steps here.
