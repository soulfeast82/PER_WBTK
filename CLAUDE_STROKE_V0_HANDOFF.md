# Stroke v0: handoff for a new chat (written 2026-12-05)

"Stroke v0" is a working label that mirrors "Slab v0". It is not a ruled name.

## What Jermaine said

- 11-06 **"Replace the pivot with the two homes"**: Build Mode in Blender makes kit pieces and stamps their joints. A WBTK tool inside Unreal assembles them.
- 12-05 **"A, yes, the stroke first"**, answering "What do you want to do?" after he asked "should we stop and build it?". The first piece of the Unreal tool is the stroke: drag in Unreal and a straight wall of slabs follows.

## The goal, in one line

In the Unreal editor he drags along the ground and a straight wall of kit slabs appears under the drag, snapped joint to joint, and it stays when he lets go.

## Start here: two rulings he owes

Ask these first, one per message, with a picture and lettered options. Nothing else blocks the spec.

1. **The square size.** One square size for the whole world is his talk answer. The slab is 400 cm wide today. Is 400 cm the square?
2. **The floor height.** One floor height everywhere is his talk answer. The slab is 350 cm tall today. Is 350 cm the floor?

## In scope

- A straight stroke on flat ground, one floor high.
- One slab per square, snapped `R` to `L`. The Window slab is the only slab in Unreal today.
- The wall stays after let-go and survives save and reload.
- Pulling the end longer adds slabs and leaves the old ones alone. This is his talk answer "B, the old part stays".

## Out of scope for v0

Corners, end pieces, the lid, drag-up floors, long pieces and the shuffled mix, "again", stop menus, crooked buildings, rows on faces, Region DNA. All of these are talked through in `WBTK_TALK_NOTES.md` part 9 and none is ruled.

## What already exists

- **The bridge is proven.** `SLAB_V0_PROOF_RESULTS.md`: sockets arrive as `L` / `R` / `U` at (0,0,0) / (400,0,0) / (0,0,350), and a second slab snaps on with gap 0, turn 0, seam 0.
- **The Unreal asset:** `/Game/ER_Test/WBTK_SlabV0/SM_DW_WallSlab_Window_400x350_A`, level `/Game/ER_Test/L_SlabV0_Proof`. Both are on disk and uncommitted in the main folder. Where they land is his call.
- **The Blender side:** `bm_slab.py` on branch `wbtk-slab-v0` in this repo. Solid and Door slabs exist in Blender and have not been exported to Unreal.
- **Unreal measures:** the street face is +Y in Unreal, and all three sockets sit on Y = 0.

## For the spec to decide, not decided here

- What form the Unreal tool takes: an editor mode, an editor utility, or code in an editor module. The spec should weigh these against his feel rule, see it live and be guided.
- What a stored wall is, so that it remembers its own pieces. Later answers depend on this: hand picks, "again", the old part staying.
- What the drag snaps to when the ground has no squares drawn yet.
- Whether Solid and Door slabs get exported for v0 or wait.

## How to run it

- Spec first, his approval, then build. Slab v0 went this way: `CLAUDE_SLAB_V0_SPEC.md`.
- Measure with gates, as Slab v0 did. Suggested gates: slab count equals drag length divided by the square; every seam 0 ± 0.05 cm; reload gives the same wall; pulling longer leaves the old slabs' transforms unchanged.
- Read `_gamedocs/NOW.md` first and update it on any ruling. Engine is UE 5.8. Compile from the CLI with `Build.bat ProjectEarlRayEditor Win64 Development`.
- The main folder is on branch `bodykit-v1` with other sessions' uncommitted work in it. Ask before any commit or push. This WBTK folder is its own git repo.
- His feel test for every later piece: if a piece appears, it should be a kit piece he could have snapped himself.
