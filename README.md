# rhino-modeling-skill                                                                                            
                                                            
  A Claude Code skill for Rhino 8 + Grasshopper architectural modeling automation.                                  
                                                                                                                    
  ## What it does                                                                                                   
                                                                                                                    
  Helps you write, debug, and understand Rhino 8 Python scripts and GhPython components for architectural workflows.
   Every response follows a **explain first, code second** approach — so you always know what the code is doing and
  how to modify it.

  Core principle: **controllable, explainable, iterable** code.

  ## Capabilities

  - **RhinoCommon scripting** — curves, surfaces, Breps, transforms using Python 3 (Rhino 8 ScriptEditor)
  - **GhPython components** — data trees, type handling, input/output docstrings
  - **Architectural workflows** — floor plate stacking, facade grid generation, section drawing output, CSV-driven
  massing
  - **Debugging** — root cause analysis for RhinoCommon errors and GhPython failures

  ## File structure

  rhino-modeling/
  ├── SKILL.md                          # Main entry point and routing logic
  └── references/
      ├── rhinocommon-patterns.md       # RhinoCommon API patterns (curves, surfaces, transforms)
      ├── grasshopper-patterns.md       # GhPython component patterns and data tree handling
      └── arch-workflows.md             # Ready-to-use architectural workflow templates

  ## Built-in workflow templates

  | Workflow | Description |
  |----------|-------------|
  | Floor plate stack | Generate stacked floor curves/slabs from a base footprint |
  | Facade grid | Divide a surface into parametric curtain wall panels |
  | Section drawing | Cut a plane through building masses, output 2D curves by layer |
  | CSV massing | Read floor dimensions from CSV and generate building massing |

  ## Requirements

  - Rhino 8 (Python 3 / ScriptEditor)
  - Grasshopper (built-in with Rhino 8)
  - Claude Code with skills support

  ## Installation

  Copy the `rhino-modeling/` folder into your Claude skills directory:

  ```bash
  ~/.claude/skills/rhino-modeling/

  Usage examples

  Once installed, trigger the skill naturally:

  - "帮我写一个 Rhino 脚本，根据底层轮廓线生成 12 层楼板"
  - "GhPython 里怎么处理 DataTree 输入？"
  - "Write a GhPython component that generates a facade grid on a surface"
  - "这段 RhinoCommon 脚本报错了：..."

  Code conventions

  All generated scripts follow consistent conventions:

  # ── PARAMETERS ──────────────────────────────────────────
  floor_height = 3.5      # meters
  floor_count = 10
  # ────────────────────────────────────────────────────────

  import Rhino.Geometry as rg
  import scriptcontext as sc

  Parameters are always grouped at the top so you can iterate without reading through the full script.

  License

  MIT
  ```
