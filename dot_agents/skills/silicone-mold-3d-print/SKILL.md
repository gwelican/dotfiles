---
name: silicone-mold-3d-print
description: "Use for making a silicone mold from a 3D-printed master (squishies, resin casts): AI-prompt template for printable mold-friendly geometry, parting-plane/undercut constraints, print + mold-making pipeline. Not for general 3D printing."
---

# Silicone mold from a 3D-printed master

Goal: print a **master** (positive), cast a **two-part silicone mold** (negative), cast the part.

The shape is the whole problem. Every constraint comes from physics: FDM/resin cannot print
overhangs, silicone cannot release from a trap, a mold half is solid so a cavity needs a core.

## Geometry constraints (the printable/moldable shape)

| Element | Right answer | Wrong answer |
|---|---|---|
| Base | dome, feet as bumps fused into it | legs with gaps under the belly (support soup + silicone trap) |
| Ears / limbs | rounded lugs **lying in the parting plane**, tips angled out | upright loops, holes through the feature |
| Tail | none, or a 2 mm dimple | sphere on a stub |
| Surface detail | embossed relief <= 1 mm | deep pockets (air traps, tearing on demold) |
| Split | one flat parting plane through the silhouette | curved split |
| Arms/paws | fused to body, >= 5 deg draft | free-floating parts |
| Size | 60-80 mm master, appendages <= 30 mm | oversized for the printer |
| Min feature / wall | >= 2 mm feature, >= 4 mm wall | thin shells |

Silicone parts stretch out of rigid molds, so **shallow** undercuts are fine; loops, holes,
deep undercuts, and narrow-mouthed cavities (> 8 mm opening) are not.

## Prompting an AI for the model

Rules that generalize:
1. Units + size + pose first. No numbers → a toy.
2. Demand the split plane explicitly, plus a flange. Image-to-3D tools (Meshy, Tripo, Trellis,
   Hunyuan3D) output one sealed mesh with no split — the split is the job, so a mesh generator
   alone is not enough.
3. Ban features by name: no loops, no holes, no floating parts, no tail, no whiskers, no deep
   pockets. LLMs default to cute details; those are mold traps.
4. Ask for **code** (Blender `bpy`, OpenSCAD, KittyCAD kcad), not a mesh — you re-edit the ear
   angle, you do not regenerate.
5. Ask for a self-check report: bounding box, island count, watertight, Z_min, min wall.
   Unverified geometry is not printable geometry.
6. Ask for print orientation + support list. Needs support → wrong shape.
7. Scale the master up: `scale(1.015)` — platinum silicone shrinks ~1.2 %.

### Prompt template (paste, fill the shape)

```
You are a CAD engineer. Write an executable Blender Python script (bpy, Blender 4.x)
that builds a printable <OBJECT> master split for a two-part silicone mold.
Output ONLY code, no prose, no asset imports, all geometry from primitives
(spheres, cylinders, cubes) joined with boolean union. Millimeters, exact.

GEOMETRY (Y=0 is the parting plane, Z up, +Y = front):
1. Base/body: ellipsoid centered at (0,0,25), radii x=28, y=26, z=25, flattened
   at Z=0 by boolean subtract of a cube below Z=0. Flat seat, no overhang.
2. Feet: two ellipsoids at (+/-14, 22, 5), radii 10/14/6, unioned into body. No gap
   under the belly; the belly touches Z=0.
3. Head: sphere r=20 at (0,0,55), unioned, overlapping the body by >=8 mm.
4. Ears: two rounded lugs in the Y=0 plane, x=+/-12, from (±12,0,68) to
   (±18,0,95), capsule (cylinder + sphere caps) r=7, axis tilted 25 deg outward
   in X. Thickness along Y = 14 mm max. No holes, no loops.
5. Face relief on +Y side: two eye bumps r=1.5, nose bump r=2, all protruding
   <=1 mm from the surface. No pockets.
6. Split: boolean intersect everything with half-space Y<=0 -> "obj_half_A.stl";
   Y>=0 -> "obj_half_B.stl". Both halves closed, manifold, no self-intersections,
   no separate islands, no faces coplanar with Y=0 other than the split face.
7. Flange: on each half add a flat rim in Y=0, 10 mm wide outward, 4 mm thick,
   extending the silhouette. Print-ready.
8. Core (hollow part, wall thickness 6 mm): inner solid = body+head offset inward
   6 mm, no ears, truncated at Y=0, split A/B, plus a flat 6 mm tab touching the
   outer shell at Z=45 (the suspension bridge). "obj_core_A.stl", "obj_core_B.stl".

CONSTRAINTS THE SCRIPT MUST SATISFY:
- Every surface has >=5 deg draft from the Y=0 plane; no closed loop; no cavity
  opening to the outside with a mouth narrower than 8 mm.
- Min feature >=2 mm, wall >=4 mm, no shell thinner than 4 mm.
- All STLs exported to the working dir, each watertight, Z_min = 0.
- Print flat-side down (Y=0 face on the bed), no support needed.

At the end print a report: bounding box, volume, vertex count, Z_min, and a
boolean saying each half is a single solid.
```

### Iteration prompts

- "List every face where the angle to Y=0 is under 5°, and every island in the mesh. Fix them."
- "Give the support list and print orientation for each STL."
- "Add `scale(1.015)` to the master for silicone shrinkage."

## Print

Resin (SLA/MSA) is right: smooth, watertight, no sealing. FDM works with 4+ walls, 0.2 mm
layers, flat side down, then sanded + sealed (PVA or spray lacquer, 2 coats). Unsealed FDM
leaks silicone into layer lines.

## Mold pipeline

1. Print halves + core. Sand the cavity face, polish, seal.
2. 5-6 thin coats of mold release (PVA / Release Master), drying between. Silicone bonds to
   bare plastic.
3. Mold box: foam board or clay bed, parting plane facing **up**, 10 mm clearance above the top.
4. Pour half A. Cure fully (platinum silicone, Platematic 25, ~30-60 min min).
5. Demold, wax half A's face, flip the master into the box, pour half B.
6. **Gates + vents**: before cure push straws through the silicone at the highest points,
   one per cavity — pour spouts (15-20 mm for filler, 6 mm for a solid pour) and air escape.
   Cut flush after cure.
7. Hollow part: coat the printed core with release, suspend it in the second pour with the
   bridge tab; wall 5-8 mm. Demold, remove core, cut the fill hole, fill.
8. **Filler part** (easiest, no core): silicone 1:3 by weight with cornstarch — fast cure,
   cheap bulk, soft squish. Pour straight in, no hole needed.
9. Cure 24 h before stretching; trim flash with scissors.
10. Mold walls 4-6 mm. Thinner tears, thicker wastes silicone.

## Order that fails least

Solid filler part, one flat split, appendages in the split plane. Skip curved parting lines,
hollow cores, keys/locks on the flange — add them when the flat split works and demolding gets
annoying.

## Failure table

| Symptom | Cause |
|---|---|
| Print needs support | feature not in the parting plane |
| Silicone sticks | no release on printed plastic |
| Bubbles in the cast | no vents at high points |
| Mold tears | walls < 4 mm, deep undercut, loop |
| Cast is small | master not scaled up ~1.5 % |
| FDM mold leaks | layer lines not sealed |
