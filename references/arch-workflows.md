# Architectural Modeling Workflows

## 1. Floor Plate Stack

**Use case:** Generate stacked floor curves or slabs from a base footprint.

**Logic:**
1. Start with a closed planar curve at Z=0 (the building footprint)
2. Duplicate and translate upward by `floor_height * i` for each floor
3. Optionally extrude each curve to create slab Breps

**Rhino Script:**
```python
import Rhino.Geometry as rg
import scriptcontext as sc

# ── PARAMETERS ──────────────────────────────────────────
floor_height = 3.5      # meters
floor_count = 12
slab_thickness = 0.2    # meters, set to 0 to skip slab extrusion
# ────────────────────────────────────────────────────────

# base_curve: closed planar curve selected by user
base_curve = rs.GetObject("Select base footprint curve", rs.filter.curve)
base_curve = rs.coercecurve(base_curve)

for i in range(floor_count):
    z = i * floor_height
    xform = rg.Transform.Translation(rg.Vector3d(0, 0, z))

    floor_crv = base_curve.Duplicate()
    floor_crv.Transform(xform)
    sc.doc.Objects.AddCurve(floor_crv)

    # Optional: extrude to slab
    if slab_thickness > 0:
        slab = rg.Brep.CreateFromSurface(
            rg.Surface.CreateExtrusion(floor_crv, rg.Vector3d(0, 0, -slab_thickness))
        )
        if slab:
            slab = slab.CapPlanarHoles(sc.doc.ModelAbsoluteTolerance)
            sc.doc.Objects.AddBrep(slab)

sc.doc.Views.Redraw()
```

---

## 2. Facade Grid (Curtain Wall)

**Use case:** Divide a surface into a regular grid of panels.

**Logic:**
1. Get a surface (typically a lofted or extruded facade surface)
2. Reparameterize to 0–1 domain
3. Divide in U and V directions
4. Extract sub-surfaces as individual panels

**GhPython Component:**
```python
"""
Component: Facade Panel Grid
Inputs:
  srf (Surface): Facade surface (reparameterized)
  u_count (int): Horizontal panel count
  v_count (int): Vertical panel count
  inset (float): Panel inset distance (0 = no inset)
Outputs:
  panels (list[Brep]): Panel Breps
  frames (list[Curve]): Panel boundary curves
"""

import Rhino.Geometry as rg
import scriptcontext as sc

tol = sc.doc.ModelAbsoluteTolerance

# Reparameterize surface domain to [0,1] x [0,1]
srf.SetDomain(0, rg.Interval(0, 1))
srf.SetDomain(1, rg.Interval(0, 1))

panels = []
frames = []

u_step = 1.0 / u_count
v_step = 1.0 / v_count

for i in range(u_count):
    for j in range(v_count):
        u0, u1 = i * u_step, (i + 1) * u_step
        v0, v1 = j * v_step, (j + 1) * v_step

        # Trim sub-surface
        sub = srf.Trim(rg.Interval(u0, u1), rg.Interval(v0, v1))
        if sub is None:
            continue

        brep = sub.ToBrep()

        # Optional inset
        if inset > 0:
            inset_breps = rg.Brep.CreateOffsetBrep(brep, -inset, True, True, tol)
            if inset_breps:
                brep = inset_breps[0]

        panels.append(brep)
        frames.append(sub.ToNurbsSurface().ToBrep().GetWireframe(0))
```

---

## 3. Section Drawing Output

**Use case:** Cut a section through a building mass and extract 2D curves for documentation.

**Logic:**
1. Define a cutting plane (typically a vertical XZ or YZ plane)
2. Intersect the plane with all building Breps
3. Project resulting curves to a flat plane for 2D output
4. Organize by layer for drawing

**Rhino Script:**
```python
import rhinoscriptsyntax as rs
import Rhino.Geometry as rg
import scriptcontext as sc

# ── PARAMETERS ────────────────��─────────────────────────
section_y = 10.0        # Y position of cutting plane
output_layer = "Section_Curves"
# ────────────────────────────────────────────────────────

# Cutting plane: vertical plane at Y = section_y, facing Y axis
cut_plane = rg.Plane(
    rg.Point3d(0, section_y, 0),
    rg.Vector3d.YAxis
)

# Get all Brep objects in scene
brep_ids = rs.ObjectsByType(rs.filter.polysurface)
tol = sc.doc.ModelAbsoluteTolerance

# Ensure output layer exists
if not rs.IsLayer(output_layer):
    rs.AddLayer(output_layer, (255, 0, 0))

section_curves = []

for bid in brep_ids:
    brep = rs.coercebrep(bid)
    if brep is None:
        continue

    # Intersect plane with Brep
    result = rg.Intersect.Intersection.BrepPlane(brep, cut_plane, tol)
    if result and result[0]:
        for crv in result[1]:
            if crv:
                section_curves.append(crv)
                obj_id = sc.doc.Objects.AddCurve(crv)
                rs.ObjectLayer(obj_id, output_layer)

sc.doc.Views.Redraw()
print(f"Generated {len(section_curves)} section curves on layer '{output_layer}'")
```

---

## 4. Data-Driven Massing (CSV Input)

**Use case:** Read floor areas or building parameters from a CSV and generate massing.

**Logic:**
1. Read CSV with columns like `floor, area, height`
2. Generate a square or circular footprint scaled to the given area
3. Stack floors according to the data

**GhPython Component:**
```python
"""
Component: CSV Massing Generator
Inputs:
  csv_path (str): Path to CSV file with columns: floor, width, depth, height
  origin (Point3d): Base point for the massing
Outputs:
  breps (list[Brep]): Floor Breps
  labels (list[str]): Floor labels for annotation
"""

import csv
import Rhino.Geometry as rg
import scriptcontext as sc

tol = sc.doc.ModelAbsoluteTolerance
breps = []
labels = []
current_z = origin.Z

with open(csv_path, newline='') as f:
    reader = csv.DictReader(f)
    for row in reader:
        w = float(row['width'])
        d = float(row['depth'])
        h = float(row['height'])
        label = row.get('floor', '')

        # Create rectangular footprint centered at origin XY
        rect = rg.Rectangle3d(
            rg.Plane(rg.Point3d(origin.X - w/2, origin.Y - d/2, current_z), rg.Vector3d.ZAxis),
            w, d
        )
        crv = rect.ToNurbsCurve()

        # Extrude to solid
        srf = rg.Surface.CreateExtrusion(crv, rg.Vector3d(0, 0, h))
        if srf:
            brep = srf.ToBrep().CapPlanarHoles(tol)
            if brep:
                breps.append(brep)
                labels.append(f"F{label}: {w}x{d}m @ {current_z:.1f}m")

        current_z += h
```

---

## Workflow Tips

- **Always work in meters** for architectural scale; set Rhino document units before starting
- **Layer organization**: use `Building/Floors`, `Building/Facade`, `Building/Section` naming
- **Iteration**: keep parameters at the top of every script — change one value, re-run, compare
- **Baking from GH**: use the `Bake` button or a dedicated bake component rather than `sc.doc.Objects.Add` inside GhPython, to keep GH and Rhino document in sync
