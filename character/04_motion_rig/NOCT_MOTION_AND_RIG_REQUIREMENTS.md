# NOCT — Motion & Rig Requirements
**Document class:** Rig/animation engineering  
**Status:** Requirements; implementation must be evidenced by tests.

## Rig domains
- Head, neck, jaw, eyes, eyelids, brows, ears.
- Spine, shoulders, elbows, wrists, four-finger hands.
- Pelvis, thighs, knees, ankles/feet for digitigrade gait.
- Tail base and segmented tail with controlled secondary motion.
- Scarf deformation with collision/occlusion awareness.
- Prop attachment/contact points for paper, photos, folders, books, maps, and small evidence objects.

## Required motion capabilities
Stand, walk, stop, turn 90°/180°, lean, crouch, sit, reach, point, pick up, hold, rotate, compare, place, hand over, open folder, turn page, and exit frame.

## Contact requirements
- Hands must meet prop surfaces at the correct point.
- Props must follow the grasp without visible snapping.
- Fingers must not penetrate paper or pass through hard objects.
- Foot contact must be stable through walk cycles and turns.
- Tail/scarf must not intersect face, hands, props, or subtitle-safe regions.

## Facial performance
Facial motion must be driven by intentional expression and phoneme/viseme timing. Mouth movement based only on audio amplitude is insufficient for intelligible dialogue close-ups.

## Failure modes to track
Foot sliding, foot penetration, joint seams, hand clipping, prop drift, duplicate silhouettes during turns, view-dependent proportion changes, scarf/tail intersections, and facial/phoneme mismatch.

## Regression tests
1. Walk-stop-turn.
2. 180° turn with continuous silhouette.
3. Pick up and inspect photograph.
4. Open folder and turn page.
5. Point at a small clue without obscuring it.
6. Sit/crouch and return to standing.

Record test clip, source revision, render settings, frame count, and pass/fail notes for every run.