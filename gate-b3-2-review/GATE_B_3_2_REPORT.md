# Gate B.3.2 Report — Articulated Leg Rig & Deterministic Walk Cycle

## Summary

Gate B.3.2 implements Sam's articulated lower-limb rig and deterministic frame-driven walking system strictly inside `research/visual_design_experiment/gate_b_3_rig/`, keeping `gate_b_2_rig/`, `final_character/`, and all prior baselines completely untouched.

This update addresses the latest three requests while staying strictly within Gate B.3.2 (B.3.3 gestures and B.3.4 combined choreography remain pending approval):

1. **Fixed broken front-view walking arms/hands:** Removed the sideways chicken-wing elbow bends (`leftElbowDeg = rightElbowDeg = 0` in Front view, enforced by an automated check) and replaced them with **natural forward/backward depth-swing foreshortening** (`leftArmSwingZ` / `rightArmSwingZ`) with 2-frame pendulum lag, perspective hand scaling (`0.92x..1.08x`), subtle receding shadow tint when swinging behind the body, and symmetric `foregroundBlend` layering when swinging forward across the jacket.
2. **Removed glasses completely:** Removed `<SamGlasses />` rendering from `SamCharacterRig.tsx`, set `showGlasses: false` everywhere by default, and removed the `Glasses` toggle from the interactive preview UI.
3. **More natural walking (Front & 3/4):**
   - **Front view:** Added organic Down-cushion vertical bounce (`~3.8u` planted knee-absorb drop on `0.125`/`0.625`, rising tall on `0.25`/`0.75` while keeping the supporting sole mathematically locked at `y = 395.00`), subtle receding-leg shading cue (`leftLegDepthZ` / `rightLegDepthZ`), calmer lateral weight transfer (`±4.2u`), straight-ahead zero-twist feet (`±0.9°` hip, `±1.0°` ankle), and delayed head stabilization.
   - **Three-Quarter view:** Relaxed stride amplitudes for an everyday natural stroll, added 2-frame pendulum follow-through lag to the opposite arm swing, and refined delayed head stabilization.

Sam's fluffy curly chestnut hair (`#6C422E` / `#4D2C1E` / `#8C5B42` + 7 curl swirls), pale ivory-cream skin (`#FAF7F2` / `#E6DDD3`), pastel coral blush (`#F0ACA0` @ `0.48`), tailored human body proportions (visible neck, sloped shoulders, waist taper, `46/44` legs), teal/cream utility jacket, charcoal joggers, and chunky sneakers are all preserved.

---

## 1. Automated Technical Verification Results

Run via `node build_gate_b_3_2_preview.mjs`:

| Check | Measured Value | Threshold | Result |
| :--- | :--- | :--- | :--- |
| **TypeScript (`tsc --noEmit`, strict)** | `0 errors` | exit `0` | **PASS** |
| **Determinism (repeated frames `F0..F180`)** | `0 mismatches` | `0` | **PASS** |
| **3/4 Ground Lock (`max |soleY - groundY|`)** | `0.0000 px` | `<= 0.1 px` | **PASS** |
| **Front Ground Lock (`max |soleY - groundY|`)** | `0.0000 px` | `<= 0.1 px` | **PASS** |
| **Anatomical Knee Safety (`3/4 min knee`)** | `0.00°` | `>= 0°` | **PASS** |
| **3/4 Planted Foot Slip (`max px/frame`)** | `0.0000 px/f` | `<= 0.5 px/f` | **PASS** |
| **Front Elbow Neutrality (`max |deg|`)** | `0.00°` | `<= 2.0°` | **PASS** |
| **Rest-Pose Ground Parity** | exact (`395 / 393`, `0°` joints) | exact match | **PASS** |
| **Sequence Travel Distance (`F0..F190`)** | `757.3 SVG units` | informational | — |

---

## 2. Visual Inspection Evidence

- **Contact sheet (`sam_gate_b_3_walk_sheet.png`, `1620×1640`, exit `0`):** Visually inspected at `high` resolution — zero glasses anywhere, expanded 6-phase Front-view strip cleanly shows organic vertical bounce (`Bob: -0.2 → 2.8 → 0.5`), foreshortened depth arm swing with zero broken elbows, and straight-ahead forward sneakers. All 8 3/4 walk phases + Idle→Walk→Stop strip look relaxed, natural, and grounded.
- **3/4 interactive preview (`sam_gate_b_3_walk_interactive.png`, `1440×940`, exit `0`):** Visually inspected at `high` resolution (`F046`). Zero glasses, calm half-moon eyes, clean sleeve blend, locked treadmill ticks.
- **Front interactive preview (`sam_gate_b_3_walk_front_interactive.png`, `1440×940`, exit `0`):** Visually inspected at `high` resolution (`F052 PASSING R`). Natural depth-swung opposite arms (near/left forward lit, far/right receding shaded), straight-ahead lifted left sneaker (`y=380.0`), planted right sneaker (`y=395.0`).

---

## 3. Files Updated (`research/visual_design_experiment/gate_b_3_rig/`)

- `rig/samTypes.ts` — Default `showGlasses: false`; added `leftArmSwingZ`, `rightArmSwingZ`, `leftLegDepthZ`, `rightLegDepthZ`.
- `rig/animation/poseMath.ts` — Interpolated new depth-swing channels in `lerpRigPose()`.
- `rig/SamCharacterRig.tsx` — Removed `<SamGlasses />`, added symmetric `foregroundBlend` & depth foreshortening/scaling/shading in `ArticulatedArm`, and added receding leg depth shading cue in `ArticulatedLeg`.
- `rig/animation/walkCycle.ts` — Natural depth-swung front arms (zero sideways elbows), organic Down-cushion front vertical bounce, receding-leg depth cues, relaxed everyday 3/4 stride with 2-frame pendulum arm lag.
- `rig/useSamRigMotion.ts` — Default `showGlasses = false`.
- `preview_app/WalkPreviewApp.tsx` — Removed Glasses toggle; added optional `?view=front&frame=...` URL query initialization.
- `build_gate_b_3_2_preview.mjs` — Added automated **Front Elbow Neutrality** check, expanded Section 3 to 6 Front phases, and set `showGlasses: false`.

---

## 4. Remaining Scope Boundaries (Pending Approval for Gate B.3.3)

- Only `front` and `threeQuarter` views are implemented (no `90°` side profile yet).
- Upper-body gesture library & smooth transitions (**B.3.3**) and combined talking/emotion choreography (**B.3.4**) have **not** been started yet.
