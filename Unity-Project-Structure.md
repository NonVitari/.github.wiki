# NonVitari - Unity Project Structure & Scene Workflow

To maintain a clean, rapid, and clash-free workspace, all project files must follow this standardized directory tree directly under the root `Assets/` folder. 

---

## 1. Directory Tree (Root Level)

```text
Assets/
├── Art/                     # Visual assets
│   ├── Animations/      # Animator controllers and raw clips (AN_...)
│   ├── Materials/       # Render materials (MAT_...)
│   ├── Models/          # 3D Meshes (.fbx) and source exports (SM_...)
│   ├── Sprites/         # 2D gameplay sprites (SPR_...)
│   └── Textures/        # Source textures and maps (TEX_...)
├── Audio/                   # Sound design
│   ├── Music/           # Background music loops (BG_...)
│   └── SFX/             # Sound effects (SFX_...)
├── Documentation/           # Internal text files, readmes, or design notes
├── Plugins/                 # ALL third-party tools (TextMeshPro, Cinemachine, etc.)
├── Prefabs/                 # Reusable GameObjects (PF_...)
│   ├── Characters/      # Player, Enemies, NPCs
│   ├── Environment/     # Props, interactables, level pieces
│   └── Systems/         # Managers, spawners, persistent controllers
├── Scenes/                  # Game levels and developer playgrounds (SC_...)
│   ├── Main/            # Official game production scenes
│   ├── Playgrounds/     # Feature-specific sandbox scenes
│   └── Templates/       # Base scenes used to create new features
├── Scripts/                 # All C# Source Code
│   ├── Editor/          # Custom Unity tools and windows using UI Toolkit
│   ├── Gameplay/        # Player logic, enemies, mechanics
│   ├── Systems/         # Core architectures, saving, audio managers
│   └── UI/              # C# Controllers (Event Handling, C# Custom Controls)
├── Settings/                # Unity configurations (Input System, URP/HDRP)
├── UI/
│   ├── Components/     # Reusable elements (Buttons, Cards, HealthBars in UXML + USS)
│   ├── Views/          # Full screens (MainMenu.uxml, HUD.uxml, PauseMenu.uxml)
│   ├── Styles/         # USS stylesheets (Global.uss, Variables.uss, Themes/)
│   ├── Fonts/          # Font Assets (TextMeshPro / UI Toolkit)
│   ├── Sprites/        # Interface-specific textures, icons, and vectors
│   └── Settings/       # PanelSettings.asset (Resolution scaling, default themes)

```

---

## 2. Scene Workflow & Conflict Prevention

Unity scenes (`.unity` files) are notoriously difficult to merge through Git. To prevent merge conflicts and data loss, **NonVitari enforces a decentralized scene workflow**:

### A. The Three Scene Categories

Inside `Assets/Scenes/`, files are strictly divided by their purpose:

1. **`Templates/`**: Contains base scenes (e.g., `SC_Template_Gameplay`) pre-configured with the minimum required components to play (Main Camera, Lighting, Global Managers, Input, UI Canvas). **Never modify files inside this folder directly.**
2.  **`Playgrounds/`**: The developer's sandbox area. Scenes are strictly organized by the specific feature or mechanic being developed (e.g., `SC_Playground_Movement`, `SC_Playground_Combat`, `SC_Playground_Inventory`).
3. **`Main/`**: The official production scenes that will make it into the final game build (e.g., `SC_Menu_Main`, `SC_Level_01`).

### B. Step-by-Step Feature Workflow

When you are assigned to develop a new feature (e.g., a new enemy AI or a puzzle mechanic):

1. Go to `Scenes/Templates/` and locate the appropriate base template.
2. **Duplicate the template scene** and move the copy into `Scenes/Playgrounds/`.
3.  Rename your copy following the hierarchical convention: `SC_Playground_[FeatureName]` (e.g., `SC_Playground_Abilities_Dash`).
4. Develop, code, and test your feature **entirely inside your playground scene**.
5. Turn your finished feature into a **Prefab (`PF_...`)** inside the `Prefabs/` folder.
6. Commit your code and your Prefab. Your playground scene can be committed so others can test it, but it will never be included in the final game build.

### C. The Scene Integrator Role

To ensure absolute safety, **only the designated Scene Integrator is authorized to modify files inside `Scenes/Main/`**.

Once a feature is approved and merged into the `development` branch, the Integrator will open the official production scene, drag the approved Prefab from the `Prefabs/` folder into the level, set up its coordinates, and save the scene. No other team member should ever save changes onto a main production scene without explicit coordination.

---

## 3. Mandatory Rules for Asset Packages

To keep the root folder clean, any tool, asset pack, or utility downloaded from the Unity Asset Store or package manager **must be moved immediately inside the `Plugins/` folder**. The root folders (`Art`, `Scripts`, `Prefabs`, etc.) are reserved exclusively for internal studio work.