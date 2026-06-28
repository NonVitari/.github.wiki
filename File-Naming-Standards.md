# NonVitari - File Naming & Asset Standards

This document establishes the official naming conventions for all project assets inside the Unity `Assets/` folder. We use a **Hierarchical Naming Convention** (from general to specific), ensuring that related assets naturally group together alphabetically.

---

## 1. General Rules

*   **Structure:** `PREFIX_Category_Subcategory_SpecificName`
*   **Separators:** Use an **underscore (`_`)** to separate the prefix and each hierarchical category or word.
*   **Casing:** Use **PascalCase** for each individual category name.
*   **No Spaces or Special Characters:** Never use spaces or regional characters (like `ñ`, `ç`, or `/`).
*   **Language:** All names must be written in **English**.

```text
 PREFIX _ Category _ Subcategory _ SpecificName
  └───┘    └──────────────────────────────────┘
  (Caps)        (Hierarchical PascalCase)

```

---

## 2. Asset Naming Conventions

### A. Core Unity Assets

| Asset Type            | Prefix  | Hierarchical Example                   | Incorrect Example (Do Not Use)      |
| --------------------- | ------- | -------------------------------------- | ----------------------------------- |
| **Scene**             | `SC_`   | `SC_Level_01`, `SC_Menu_Main`          | `SC_LevelOne`, `SC_MainMenu`        |
| **Prefab**            | `PF_`   | `PF_Enemy_Slime`, `PF_Prop_Chest`      | `PF_SlimeEnemy`, `PF_ChestProp`     |
| **Scriptable Object** | `SO_`   | `SO_Weapon_Shotgun`, `SO_Item_Potion`  | `SO_ShotgunWeapon`, `SO_PotionItem` |
| **Material**          | `MAT_`  | `MAT_Atlas_Character`, `MAT_Env_Glow`  | `MAT_CharactersAtlas`               |
| **Physic Material**   | `PMAT_` | `PMAT_Surface_Ice`, `PMAT_Surface_Mud` | `PMAT_BouncyIce`                    |

### B. Art, 3D Models & Animations

For animations and models, the main category is usually the name of the character or object, followed by the specific action.

| Asset Type              | Prefix | Hierarchical Example                   | Notes                           |
| ----------------------- | ------ | -------------------------------------- | ------------------------------- |
| **Model / 3D Mesh**     | `SM_`  | `SM_Hero_Madeline`, `SM_Wep_Sword`     | Raw `.fbx` from Blender/Maya.   |
| **Animation Clip**      | `AN_`  | `AN_Madeline_Jump`, `AN_Madeline_Walk` | Individual animation clips.     |
| **Animator Controller** | `AC_`  | `AC_Hero_Madeline`, `AC_Enemy_Zombie`  | Unity Animation State Machines. |
| **Sprite**              | `SPR_` | `SPR_UI_Icon_Heart`, `SPR_UI_Btn_Play` | 2D Graphic elements.            |

#### Texture Maps

Textures follow the hierarchy of the model they belong to, always ending with the map type as a suffix:

* **Base Color / Albedo:** `TEX_Hero_Madeline_Base`
* **Normal Map:** `TEX_Hero_Madeline_Normal`
* **Metallic / Smoothness:** `TEX_Hero_Madeline_Metallic`

### C. Audio & Sound

| Asset Type             | Prefix | Hierarchical Example               | Notes                        |
| ---------------------- | ------ | ---------------------------------- | ---------------------------- |
| **Sound Effect (SFX)** | `SFX_` | `SFX_Player_Jump`, `SFX_UI_Click`  | Short, one-shot audio clips. |
| **Music / Background** | `BG_`  | `BG_Theme_Main`, `BG_Level_Forest` | Looping background tracks.   |
| **Audio Mixer**        | `MIX_` | `MIX_Audio_Main`, `MIX_Group_SFX`  | Unity Audio Mixer assets.    |

### D. User Interface (UI)

| Element Type           | Prefix  | Hierarchical Example                 | Notes                        |
| ---------------------- | ------- | ------------------------------------ | ---------------------------- |
| **UI Screen / Canvas** | `UI_`   | `UI_Menu_Pause`, `UI_HUD_Inventory`  | Complete screens or layouts. |
| **UI Font**            | `FONT_` | `FONT_Text_Inter`, `FONT_Title_Bold` | TextMeshPro font assets.     |

---

## 3. The Alphabetical Sorting Benefit

By using this hierarchical approach, your Unity project folder will automatically sort assets like this, making it incredibly fast to navigate:

```text
Assets/Prefabs/Enemies/
  ├── PF_Enemy_Boss_Dragon
  ├── PF_Enemy_Slime_Blue
  ├── PF_Enemy_Slime_Red
  └── PF_Enemy_Zombie_Walker

```

> [!IMPORTANT]
> **Golden Rule:** Always think: *"What group does this asset belong to?"* before giving it a final name. If it belongs to a broader category (like UI, Enemy, Weapon, Prop), that category **must** go first.