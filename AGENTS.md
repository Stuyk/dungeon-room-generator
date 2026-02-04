# ⚔️ AGENTS.md: Dungeon Architect System

## 1. Project Overview

The goal of this project is to produce a **high-saturation procedural dungeon generator** for 5e tabletop games. Unlike simple random placement, this script uses a **Recursive Growth Algorithm** to ensure that rooms interlock via corridors and that the generator utilizes as much of the available grid as possible based on the user-defined density.

### The Mission

* **No Floating Rooms:** Every room must be reachable.
* **Grid Saturation:** The generator should not stop until the "Fill Density" percentage is met or the grid is physically full.
* **Interlocking Design:** Rooms should feel like a cohesive complex, not a series of scattered boxes.

---

## 2. Technical Stack

* **Language:** Vanilla JavaScript (ES6+).
* **Rendering:** HTML5 Canvas API (Blueprint/Graph paper style).
* **Styling:** Tailwind CSS (UI/Layout) + Custom CSS (Retro/Dark aesthetics).
* **Logic:** Object-Oriented Procedural Generation.

---

## 3. The Generation Algorithm (Step-by-Step)

To work on the "interlocking" logic, you must understand the current flow:

### Phase A: The Seed

The generator initializes a 2D array (Grid) filled entirely with `CELL.WALL` (0). It places one central "Anchor Room" to provide a starting point for the growth recursion.

### Phase B: The Growth Loop

The script enters a `while` loop that continues until:

1. The ratio of `FLOOR` to `TOTAL_CELLS` meets the **Density Goal**.
2. A hard "Maximum Attempts" limit is reached (to prevent infinite loops).

### Phase C: Feature Branching (Interlocking Logic)

Instead of placing rooms at random coordinates, the "Agent" performs the following:

1. **Seed Selection:** Picks a random existing floor tile.
2. **Directional Tunneling:** Shoots a ray in a random cardinal direction (N, S, E, W).
3. **Validation:** Checks if a corridor of length  and a room of size  can fit in that direction without hitting existing floors (maintaining a 1-tile wall buffer).
4. **Carving:** If valid, it carves the corridor, places a `CELL.DOOR` at the junction, and carves the room. This ensures every new room is **physically attached** to the existing structure.

---

## 4. Key Functions & Constants

| Constant | Value | Description |
| --- | --- | --- |
| `CELL.WALL` | 0 | Impassable area. |
| `CELL.FLOOR` | 1 | Room interior. |
| `CELL.DOOR` | 2 | Transition point between rooms/corridors. |
| `CELL.CORRIDOR` | 3 | Connecting pathways. |

### Critical Methods

* `canFitRoom(x, y, w, h)`: The gatekeeper. It checks a  area to ensure rooms don't "merge" into blobs, preserving the distinct room shapes.
* `tryBuildFeature(...)`: The core logic. Modify this to change how often corridors twist or how large rooms can be.

---

## 5. Roadmap for Improvement

If you are assigned to "fully work" on this, focus on these areas:

1. **Room Variety:** Implement circular rooms or L-shaped halls.
2. **Collision Precision:** Narrow the 1-tile buffer to allow for "secret doors" between adjacent rooms.
3. **A* Pathfinding:** Add a post-generation pass to ensure that even if the growth fails, a path is forced between the two furthest points.
4. **Metadata:** Expand the `populateRoomKey` to include 5e-specific loot tables based on the Party Level.

---

**Next Step:** Would you like me to implement the **A* Pathfinding** logic to ensure there are no "island" rooms, or should I add **Circular Room** support to the generator?