# 📁 Project & Asset Organisation

<div class="handbook-hero">
  <span class="handbook-eyebrow">STARLIGHT STUDIOS · STUDIO HANDBOOK</span>
  <p class="handbook-hero-title">A place for everything. Everything in its place.</p>
</div>

<div class="handbook-lead" markdown>

This guide explains how the Starlight Studios Unreal Engine project is organised and where team members should save their work.

Keeping assets in the correct locations makes the project easier to navigate, maintain and collaborate on as development grows.

</div>

<div class="handbook-callout" markdown>

**A note about future examples**

The examples below show the kinds of assets that may belong in each existing folder as the project develops. They are suggestions, not instructions to create new folders or systems.

Use the existing structure. If you're unsure where something belongs, ask before creating a new location.

</div>

---

<div class="handbook-section" markdown>

## 🎧 01 — Audio

</div>

The `Audio` folder contains the project's general audio assets, organised by their purpose.

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Ambient` | Background environmental sounds. | Wind, rain, forest ambience, indoor atmosphere loops. |
| `Dialouge` | Recorded dialogue and spoken audio. | Character voice lines, NPC dialogue, vocal performances. |
| `Music` | Musical assets used throughout the game. | Main theme, gameplay tracks, menu music, area-specific music. |
| `SFX` | General sound effects. | Footsteps, impacts, weapon sounds, interaction sounds. |

---

<div class="handbook-section" markdown>

## 🧱 02 — BaseUnreal

</div>

`BaseUnreal` is reserved for default Unreal Engine files and assets that the team intends to keep as part of the project's base setup.

**Future examples:**
- Default Unreal Engine assets retained from project setup.
- Original engine template resources that the project continues to use.
- Other default Unreal resources the team wants to keep separate from custom game assets.

Keep this folder for default Unreal resources rather than general Starlight Studios game assets.

---

<div class="handbook-section" markdown>

## 🧍 03 — Characters

</div>

The `Characters` folder contains character-related assets, including the player, NPCs and mannequin resources.

### Mannequins

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Anims/Death` | Death animations. | Falling, collapse and death animation sequences. |
| `Anims/Pistol` | Pistol animation assets. | Aim, jog, jump and walk animations. |
| `Anims/Pistol/Aim` | Pistol aiming animations. | Aiming idle and directional aim animations. |
| `Anims/Pistol/Jog` | Pistol jogging animations. | Jogging forward and directional movement. |
| `Anims/Pistol/Jump` | Pistol jumping animations. | Jump start, falling and landing. |
| `Anims/Pistol/Walk` | Pistol walking animations. | Walking forward and directional movement. |
| `Anims/Rifle` | Rifle animation assets. | Aim, hit reactions, jog, jump and walk animations. |
| `Anims/Rifle/AIM` | Rifle aiming animations. | Aiming idle and directional aim animations. |
| `Anims/Rifle/HitReact` | Rifle-related hit reactions. | Reactions to taking damage. |
| `Anims/Rifle/Jog` | Rifle jogging animations. | Jogging movement animations. |
| `Anims/Rifle/Jump` | Rifle jumping animations. | Jumping and landing animations. |
| `Anims/Rifle/Walk` | Rifle walking animations. | Walking movement animations. |
| `Anims/Unarmed` | Unarmed animation assets. | Attack, jog, jump and walk animations. |
| `Anims/Unarmed/Attack` | Unarmed attack animations. | Punches, kicks and other melee attacks. |
| `Anims/Unarmed/Jog` | Unarmed jogging animations. | Jogging movement animations. |
| `Anims/Unarmed/Jump` | Unarmed jumping animations. | Jumping and landing animations. |
| `Anims/Unarmed/Walk` | Unarmed walking animations. | Walking movement animations. |
| `Materials/Manny` | Materials used by Manny. | Manny material instances and visual variations. |
| `Materials/Quinn` | Materials used by Quinn. | Quinn material instances and visual variations. |
| `Meshes` | Mannequin mesh assets. | Skeletal meshes and related mesh resources. |
| `Rigs` | Mannequin rigging resources. | Control rigs and rig-related assets. |
| `Textures/Manny` | Textures used by Manny. | Body, clothing and other character textures. |
| `Textures/Quinn` | Textures used by Quinn. | Body, clothing and other character textures. |
| `Textures/Shared` | Textures shared between mannequin characters. | Common textures and reusable character maps. |

### NPCs

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Enemies/AI` | AI-related assets for enemy characters. | Enemy AI Blueprints and related behaviour resources. |
| `General` | General NPC character assets. | NPC meshes, materials, animations and supporting assets. |

### Player

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Animations` | Player animation assets. | Idle, walk, run, jump, attack and reaction animations. |
| `Audio` | Audio specifically associated with the player. | Player footsteps, movement sounds and character-specific effects. |
| `Blueprints` | Player character Blueprints. | Player character logic and related Blueprint assets. |
| `Components` | Reusable player components. | Movement, health or other player-specific components. |
| `Materials` | Player materials. | Character master materials and material instances. |
| `Meshes` | Player mesh assets. | Skeletal meshes and other player-related meshes. |

---

<div class="handbook-section" markdown>

## 🎬 04 — Cinematics

</div>

Contains assets used to create and manage in-game cinematics.

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Cameras` | Cinematic camera assets. | Camera rigs, camera-related Blueprints and camera setups. |
| `Sequences` | Sequencer assets. | Intro sequences, cutscenes and scripted cinematic sequences. |

---

<div class="handbook-section" markdown>

## ⚙️ 05 — Core

</div>

The `Core` folder contains shared foundational gameplay and project logic.

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Blueprints` | Core project Blueprints. | Shared managers and foundational Blueprint logic. |
| `Components` | Reusable project-wide components. | Components intended to be used by multiple gameplay systems. |
| `Data` | Shared data assets and resources. | General configuration data and shared gameplay data. |
| `Enumerations` | Project-wide enumerations. | Character states, interaction types and other shared enums. |
| `FunctionLibraries` | Shared Blueprint function libraries. | Reusable utility functions. |
| `Interfaces` | Shared Blueprint interfaces. | Interfaces used by multiple gameplay systems. |
| `Structures` | Shared data structures. | Structures used to organise and pass gameplay data. |

---

<div class="handbook-section" markdown>

## 🖱️ 06 — Cursor

</div>

`Cursor` contains the default cursor files and assets from the Unreal Engine Top Down template.

These are the original template resources associated with the Top Down setup.

**Future examples:**
- Default cursor textures.
- Cursor-related visual assets.
- Other original cursor resources retained from the template.

Keep these assets separate from any custom cursor resources created specifically for the game.

---

<div class="handbook-section" markdown>

## 👩‍💻 07 — Developers

</div>

The `Developers` folder contains the existing individual developer workspaces.

Each team member has their own named area. These locations can be useful for temporary experiments, personal tests and work that is not yet ready to be integrated into the shared project.

Examples of suitable temporary content include:

- Experimental Blueprint setups.
- Temporary material tests.
- Prototype assets.
- Personal test resources.

**Important:** Assets that become part of the actual game should be moved into the appropriate shared project folder. Don't leave essential game assets inside a personal developer folder.

---

<div class="handbook-section" markdown>

## 🎮 08 — Gameplay

</div>

The `Gameplay` folder contains assets organised around the game's gameplay systems.

### Combat

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Animations` | Combat animation assets. | Attack, defence, hit reaction and recovery animations. |
| `Blueprints` | Combat system logic. | Attack handling, damage logic and combat interactions. |
| `Components` | Reusable combat components. | Health, attack or defence-related components. |
| `Data` | Combat configuration and data. | Damage values, attack settings and combat data assets. |
| `VFX` | Combat visual effects. | Hit impacts, sparks and attack effects. |

### Cutscenes

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Blueprints` | Cutscene-related Blueprint logic. | Blueprints used to trigger or control gameplay cutscenes. |

### Dialouge

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Blueprints` | Dialogue system logic. | Dialogue interaction and conversation handling Blueprints. |
| `Data` | Dialogue-related data. | Dialogue entries, conversation data and associated configuration. |

### Interaction

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Blueprints` | Interaction system logic. | Interactable object logic and interaction handling. |
| `Components` | Reusable interaction components. | Components used by objects that support interaction. |
| `Interfaces` | Interaction interfaces. | Interfaces that allow different objects to respond to interaction. |

### Techniques

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Blueprints` | Technique gameplay logic. | Technique activation and behaviour Blueprints. |
| `Components` | Reusable technique components. | Components supporting technique behaviour. |
| `Data` | Technique configuration and data. | Technique values, settings and related data assets. |
| `VFX` | Technique visual effects. | Technique activation effects and impact visuals. |

---

<div class="handbook-section" markdown>

## 🧪 09 — LevelPrototyping

</div>

Contains assets used for level prototyping and testing interactable objects.

### Interactable

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Door/Meshes` | Door-related mesh assets. | Door models and prototype door geometry. |
| `JumpPad/Assets/Materials` | Jump pad materials. | Jump pad material instances and visual variations. |
| `JumpPad/Assets/Meshes` | Jump pad meshes. | Jump pad models and supporting geometry. |
| `Target/Assets` | Target-related prototype assets. | Target meshes, materials or other supporting assets. |

### Other existing folders

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Materials` | General prototype materials. | Temporary materials used during level testing. |
| `Meshes` | General prototype meshes. | Blockout geometry and temporary test meshes. |
| `Textures` | General prototype textures. | Temporary textures used for testing visual ideas. |

---

<div class="handbook-section" markdown>

## 🗺️ 10 — Levels

</div>

Contains the project's level assets, organised by their purpose.

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Gameplay` | Main gameplay levels. | Playable levels and gameplay environments. |
| `MainMenu` | Main menu level assets. | Main menu map and its level-specific resources. |
| `Persistent` | Persistent levels used by the project. | Persistent world or level setup assets. |
| `Test` | Levels used for testing. | Gameplay tests, lighting tests and experimental maps. |

---

<div class="handbook-section" markdown>

## 🛒 11 — Marketplace

</div>

`Marketplace` is used to store assets obtained from external asset marketplaces and content platforms.

This includes resources sourced from places such as:

- Fab.
- itch.io.
- Other external asset stores and marketplaces.

**Examples of assets that may be stored here:**
- Purchased 3D models and asset packs.
- Downloaded environment and prop assets.
- External materials and textures.
- Third-party audio and visual effects.
- Other imported resources obtained outside the studio.

Keep third-party content identifiable and avoid casually changing its original asset names or internal structure.

---

<div class="handbook-section" markdown>

## 🌟 12 — Shared

</div>

The `Shared` folder contains assets intended to be reused across multiple parts of the project.

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Audio` | Reusable audio assets. | General audio resources used by multiple systems or areas. |
| `Data` | Shared data resources. | Data assets referenced by multiple gameplay systems. |
| `Materials/Master` | Master materials. | Reusable base materials for different asset types. |
| `Materials/Instance` | Material instances. | Variations created from shared master materials. |
| `Meshes` | Shared mesh assets. | Common meshes reused throughout the game. |
| `Textures` | Shared textures. | Reusable textures used by multiple assets. |
| `VFX` | Shared visual effects. | Effects intended for use in multiple gameplay areas. |

---

<div class="handbook-section" markdown>

## 💻 13 — Source

</div>

Contains the project's C++ source code.

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Game/Private` | C++ implementation files. | `.cpp` files containing class and system implementations. |
| `Game/Public` | Public C++ headers. | `.h` files declaring classes, functions and structures. |

Although the project is Blueprint-first, any C++ code that is part of the game should follow the existing Source structure.

---

<div class="handbook-section" markdown>

## 🎯 14 — TopDown

</div>

Contains the existing TopDown-related project resources.

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Blueprints` | TopDown-related Blueprints. | Existing template or project-specific TopDown logic. |
| `Cursor` | TopDown cursor resources. | Cursor-related assets used by this setup. |
| `Input/Actions` | Input Action assets. | Input Actions associated with this setup. |

Keep assets here when they belong to this existing TopDown setup rather than moving them into unrelated gameplay folders.

---

<div class="handbook-section" markdown>

## 🖥️ 15 — UI

</div>

Contains the game's user interface assets, organised by their purpose.

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Character` | Character-related UI. | Character information or character-specific interface elements. |
| `Common` | Reusable UI resources. | Shared widgets and common interface elements. |
| `Dialouge` | Dialogue interface assets. | Dialogue boxes, speaker names and dialogue presentation widgets. |
| `Equipment` | Equipment interface assets. | Equipment display and related widgets. |
| `HUD/Combat` | Combat HUD assets. | Combat indicators and combat-related interface widgets. |
| `HUD/Overworld` | Overworld HUD assets. | Exploration and general gameplay HUD widgets. |
| `Icons` | UI icons. | Button icons, item icons and interface symbols. |
| `Inventory` | Existing inventory interface assets. | Inventory-related widgets and visual resources, if used. |
| `MainMenu` | Main menu interface assets. | Menu widgets, buttons and menu backgrounds. |
| `Map` | Map interface assets. | Map widgets and map-related visual resources. |
| `Notifications` | Notification interface assets. | On-screen alerts and notification widgets. |
| `Settings` | Settings interface assets. | Settings menus and option widgets. |

---

<div class="handbook-section" markdown>

## 🧩 16 — Variant_Strategy

</div>

Contains the existing Variant Strategy project resources.

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Anims` | Animation assets associated with this variant. | Existing variant animation resources. |
| `Blueprints` | Variant-related Blueprints. | Existing variant gameplay or setup logic. |
| `Input/Actions` | Input Action assets. | Input Actions associated with this variant. |
| `UI` | Variant-related interface assets. | Existing variant UI resources. |

Keep these resources with their existing variant setup unless the team agrees otherwise.

---

<div class="handbook-section" markdown>

## 🌲 17 — World

</div>

Contains environmental and world-building assets.

| Existing folder | What belongs here | Future examples |
|---|---|---|
| `Architecture` | Architectural assets. | Buildings, walls, doors and structural pieces. |
| `Enviroment` | General environmental assets. | Environmental set dressing and scene resources. |
| `Foilage` | Vegetation assets. | Trees, bushes, grass and other foliage. |
| `Landscape` | Landscape-related resources. | Terrain materials and landscape assets. |
| `Lighting` | World lighting resources. | Lighting setups and related assets. |
| `Props` | Environmental props. | Furniture, decorations and objects placed in the world. |
| `Weather` | Weather-related resources. | Rain, fog, snow and other weather effects. |
| `WorldBlueprints` | Blueprints used for world elements. | World-related logic and environmental interactions. |

---

<div class="handbook-section" markdown>

## 🔧 18 — Unreal-Managed Folders

</div>

The project also contains folders generated and managed by Unreal Engine.

| Existing folder | Purpose |
|---|---|
| `__ExternalActors__` | Stores external actor data associated with levels using Unreal's One File Per Actor system. |
| `__ExternalObjects__` | Stores external object data associated with Unreal-managed level resources. |

**Important:** These folders are managed by Unreal Engine. Don't manually rename, reorganise or delete their contents through File Explorer. Make changes through the Unreal Editor.

---

<div class="handbook-section" markdown>

## 🗂️ 19 — Unreal Editor Collections

</div>

Collections are a built-in Unreal Engine feature used to organise and group assets without moving them from their original folders.

They are useful for quickly accessing related assets from different parts of the project.

**Examples of useful Collections:**
- Assets used for a particular gameplay system.
- Frequently accessed materials or meshes.
- Assets being reviewed or tested.
- Related assets used during a specific development task.

**Important rules:**
- Collections do not replace the project's folder structure.
- Assets must still be saved in their correct physical folders.
- Collections should help the team find assets more easily, not create duplicate asset files.
- Don't create unnecessary or confusing Collections.

---

<div class="handbook-section" markdown>

## ✨ Final Organisation Rules

</div>

<div class="handbook-rule-grid" markdown>

<div class="handbook-rule-card" markdown>

**📁 Use the existing structure**

Save assets in the appropriate folder already provided. Don't create new folders without agreement.

</div>

<div class="handbook-rule-card" markdown>

**🔍 Check before saving**

If you're unsure where an asset belongs, check this guide or ask the team.

</div>

<div class="handbook-rule-card" markdown>

**🤝 Keep shared assets accessible**

Assets used by multiple systems should be kept in the appropriate shared location.

</div>

<div class="handbook-rule-card" markdown>

**🧹 Keep personal work separate**

Move finished game assets out of personal developer workspaces and into their appropriate shared locations.

</div>

<div class="handbook-rule-card" markdown>

**🛠️ Respect Unreal-managed content**

Don't manually move or delete Unreal-managed folders or their contents.

</div>

<div class="handbook-rule-card" markdown>

**🌟 Keep things consistent**

Follow the Starlight Studios naming conventions and keep the project organised as it grows.

</div>

</div>

---

<div align="center" markdown>

*STAY ORGANISED. KEEP IT COSMIC.*

**STARLIGHT STUDIOS**

</div>