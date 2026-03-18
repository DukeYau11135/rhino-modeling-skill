# RhinoCommon Patterns (Rhino 8 / Python 3)

## Geometry Types Quick Reference

| Task | Use |
|------|-----|
| Create a line | `rg.Line(pt_a, pt_b)` |
| Create a point | `rg.Point3d(x, y, z)` |
| Extrude a curve | `rg.Surface.CreateExtrusion(curve, direction)` |
| Offset a curve (planar) | `curve.Offset(plane, distance, tol, style)` |
| Boolean union | `rg.Brep.CreateBooleanUnion(breps, tol)` |
| Move geometry | `geo.Transform(rg.Transform.Translation(vec))` |
| Copy geometry | `geo.Duplicate()` then transform |

## Adding Objects to Document

```python
import scriptcontext as sc
import Rhino.Geometry as rg

# Add a curve
curve = rg.LineCurve(rg.Point3d(0,0,0), rg.Point3d(10,0,0))
sc.doc.Objects.AddCurve(curve)

# Add a Brep
sc.doc.Objects.AddBrep(brep)

# Redraw after adding
sc.doc.Views.Redraw()
```

## Plane Operations

```python
# World XY plane
plane = rg.Plane.WorldXY

# Plane at a point facing Z
plane = rg.Plane(origin_pt, rg.Vector3d.ZAxis)

# Rotate a plane
angle_rad = math.radians(45)
plane.Rotate(angle_rad, rg.Vector3d.ZAxis)
```

## Curve Operations

```python
# Divide curve into equal segments
params = curve.DivideByCount(segment_count, include_ends=True)
points = [curve.PointAt(t) for t in params]

# Get curve length
length = curve.GetLength()

# Offset planar curve
tol = sc.doc.ModelAbsoluteTolerance
offset_crvs = curve.Offset(rg.Plane.WorldXY, offset_dist, tol, rg.CurveOffsetCornerStyle.Sharp)

# Join curves
joined = rg.Curve.JoinCurves(curve_list, tol)
```

## Surface & Brep Operations

```python
# Extrude closed curve to solid
path = rg.LineCurve(rg.Point3d(0,0,0), rg.Point3d(0,0,height))
brep = rg.Brep.CreateFromSurface(
    rg.Surface.CreateExtrusion(base_curve, rg.Vector3d(0,0,height))
)
# Cap planar holes to make solid
brep = brep.CapPlanarHoles(tol)

# Loft through curves
brep = rg.Brep.CreateFromLoft(
    curves, rg.Point3d.Unset, rg.Point3d.Unset,
    rg.LoftType.Normal, closed=False
)[0]
```

## Transform Patterns

```python
# Move by vector
xform = rg.Transform.Translation(rg.Vector3d(dx, dy, dz))
geo.Transform(xform)

# Scale from origin
xform = rg.Transform.Scale(rg.Point3d.Origin, scale_factor)

# Rotate around Z axis at point
xform = rg.Transform.Rotation(angle_rad, rg.Vector3d.ZAxis, center_pt)
```

## Iterating Floors (Common Pattern)

```python
import Rhino.Geometry as rg
import scriptcontext as sc

# ── PARAMETERS ──────────────────────────────────────────
floor_height = 3.5
floor_count = 10
# ────────────────────────────────────────────────────────

# Assume base_curve is a closed planar curve at Z=0
for i in range(floor_count):
    z = i * floor_height
    xform = rg.Transform.Translation(rg.Vector3d(0, 0, z))
    floor_crv = base_curve.Duplicate()
    floor_crv.Transform(xform)
    sc.doc.Objects.AddCurve(floor_crv)

sc.doc.Views.Redraw()
```
