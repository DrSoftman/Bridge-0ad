# **Bridge-0ad – Codebase Overview**

Bridge-0ad is an experimental mod for **0 A.D.** that adds a wooden bridge as a buildable structure. The codebase is organised around three main parts: the bridge structure, the builder configuration, and the visual representation of the bridge.

## **1. Bridge structure**

**File:** `simulation/templates/structures/wooden_bridge.xml`

This file defines the wooden bridge as an in-game structure. It contains the bridge's main properties, including:

- **Identity:** Sets the structure's name and civilisation.
- **Visual actor:** Connects the structure to its 3D model and foundation.
- **Cost:** Defines the building time and wood cost.
- **Health:** Sets the bridge's maximum health.
- **Footprint and obstruction:** Defines the bridge's size for placement and collision.
- **Build restrictions:** Specifies where the bridge can be placed and which territory types are allowed.

This is the central file that describes how the bridge behaves as a structure in the game.

## **2. Builder configuration**

**File:** `simulation/templates/mixins/builder.xml`

This file defines which structures can be constructed by builders.

The bridge is added to the builder's available entity list under:

`structures/wooden_bridge`

This connects the bridge structure to the game's building system, allowing builders to construct it.

## **3. Visual representation**

**File:** `art/actors/structures/bridges/bridge_edge_wooden.xml`

This file defines how the bridge looks in-game. It connects the bridge actor to its visual assets:

- `bridge_edge_wooden.dae` – The 3D model.
- `bridge_edge_wooden.png` – The base texture.
- `default_norm.png` – The normal map.
- `null_black.dds` – The specular texture.
- `no_trans_norm_spec.xml` – The material configuration.

The actor file is responsible for connecting the model and textures so that the bridge can be rendered by the game.

## **4. How the files work together**

The main structure file defines the bridge and references its visual actor. The actor file provides the model and textures, while the builder mixin makes the bridge available for construction.

```plaintext
Builder
  |
  | Includes structures/wooden_bridge
  v
Wooden Bridge Structure
  |
  | References
  v
Wooden Bridge Actor
  |
  | Uses
  v
3D Model + Textures + Material
```

## **5. Current implementation notes**

The bridge currently has a long, narrow footprint intended to represent a bridge crossing. Its placement restrictions allow construction on land-shore terrain.

The structure also references the standard `fndn_1x1.xml` foundation actor. I am planning in the future for a custom foundation that has a greater length, so please feel free to contribute.

The current implementation establishes the basic structure and visual connections. More work may be needed to ensure that placement, foundations, and unit pathfinding behave as expected for a functional bridge.

*This overview focuses on the core bridge-related XML files and their relationships, rather than documenting every individual property or game-engine detail.*
