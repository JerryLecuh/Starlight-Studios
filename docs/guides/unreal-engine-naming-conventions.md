# 🌌 Unreal Engine Naming Conventions

<div class="handbook-hero" markdown>

<span class="handbook-eyebrow">STARLIGHT STUDIOS · STUDIO HANDBOOK</span>

# Asset Naming Conventions

**A place for everything, and a name for every asset.**

Consistency keeps our project organised, searchable and easier for everyone to work with.

</div>

<div class="handbook-lead" markdown>

Welcome to the Starlight Studios Unreal Engine naming standard. This guide explains how we name our Blueprints, assets, materials, animations and C++ classes throughout our Unreal Engine 5.7 project.

</div>

<div class="handbook-callout handbook-callout--success" markdown>

**Our official project prefix: `SS`**

Every project-created Unreal asset must use the Starlight Studios prefix. This makes our work easy to identify and filter within the Unreal Editor.

</div>

---

## ✨ 01 — The naming formula

All project-created Unreal Engine assets must follow this format:

<div class="handbook-example" markdown>

<div class="handbook-example-title">The Starlight naming formula</div>

`[AssetTypePrefix]_SS_[AssetName]_[OptionalVariant]`

**Example:**

`BP_SS_PlayerCharacter`

</div>

Here's what each part means:

| Part | Purpose | Example |
|---|---|---|
| Asset type prefix | Identifies the Unreal asset type | `BP_` |
| Studio prefix | Identifies our project | `SS_` |
| Asset name | Describes the asset | `PlayerCharacter` |
| Optional variant | Identifies a specific variation | `_Vines` |

**A few more examples:**

- `BP_SS_PlayerCharacter`
- `WBP_SS_MainMenu`
- `BP_SS_Obstacle_Vines`
- `SM_SS_Rock`
- `M_SS_Character_Master`

<div class="handbook-callout" markdown>

**Why do we use `SS`?**

Unreal Engine contains hundreds of built-in classes and assets. Searching for `SS` helps narrow results down to our own project-created assets.

</div>

## ⭐ 02 — The golden rules

These rules apply to everyone working on the project.

<div class="handbook-rule-grid" markdown>

<div class="handbook-rule-card" markdown>

**01 · PascalCase**

Use capital letters to separate words.

`PlayerCharacter`

`MainMenu`

</div>

<div class="handbook-rule-card" markdown>

**02 · No spaces or hyphens**

Keep names clean and consistent.

`PlayerCharacter`

Not `Player Character`

</div>

<div class="handbook-rule-card" markdown>

**03 · Be descriptive**

Make it obvious what an asset does.

`BP_SS_HealthComponent`

Not `BP_SS_Test2`

</div>

<div class="handbook-rule-card" markdown>

**04 · Use variants sensibly**

Only add suffixes when they provide useful information.

`BP_SS_Obstacle_Vines`

</div>

<div class="handbook-rule-card" markdown>

**05 · Keep it consistent**

Related assets should follow the same naming patterns.

</div>

<div class="handbook-rule-card" markdown>

**06 · Respect third-party assets**

Keep externally sourced assets separate and retain their original names.

</div>

</div>

<div class="handbook-callout handbook-callout--warning" markdown>

**Avoid names like these:**

- `NewAssetBob`
- `Test2`
- `Final_Final_FinalForReal`

If another team member cannot understand what an asset is from its name, it probably needs renaming.

</div>

## 🎮 03 — Common Unreal Engine asset prefixes

Use the following reference table when creating new assets.

<div class="handbook-table" markdown>

| Prefix | Asset Type | Example |
|---|---|---|
| `BP_` | Blueprint Class | `BP_SS_PlayerCharacter` |
| `BPI_` | Blueprint Interface | `BPI_SS_Interactable` |
| `BPC_` | Blueprint Component | `BPC_SS_Health` |
| `E_` | Enum | `E_SS_CharacterState` |
| `ST_` | Struct | `ST_SS_CharacterStats` |
| `DT_` | Data Table | `DT_SS_CharacterStats` |
| `DA_` | Data Asset | `DA_SS_CharacterSettings` |
| `SK_` | Skeletal Mesh | `SK_SS_BaseCharacter` |
| `SKEL_` | Skeleton | `SKEL_SS_BaseCharacter` |
| `SM_` | Static Mesh | `SM_SS_Rock` |
| `ABP_` | Animation Blueprint | `ABP_SS_PlayerCharacter` |
| `A_` | Animation Sequence | `A_SS_Player_Idle` |
| `AM_` | Animation Montage | `AM_SS_Player_Attack` |
| `BS_` | Blend Space | `BS_SS_Player_Locomotion` |
| `M_` | Material | `M_SS_Character_Master` |
| `MI_` | Material Instance | `MI_SS_Character_Body` |
| `MF_` | Material Function | `MF_SS_WorldAlignedTexture` |
| `MPC_` | Material Parameter Collection | `MPC_SS_GlobalParameters` |
| `T_` | Texture | `T_SS_Character_Body_D` |
| `WBP_` | Widget Blueprint | `WBP_SS_MainMenu` |
| `NS_` | Niagara System | `NS_SS_DustImpact` |
| `S_` | Sound Wave | `S_SS_Footstep_Concrete` |
| `SC_` | Sound Cue | `SC_SS_Footsteps` |
| `MS_` | MetaSound | `MS_SS_Wind` |
| `LV_` | Level / Map | `LV_SS_MainLevel` |
| `LS_` | Level Sequence | `LS_SS_IntroCinematic` |
| `PHYS_` | Physics Asset | `PHYS_SS_PlayerCharacter` |
| `CR_` | Control Rig | `CR_SS_PlayerCharacter` |
| `IK_` | IK Rig | `IK_SS_PlayerCharacter` |
| `RTG_` | IK Retargeter | `RTG_SS_PlayerToEnemy` |

</div>

<div class="handbook-callout" markdown>

**Missing a prefix?**

This list covers the asset types we currently expect to use. If you create an asset type that isn't listed, agree on a suitable prefix with the team before using it.

</div>

## 💻 04 — C++ class naming

C++ classes follow Unreal Engine's own naming conventions. They do not use the regular Blueprint asset prefixes.

The `SS` project identifier is retained alongside Unreal's required type prefixes.

| Unreal Type | Naming Format | Example |
|---|---|---|
| Actor classes | `A` + `SS_` | `ASS_PlayerCharacter` |
| UObject classes | `U` + `SS_` | `USS_InventoryObject` |
| Structs | `F` + `SS_` | `FSS_CharacterStats` |
| Enums | `E` + `SS_` | `ESS_CharacterState` |
| Interfaces | `I` + `SS_` | `ISS_Interactable` |

**Examples:**

- `ASS_PlayerCharacter`
- `USS_HealthComponent`
- `FSS_CharacterStats`
- `ESS_CharacterState`
- `ISS_Interactable`

<div class="handbook-callout handbook-callout--warning" markdown>

**Important:** Unreal Engine requires specific prefixes for reflected C++ types. Do not remove its `A`, `U`, `F`, `E` or `I` prefixes to make the name match the Blueprint convention. Follow the appropriate Unreal C++ class and reflection rules.

</div>

## 🎨 05 — Texture suffixes

Texture assets use additional suffixes to identify the type of texture map they represent.

**Example:** `T_SS_Character_Body_N`

<div class="handbook-table" markdown>

| Suffix | Meaning |
|---|---|
| `_D` | Base Colour / Diffuse |
| `_N` | Normal |
| `_R` | Roughness |
| `_M` | Metallic |
| `_AO` | Ambient Occlusion |
| `_ORM` | Packed Occlusion, Roughness and Metallic |
| `_E` | Emissive |
| `_H` | Height |
| `_S` | Specular |

</div>

Only use the suffixes relevant to the texture maps being created. Do not add unnecessary suffixes.

## 📦 06 — Third-party assets

Not everything in our project will be created by Starlight Studios.

Marketplace assets, externally sourced resources and third-party packages should remain clearly separated from our own work.

**Our rules:**

- Keep third-party assets in dedicated folders.
- Retain their original naming conventions.
- Do not rename imported assets unless the team has agreed to it.
- Keep project-created assets clearly identifiable with the `SS` prefix.

## 🚀 07 — Pull request requirements

<div class="handbook-callout handbook-callout--warning" markdown>

**Mandatory studio standard**

Following these naming conventions is not optional.

Pull requests containing incorrectly named project assets or classes will be rejected until the naming issues have been corrected.

</div>

Before submitting a pull request, check that:

- All newly created assets use the correct asset type prefix.
- All project-created assets include `SS`.
- Names are descriptive and follow PascalCase.
- Texture suffixes are used where appropriate.
- Third-party assets have not been unnecessarily renamed.

If you are unsure which prefix to use, ask the team before creating or submitting the asset.

---

<div align="center" markdown>

**🌟 STAY CONSISTENT.**

*One team. One project. One naming standard.*

**STARLIGHT STUDIOS**

</div>
