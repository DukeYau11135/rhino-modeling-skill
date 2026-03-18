# GhPython Component Patterns (Rhino 8 / Python 3)

## Component Docstring Template

Always start a GhPython component with a docstring:

```python
"""
Component: Floor Plate Generator
Inputs:
  base_crv (Curve): Closed planar curve at Z=0
  floor_h (float): Floor-to-floor height in meters
  count (int): Number of floors
Outputs:
  floors (list[Curve]): Floor plate curves at each level
  elevations (list[float]): Z elevation of each floor
"""
```

## Input Type Handling

GhPython inputs can be single items or lists depending on the wire type. Always handle both:

```python
# Safe way to ensure input is always a list
if not isinstance(base_crvs, list):
    base_crvs = [base_crvs]
```

Set input access in the component properties:
- **Item Access** — single object, use directly
- **List Access** — always a list, iterate with `for`
- **Tree Access** — use `ghpythonlib.treehelpers` to flatten or process

## Data Tree Operations

```python
import ghpythonlib.treehelpers as th
import Grasshopper as gh

# Convert nested list to DataTree
nested = [[pt1, pt2], [pt3, pt4, pt5]]
tree = th.list_to_tree(nested)

# Convert DataTree to nested list
nested = th.tree_to_list(some_tree)

# Build a DataTree manually
tree = gh.DataTree[object]()
for i, branch_items in enumerate(nested_list):
    path = gh.Kernel.Data.GH_Path(i)
    tree.AddRange(branch_items, path)
```

## Standard Component Structure

```python
"""
Component: Facade Grid Generator
Inputs:
  srf (Surface): Base surface
  u_div (int): Divisions in U direction
  v_div (int): Divisions in V direction
Outputs:
  panels (list[Brep]): Individual panel Breps
  centers (list[Point3d]): Panel center points
"""

import Rhino.Geometry as rg
import ghpythonlib.treehelpers as th

# ── PARAMETERS ──────────────────────────────────────────
tol = 0.001
# ────────────────────────────────────────────────────────

panels = []
centers = []

# Reparameterize surface to 0-1 domain
srf.SetDomain(0, rg.Interval(0, 1))
srf.SetDomain(1, rg.Interval(0, 1))

u_params = [i / u_div for i in range(u_div + 1)]
v_params = [j / v_div for j in range(v_div + 1)]

for i in range(u_div):
    for j in range(v_div):
        # Extract sub-surface for each panel
        sub_srf = srf.Trim(
            rg.Interval(u_params[i], u_params[i+1]),
            rg.Interval(v_params[j], v_params[j+1])
        )
        if sub_srf:
            brep = sub_srf.ToBrep()
            panels.append(brep)
            centers.append(sub_srf.PointAt(
                (u_params[i] + u_params[i+1]) / 2,
                (v_params[j] + v_params[j+1]) / 2
            ))
```

## Outputting to Rhino Document from GhPython

Usually you return geometry as outputs, but sometimes you need to bake:

```python
import scriptcontext as sc
import Rhino

# Bake with layer name
layer_name = "GH_Output"
layer_idx = sc.doc.Layers.FindByFullPath(layer_name, -1)
if layer_idx < 0:
    layer_idx = sc.doc.Layers.Add(layer_name, System.Drawing.Color.Blue)

attr = Rhino.DocObjects.ObjectAttributes()
attr.LayerIndex = layer_idx
sc.doc.Objects.AddBrep(brep, attr)
sc.doc.Views.Redraw()
```

## Common Gotchas

- **None checks**: RhinoCommon operations often return `None` on failure — always check before using
- **Geometry validity**: Call `.IsValid` before adding to document
- **Tolerance**: Use `sc.doc.ModelAbsoluteTolerance` instead of hardcoded values
- **Python 3 in Rhino 8**: Use `print()`, f-strings, and `range()` (not `xrange`)
