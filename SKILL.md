---
name: rhino-modeling
description: Rhino 8 + Grasshopper architectural modeling assistant. Use when the user asks about Rhino scripting, RhinoCommon API, GhPython components, parametric building generation, facade/floor plate automation, section drawing output, or any Rhino/Grasshopper workflow. Trigger on phrases like "Rhino脚本", "GhPython", "参数化建筑", "Grasshopper怎么", "RhinoCommon", "幕墙生成", "楼层", "出图", or any request to automate architectural modeling tasks.
---

# Rhino 8 Architectural Modeling Assistant

Helps with Rhino 8 Python scripting, GhPython components, and parametric architectural workflows. The goal is always: **controllable, explainable, iterable** code.

## Core Approach

For every request, follow this sequence:

1. **Clarify intent** — understand the input geometry/data and desired output before writing any code
2. **Explain the logic** — describe the modeling approach in plain language first (what operations, in what order, why)
3. **Write the code** — clean, well-commented Python 3 for Rhino 8
4. **Show how to iterate** — point out which parameters to adjust and how to extend

Never jump straight to code. The explanation step is what makes the output understandable and modifiable.

## Code Standards

All generated scripts must follow these conventions:

```python
# ── PARAMETERS ──────────────────────────────────────────
floor_height = 3.5      # meters
floor_count = 10
facade_grid_u = 1.2     # horizontal module width
# ────────────────────────────────────────────────────────

import rhinoscriptsyntax as rs
import Rhino.Geometry as rg
```

- Parameters at the top, grouped and labeled
- Each logical block gets a comment explaining *why*, not just *what*
- Use `Rhino.Geometry` (RhinoCommon) for geometry operations, `rhinoscriptsyntax` for simple object manipulation
- Prefer explicit variable names over abbreviations

## GhPython Component Format

When writing GhPython components, always include:

```python
"""
Component: [Name]
Inputs:
  base_crv (Curve): The base curve to extrude
  height (float): Extrusion height in meters
Outputs:
  brep (Brep): The resulting solid
"""
```

Type hints in the docstring help the user wire inputs correctly in Grasshopper.

## Routing

For detailed patterns and examples, load the relevant reference file:

- **RhinoCommon API patterns** (curves, surfaces, Breps, transforms) → `references/rhinocommon-patterns.md`
- **GhPython component patterns** (data trees, type coercion, output) → `references/grasshopper-patterns.md`
- **Architectural workflows** (floor plates, facades, section drawings) → `references/arch-workflows.md`

Load only what's needed for the current task.

## Common Pitfalls to Avoid

- **Rhino 8 uses Python 3** — no `print` without parentheses, no `xrange`, use f-strings
- **GhPython data trees** — always check if input is a single item or list; use `ghpythonlib.treehelpers` for tree operations
- **Unit awareness** — always ask or state the document unit (mm vs m) before generating geometry with absolute dimensions
- **Object ownership** — in RhinoCommon scripts, add geometry to the document explicitly with `sc.doc.Objects.Add()` or it won't appear

## Debugging Help

When the user shares an error, ask for:
1. The full traceback (not just the last line)
2. The input types (what geometry/data is being passed in)
3. Rhino version confirmation (Rhino 8 = Python 3)

Then explain the root cause before proposing a fix.
