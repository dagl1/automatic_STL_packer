# 🤖 AI Coding Agent Instructions: Auto Plate Packing for Resin Printing

## 🎯 Objective
Build a Python-based tool that automatically:
1. Loads selected `.stl` or `.3mf` files
2. Determines valid orientations for each object
3. Optimally packs objects into one or more printer build plates
4. Outputs arranged `.3mf` files (one per plate) compatible with Orca Slicer

The system should use **MILP (Gurobi)** for optimization.

---

## 🧠 High-Level Architecture

The system must be modular and consist of four main components:

input → geometry → optimization → export → output


### 1. Geometry Processing Module
Responsible for:
- Loading STL/3MF files
- Computing bounding boxes
- Generating valid orientations
- Producing 2D footprints for packing

Suggested libraries:
- `trimesh`
- `numpy`

---

### 2. Orientation Generation

For each object:
- Generate a set of candidate orientations:
  - Default (as-is)
  - Rotated 90° (Z-axis)
  - Optional: additional rotations for resin optimization

Each orientation must include:
- Width (X)
- Depth (Y)


### 1. Geometry Processing Module
Responsible for:
- Loading STL/3MF files
- Computing bounding boxes
- Generating valid orientations
- Producing 2D footprints for packing

Suggested libraries:
- `trimesh`
- `numpy`

---

### 2. Orientation Generation

For each object:
- Generate a set of candidate orientations:
  - Default (as-is)
  - Rotated 90° (Z-axis)
  - Optional: additional rotations for resin optimization

Each orientation must include:
- Width (X)
- Depth (Y)
- Transformation matrix

---

### 3. MILP Optimization Module (Gurobi)

#### Decision Variables

For each object `i`:
- `x[i], y[i]` → position on plate
- `r[i]` → selected orientation
- `p[i]` → assigned plate index

Optional:
- Binary variables for non-overlap constraints

---

#### Constraints

**Plate bounds**

x[i] + width[i, r[i]] ≤ plate_width
y[i] + height[i, r[i]] ≤ plate_height

**Non-overlap (rectangle packing)**
For each pair `(i, j)`:
- One of:
  - i is left of j
  - i is right of j
  - i is above j
  - i is below j

Use big-M constraints.

**Plate assignment**
- Objects on different plates do not interact
- Non-overlap constraints apply only if `p[i] == p[j]`

---

#### Objective

Primary:
- Minimize number of plates used

Secondary (optional):
- Maximize packing density on earlier plates
- Minimize unused space

---

### 4. Export Module (3MF Writer)

The system must:
- Generate valid `.3mf` files
- Each plate = one output file

#### Key Implementation Details

- `.3mf` is a ZIP archive
- Main file: `/3D/3dmodel.model` (XML)

Each object is represented as:

```xml
<item objectid="X" transform="..."/>
``` 
Transform format:
a b c d e f g h i tx ty tz

CLI Interface

Provide a CLI tool:

python main.py input_folder/ --plate-width 192 --plate-depth 120

Optional flags:

--max-plates
--allow-rotation
--output-dir
Output
plate_1.3mf
plate_2.3mf
...

Each file must:

Be directly openable in Orca Slicer
Contain correctly positioned objects

📦 Required Features
Core Features
Load multiple STL/3MF files
Compute bounding boxes
Solve packing problem via Gurobi
Support multiple plates automatically
Export valid .3mf files

⚠️ Constraints & Limitations
No direct integration with Orca Slicer API (not supported)
Must operate via file generation only
Use axis-aligned bounding boxes (no polygon packing initially)
Focus on correctness before performance
🚀 Future Extensions (DO NOT IMPLEMENT YET)
Support-aware orientation scoring
Non-rectangular packing (polygon nesting)
GUI interface
Direct Orca project merging
Heuristic fallback (if MILP too slow)
✅ Definition of Done

The implementation is complete when:

 Multiple STL files can be packed automatically
 At least 2 orientations per object are supported
 Objects are placed without overlap
 Multiple plates are generated if needed
 Output .3mf files open correctly in Orca Slicer
 CLI works end-to-end
🧪 Suggested Development Order
Load STL files and compute bounding boxes
Implement simple rectangle packing (no rotation)
Add MILP formulation
Add orientation handling
Implement 3MF export
Add multi-plate support
Build CLI
💡 Notes for Agent
Prioritize clarity and modularity
Write reusable functions
Keep optimization model separate from geometry logic
Avoid premature optimization
Add comments explaining MILP constraints
🏁 End Goal

A fully automated pipeline that replaces manual object placement in Orca Slicer by generating pre-arranged build plates using mathematical optimization.
