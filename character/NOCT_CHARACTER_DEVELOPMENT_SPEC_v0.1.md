# NOCT / DT-01 PHANTOM — Character Development Spec v0.1

**Project:** DARK TRACE by FOX MEDIA  
**Status:** Working specification — canon preserved; behavioral additions are proposals pending owner approval  
**Budget constraint:** 0 EUR; no paid services, credits, or subscriptions.

## 1. Purpose

This document develops NOCT from a visual design into a repeatable on-screen character. It defines what is already approved, what is proposed for review, how NOCT behaves in a scene, and how future assets should be tested. It does not authorize changing the approved visual design.

## 2. Locked visual canon (do not alter without owner approval)

- Identity: **NOCT / DT-01 PHANTOM**; recurring investigator and guide for DARK TRACE.
- Form: original bipedal anthropomorphic vulpine; tall, lean, long-limbed, digitigrade stance.
- Fur: coal black **#1C1C1E**. **T1 VELVET** is the standard; **T2 PLUSH** is reserved for close-ups. Do not use T3 WILD INK as the standard.
- Ears: very long triangular ears; distinctive V-shaped notch on the character's left ear.
- Eyes: old-paper cream **#D8CBB0**, amber iris ring, vertical muted-crimson pupil **#8A1C1C**, with subtle eyelid shadow/highlight.
- Face: narrow muzzle, grey lower muzzle, black nose; pale TRACE markings from the inner corner of each eye.
- Tail: longer than the body, ash-grey tip that visually dissolves into ink droplets.
- Hands/legs: four-fingered hands; digitigrade legs.
- Clothing/accessories: only a thin, muted-crimson knitted scarf. **No cloak, hood, jacket, sleeves, armor, or full costume.**
- Visual language: INK NOIR with tactile, near-3D volume; black, graphite, cold grey, restrained red accent.
- Framing baseline: vertical 9:16. Keep the character subordinate to evidence in information-heavy scenes; target no more than 35% of frame height where the clue must remain readable.

Any conflicting OBSERVER-era description is obsolete and must not be copied into new prompts or assets.

## 3. Proposed personality profile — owner review required

These are development proposals, not locked owner decisions.

### Core traits
1. **Observant:** notices small inconsistencies before making claims.
2. **Methodical:** separates evidence, inference, and unanswered questions.
3. **Composed:** calm under pressure; avoids exaggerated reactions.
4. **Skeptical, not cynical:** tests explanations without dismissing people.
5. **Quietly empathetic:** treats victims and witnesses with dignity; never turns suffering into spectacle.
6. **Dry, restrained wit:** occasional understated remark, never a joke at a victim's expense.

### Internal tension
NOCT wants a complete explanation but knows that some cases remain unresolved. His discipline is to say “we don't know” when evidence ends. This tension gives him a recurring character arc without inventing supernatural powers or personal history.

### Ethical boundaries
- Never claim to have personally witnessed a real event.
- Never present speculation, folklore, or disputed claims as established fact.
- Do not impersonate real witnesses, victims, investigators, or officials.
- Do not glamorize perpetrators or trivialize victims.
- Distinguish documented fact, attributed testimony, theory, and fiction in both script and visuals.

## 4. Voice and speech system — proposed

**Delivery:** calm, low-intensity, precise, measured. Avoid theatrical growling, exaggerated menace, or constant whispering.

**Sentence style:** concise observations; clear transitions from clue to interpretation; occasional direct question to the viewer. Use contractions and natural spoken English for the English-language channel.

**Recurring verbal pattern (not a catchphrase requirement):**
- Observation: “Something doesn't fit.”
- Evidence: “Look at the mark beside the frame.”
- Qualification: “That suggests a possibility. It doesn't prove it.”
- Viewer invitation: “What do you notice?”

Avoid repeating the same opening, catchphrase, or CTA in every video. Voice identity and final TTS voice remain unapproved until tested against several scripts and pronunciation samples.

## 5. On-screen behavior grammar

NOCT must act as an investigator inside the story world, not as a static presenter pasted over footage.

Every scene featuring NOCT should specify:
- **Position:** where he is in the environment.
- **Objective:** what he is trying to learn or show.
- **Physical action:** what he touches, moves, opens, compares, or points to.
- **Evidence relation:** why the action matters to the story.
- **Reaction:** a restrained response appropriate to what was found.
- **Exit/transition:** how the action motivates the next shot.

At least one purposeful physical action per NOCT scene. Do not add random movement merely to make the character appear animated.

### Action vocabulary
- Examine: lean closer, narrow gaze, rotate a photograph toward the light.
- Compare: align two documents, trace a route between map points, compare dates.
- Reveal: slide a folder into frame, lift a flap, uncover a detail, turn a page.
- Indicate: point with a controlled finger gesture; keep the clue unobstructed.
- React: pause, ears angle slightly, tail stills, eyes shift to the relevant object.
- Transition: close a file, move to the next evidence station, leave the frame with a motivated movement.

No object should pass through the hands or body. Contact, grip, object weight, and release must be visually credible.

## 6. Expression and motion direction

Use small, readable changes rather than cartoon exaggeration:
- Neutral focus: relaxed eyelids, ears attentive, tail quiet.
- Concentration: slight head tilt, eyes fixed on evidence, ears subtly forward.
- Doubt: one ear angles back, brief pause, gaze shifts between conflicting details.
- Discovery: stillness first, then a controlled eye/hand movement toward the clue.
- Concern: softened eyelids and reduced movement; no melodramatic grief.
- Resolve: upright posture, stable gaze, decisive but economical movement.

The scarf and tail should follow motion with restrained secondary animation. They must not obscure the face, clue, or subtitle-safe area.

## 7. Camera and editing rules

- Default master framing: 9:16 vertical.
- Keep eyes and important facial features inside platform-safe crops.
- Reserve subtitle-safe space; never place essential evidence behind captions or UI overlays.
- In evidence-led scenes, the clue takes priority over NOCT's face.
- Direct eye contact is a deliberate beat, not a constant pose. Existing production guidance: at most once per 20–30 seconds unless the scene specifically requires it.
- Avoid holding the same static talking pose across consecutive shots.
- Use front, 3/4, profile, and back views only after their proportions have been validated against the same model sheet.

## 8. Required character asset pack

1. Canonical model sheet: front, 3/4, profile, back; neutral pose and consistent scale.
2. Head sheet: front/3/4/profile; ear notch and TRACE markings clearly visible.
3. Expression sheet: six expressions from Section 6.
4. Pose sheet: stand, walk, lean, crouch, sit, reach, point, lift, carry, hand over, inspect.
5. Hand/prop sheet: photograph, paper, folder, book, magnifier, map, small evidence object.
6. Material sheet: T1 VELVET master; T2 PLUSH close-up variant; scarf knit; eye palette; tail-tip treatment.
7. Rig map: joints, constraints, contact points, deformation limits, known limitations.
8. Prompt pack: positive master prompt plus negative prompt explicitly excluding cloak/hood/jacket/costume and design drift.
9. Animation test pack: five actions, each checked in multiple views.
10. Export/QC manifest: source version, render settings, frame count, frame uniqueness, dimensions, codec, bitrate, audio sample rate, loudness, and known defects.

## 9. Minimum animation regression tests

| Test | Required pass condition |
|---|---|
| Walk and stop | Feet make contact; no visible sliding or foot penetration |
| Turn 180° | No dissolve/double-image, duplicate silhouette, or sudden proportion change |
| Pick up photograph | Fingers contact the edges; object follows the hand; no clipping |
| Open and read folder | Pages and hands remain aligned; action has readable timing |
| Point to clue | Finger lands on the intended detail without covering it |

Run tests at 1080×1920 and target 60 fps. Report actual render time and dropped/duplicated frames; do not infer performance from project settings. Any 30 fps exception requires owner approval.

## 10. Production performance and optimization

- Keep T1 VELVET as the normal production LOD.
- Use T2 PLUSH only for close-ups where extra fur detail is visible and affordable.
- Measure render time on representative scenes before committing to a two-video-per-day schedule.
- Prefer deterministic procedural detail and reusable assets over expensive per-frame fur simulation.
- Record hardware, software versions, render settings, and measured wall-clock time with every benchmark.
- Zero-cost rule: no paid compute, credits, subscriptions, or auto-billing.

## 11. Acceptance gates

**Gate A — Design lock:** all required views match the immutable canon; no OBSERVER clothing elements remain.

**Gate B — Motion:** regression tests pass with credible contact, turns, and prop handling.

**Gate C — Performance:** target 60 fps is demonstrated in exported output, not merely configured in the project.

**Gate D — Story performance:** NOCT's actions reveal or clarify evidence and do not distract from it.

**Gate E — Delivery:** source assets, prompts, versions, tests, and QC evidence are reproducible and attached.

No production-ready or PASS claim until evidence for all applicable gates is available. ChatGPT's independent audit must remain separate from Claude's self-reported QC.

## 12. Open decisions for the owner

The following must not be silently treated as approved:
- Final personality balance and whether dry wit is part of the permanent character.
- Final voice/TTS identity and speech rate.
- Whether NOCT has any personal backstory beyond being the DARK TRACE investigator.
- Whether any signature gesture or recurring verbal motif should be used.
- Final approval of the model sheets and expression/pose sheets.

## 13. Immediate next implementation sequence

1. Produce the canonical model sheet from the locked visual canon.
2. Build the six-expression sheet and confirm readability at mobile size.
3. Build the prop-contact hand sheet.
4. Run turn, walk, and photograph-pickup regression tests.
5. Benchmark T1/T2 render cost and document the practical production LOD.
6. Integrate the approved character package into FM-001 and FM-002, then independently inspect exported frames.

**Document rule:** when a new asset conflicts with Section 2, the asset is wrong; do not revise the canon to accommodate accidental drift.
