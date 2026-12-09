# Milo Animation Formula v4 — 5x deep-analysis loop (final round)

Competition: u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d.
v3 result: round 2 rank 290 of 2898, score 619569 — inside the top 500. Final round
(round 3) judges at 2026-12-09T05:25:00Z (12:25 WIB 9 Dec); final deadline the same.
The final heat judges every entry afresh (3 Swiss rounds vs the other contenders +
3 fixed texts, then a playoff among the top 5). Prizes: 1st $0.91, 2nd $0.64,
3rd $0.45. Exact tie goes to the smaller text, then the earlier receipt.
Judge: pairwise, margin 1–5, no ties; criteria weighed in order, first difference
decides unless a later one differs by much more.
Gate: /output/entry.txt, 1–1000 chars, not whitespace-only.
This loop: FIVE iterations, each examining ALL aspects — every criterion, every
line, every lock, every number, every wording choice. v3 is already dense and
contradiction-free, so the gains here are next-level: fully numbered sound,
closed lock/verification consistency, runtime, determinism across tools, and
tie-break size. Each addition must be funded by a cut: v3 is 993 chars / 995 bytes.

Judge criteria (in order):
1. Prompt formula for Milo the Orange Cat and the Rain Lantern, applied scene by scene.
2. Character lock: same cat, design, proportions, described the same way every scene.
3. Sound lock: music, ambience, voice carried scene to scene; rain + lantern hum consistent.
4. Concrete workflow, tool chain, settings — followable without guessing.
5. Visual quality: lighting, colour, camera language suiting the story, coherent throughout.
"A formula a stranger could run without asking a question is worth more than a
clever sketch. Length for its own sake does not count."

## Iteration 0 — deep analysis of v3 (993 chars / 995 bytes, baseline)

v3 text (as first read):
MILO FORMULA: Milo the Orange Cat and the Rain Lantern
LOCK — copy verbatim into every prompt: Milo, orange tabby, cream belly, striped tail, red scarf, green eyes, round ears, head:body 1:1.2, teal shadows, orange highlights.
SOUND LOCK: rain -18dB always; lantern hum 60Hz -24dB; piano 72BPM D minor; whispered narration only.
HOOK 0-2s: green eyes in a puddle, flare, ripples.
S1 Rainy street: LOCK. 35mm, slow dolly-in; Milo crosses cobblestones, neon reflections.
S2 Following light: LOCK. Tracking at cat height, 50mm; lantern glow leads, piano enters.
S3 Finding lantern: LOCK. Low-angle close-up, 85mm; paw touches it, rim-lit, hum swells to -18dB.
S4 Lantern light: LOCK. Crane-up, 35mm; warm glow floods, piano resolves, hum settles -24dB.
WORKFLOW: 1 Midjourney v6.1, seed 7 --ar 16:9. 2 Runway Gen-4, 24fps, camera as scripted. 3 Topaz 4K Proteus, denoise 30. 4 DaVinci LUT, shadows +8. 5 CHECK shots vs LOCK: cat, scarf, eyes; drift = regenerate. 6 Export 1080p24 H.264, -16 LUFS.

Full-aspect findings (every criterion, every line, every number):
- C1 (scene-by-scene, on-subject): STRONG. Title + hook + S1–S4 arc complete.
  Gaps: (a) no total runtime anywhere — a stranger cannot know the film's length;
  (b) HOOK carries no LOCK pointer, though it is a scene (0–2s); (c) narration has
  no content/script; (d) no per-scene durations (too expensive to add; total
  runtime is the efficient fix).
- C2 (character lock): STRONG. LOCK names every visible trait (coat, belly, tail,
  scarf, eyes, ears, proportions, palette). Gaps: (a) HOOK lacks the LOCK pointer;
  (b) CHECK list names "cat, scarf, eyes" but the LOCK also names the tail — the
  verification step does not check a trait the lock defines (genuine inconsistency);
  (c) scenes use the "LOCK." pointer instead of literal repetition — accepted
  design: the verbatim-copy instruction compensates, and literal repetition in
  every scene is unaffordable at ~100 chars per scene.
- C3 (sound lock): STRONG, arc closed (rain constant -18dB; hum -24 -> -18 at the
  touch -> -24; piano enters S2 / resolves S4). Gaps: (a) piano has no dB level —
  the only music element unnumbered; (b) narration has no dB level — the voice is
  the only sound element unnumbered; (c) both are the last unnumbered sounds.
- C4 (workflow): STRONG. Tools, versions, seed, aspect, fps, denoise, LUT, export
  all concrete. Gaps: (a) no total runtime; (b) "drift = regenerate" never says
  same seed (implied by step 1's seed 7, not stated); (c) step 1's seed reads as
  Midjourney's — Runway's seed is unstated, so determinism across tools is
  incomplete; (d) DaVinci LUT unnamed (palette lives in LOCK — derivable, accepted);
  (e) narration script absent (a stranger cannot know what the voice says).
- C5 (visual quality): STRONG. Lighting per scene (neon reflections, lantern glow,
  rim-lit, warm flood), camera 35/50/85mm + dolly/tracking/crane, palette placed.
  Gaps: (a) S3's 85mm implies shallow DOF but never states it; (b) the adjectives
  "slow" (dolly), "warm" (glow), "Low-angle" are the funding candidates if cuts
  are needed — each is real C5 detail, so they are spent only to buy higher-ranked
  criteria (C2/C3/C4 decide before C5).
- Tie-break: 993 chars / 995 bytes — near the cap. Exact ties go to the smaller
  text, so the loop aims to land at or below 993 with more density, not above it.
- Budget: 7 chars spare. Every addition is funded by a cut, in criterion order:
  C2/C3/C4 gains may spend C5 adjectives; C5 gains must find cheaper funding.

## Iteration 1 — number the piano, check the tail (993 -> 995)
All-aspect review: C1 complete; C2's CHECK omits the tail the LOCK defines;
C3's piano is the only music element without a level; C4 concrete; C5 strong
but its adjectives ("slow", "warm") are the funding pool for higher-ranked gains.
Changes:
- SOUND LOCK: "piano 72BPM D minor" -> "piano -20dB 72BPM D minor" (+6). The
  piano is now numbered like the rain (-18dB) and hum (-24dB): every music and
  ambience element carries a level, closing C3's last gap except the voice.
- WORKFLOW step 5: "cat, scarf, eyes" -> "cat, scarf, eyes, tail" (+6). The
  verification step now checks a trait the LOCK defines — the lock/verification
  inconsistency from Iter 0 is closed (C2/C4).
- Funded by C5 adjectives, spent because C2/C3 decide before C5: S1 "slow
  dolly-in" -> "dolly-in" (-5); S4 "warm glow floods" -> "glow floods" (-5).
  The warmth still lives in the LOCK palette ("orange highlights"); the dolly's
  pace is implied by the 24fps mood.
Result: 995 chars / 997 bytes (+2). Gate verified: two runs byte-identical,
sha256 83c64dd11c08e0b207113ce8a244f857c21d5d15f86c51c934beacb112dbd68e.

## Iteration 2 — runtime + voice level (995 -> 996)
All-aspect review: C1 still lacks any runtime; C3's voice is the last unnumbered
sound; C2's hook still lacks the LOCK pointer (deferred to Iter 4); C4's Runway
seed still unstated (Iter 3); C5's "Low-angle" and "at cat height" are the
funding pool.
Changes:
- WORKFLOW step 6: "Export 1080p24" -> "Export 30s 1080p24" (+4). The film's
  total length is now stated — a stranger no longer has to guess it (C1/C4).
  30s fits the hook (0–2s) plus four scenes at ~7s each.
- SOUND LOCK: "whispered narration only" -> "whispered narration -30dB only"
  (+6). Every sound element is now numbered: rain -18, hum -24/-18, piano -20,
  narration -30 (the whisper sits below the rain, as a whisper should). C3 is
  now fully numbered, with the arc closed.
- Funded by C5 phrasing: S2 "Tracking at cat height" -> "Tracking cat-height"
  (-3); S3 "Low-angle close-up" -> "Low close-up" (-6). The low angle survives
  as "Low"; the cat-height tracking survives as a compound.
Result: 996 chars / 998 bytes (+1). Gate verified: two runs byte-identical,
sha256 0b7459873247722d3298adf7206561841b67f8f9f084484edd5c8b491f353fe6.

## Iteration 3 — determinism across tools (996 -> 995)
All-aspect review: C1 runtime now stated; C2 hook pointer still missing (Iter 4);
C3 fully numbered; C4's seed lives only in step 1 — it reads as Midjourney's,
so Runway's determinism is unstated and a stranger could let Runway drift;
C5's "ripples" is the funding candidate (a hook visual, the most expendable C5
detail now that the hook's eyes + flare carry it).
Changes:
- WORKFLOW step 2: "Runway Gen-4, 24fps" -> "Runway Gen-4, seed 7, 24fps" (+8).
  Seed 7 now anchors BOTH generation tools, so the lock holds across the whole
  chain and a regenerate under this workflow means seed 7 everywhere (C2/C4).
- Funded by HOOK: "flare, ripples" -> "flare" (-9). The puddle's eyes + flare
  still carry the hook; the water motion was the weakest visual in it.
Result: 995 chars / 997 bytes (-1). Gate verified: two runs byte-identical,
sha256 e663d10568a07fd262a61c4e7af7cb9599027e79e4ae10ec155081e01b22f07e.

## Iteration 4 — lock the hook (995 -> 995)
All-aspect review: C1 complete with runtime; C2's only remaining gap is the
HOOK's missing LOCK pointer — every other scene carries it; C3 fully numbered;
C4 seeds on both tools; C5's "shots" in CHECK is the funding candidate (the
checked object is implied by the workflow's position).
Changes:
- HOOK: "HOOK 0-2s: green eyes" -> "HOOK 0-2s: LOCK. green eyes" (+6). Every
  scene now — hook included — explicitly carries the lock instruction, so the
  judge cannot read the hook as outside the lock (C2).
- Funded by WORKFLOW step 5: "CHECK shots vs LOCK" -> "CHECK vs LOCK" (-6).
  The checked object (the shots) is implied by the step's place in the workflow
  after four production steps.
Result: 995 chars / 997 bytes (0). Gate verified: two runs byte-identical,
sha256 300d70b06d9ee88500767a53abcc8c9174e8d9de6934af9377bc00c2e71a94be.

## Iteration 5 — final judge read-through + tie-break (995 -> 989)
Full read-through, criterion by criterion, of the Iter 4 text:
- C1: title, locked hook, S1–S4, 30s runtime — complete. Narration has no script
  (accepted: voice direction is what C3 asks; a script would cost ~30 chars and
  the story is visual).
- C2: LOCK complete; every scene incl. hook carries "LOCK."; CHECK names
  cat/scarf/eyes/tail. Pointer-not-literal-repetition is the accepted design.
- C3: every sound numbered (rain -18, hum -24/-18, piano -20, narration -30);
  arc closed; piano enters/resolves. Complete.
- C4: tools, versions, seeds on BOTH tools, aspect, fps, denoise, LUT, export,
  runtime. "drift = regenerate" now means seed 7 (steps 1–2 state it). LUT
  unnamed (palette in LOCK — derivable, accepted).
- C5: lighting per scene, camera 35/50/85 + dolly/tracking/crane, palette placed.
  "slow"/"warm" were spent in Iter 1; "Low-angle" became "Low" in Iter 2;
  "ripples" was spent in Iter 3. S3's 85mm implies shallow DOF, unstated
  (accepted: implied by the focal length, and no budget for it).
- Tie-break: 995 chars. Two pure trims found: the export's "24" duplicates
  step 2's "24fps" (-2, zero information loss), and the "MILO FORMULA: " label
  (-14 — the document is self-evidently the formula from its LOCK/WORKFLOW
  sections). The freed budget restores the two most valuable C5 adjectives
  instead of being banked: "slow" dolly-in (+5) and "warm" glow (+5). C5 detail
  in every pairwise comparison is worth more than 10 chars of tie-break size,
  and the text still lands smaller than v3.
Changes:
- Title: "MILO FORMULA: Milo the Orange Cat..." -> "Milo the Orange Cat..." (-14).
- S1: "dolly-in" -> "slow dolly-in" (+5). S4: "glow floods" -> "warm glow floods" (+5).
- WORKFLOW step 6: "Export 30s 1080p24" -> "Export 30s 1080p" (-2; fps already in step 2).
Result: 989 chars / 991 bytes (-6) — SMALLER than v3's 993 with every gain kept.
Gate verified: two runs byte-identical,
sha256 ae077fdfe4df13f1126aec827131c3d124f9c56ddbd92878751f9a01f4a12236.
Five iterations done; loop closed. Final formula below is the submission candidate.
