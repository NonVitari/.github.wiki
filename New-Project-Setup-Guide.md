# NonVitari - New Project Setup Guide

This document serves as a mandatory checklist to follow every time a new Unity project or repository is created within the organization.

---

## Phase 1: Creating the Project from Template (GitHub First)

1.  **Generate Repository from Template:**
    *   Go to the **NonVitari** GitHub Organization.
    *   Click **New repository**.
    *   In the **Repository template** dropdown, select `NonVitari/unity-project-template`.
    *   Set the **Repository name** (e.g., `lab-proto-clicker` or `core-game-name`).
    *   Set visibility to **Private** (or Public if instructed).
    *   Click **Create repository**.
2.  **Clone the Repository to Local Machine:**
    ```bash
    # Clone the newly created repository
    git clone git@github.com:NonVitari/repo-name.git
    cd repo-name

    # Ensure LFS is active locally
    git lfs install
    ```

---

## Phase 2: Local Unity Project Initialization

1.  **Create Unity Project Inside Cloned Folder:**
    *   Open **Unity Hub** and create a new project using the approved Unity LTS version.
    *   Set the saving location **directly inside the root directory** of the local Git repository cloned in Phase 1.
2.  **Configure Editor Settings:**
    *   Open the project in Unity.
    *   Go to **Edit > Project Settings > Editor**.
    *   Set **Version Control Mode** to `Visible Meta Files`.
    *   Set **Asset Serialization Mode** to `Force Text`.
3.  **Configure IDE (VS Code / Rider / Visual Studio):**
    *   Go to **Edit > Preferences > External Tools**.
    *   Select your primary editor as the `External Script Editor`.
    *   Check both **Embedded packages** and **Local packages**.
    *   Click **Regenerate project files**.
4.  **Enforce Directory Structure:**
    *   Organize `Assets/` to match our standardized structure (refer to [ProjectStructure.md](./ProjectStructure.md)).
5.  **Close Unity:**
    *   Close the Unity Editor before creating the initial commit to avoid file locking issues.

---

## Phase 3: Pushing Initial Unity Codebase

Run these commands from the project root in your terminal:

1.  **Commit Project Baseline:**
    ```bash
    # Rename default branch to main (if not already set)
    git branch -M main

    # Stage and commit the base Unity project
    git add .
    git commit -m "feat(init): base Unity project setup and folder structure"

    # Push changes to GitHub
    git push -u origin main
    ```

2.  **Configure Unity Smart Merge (Recommended per developer machine):**
    *   Run this command to tell Git how to use Unity's YAML merge tool when conflicts occur:
    ```bash
    # Note: Adjust the path to UnityYAMLMerge based on your OS (Linux/Windows/macOS)
    git config merge.unityyamlmerge.name "Unity SmartMerge"
    git config merge.unityyamlmerge.driver "'/path/to/Unity/Editor/Data/Tools/UnityYAMLMerge' merge -p %O %B %A %A"
    ```

---

## Phase 4: Branch Protection Rules

1.  Go to the repository on GitHub and navigate to **Settings > Branches**.
2.  Click **Add branch protection rule**.
3.  Set **Branch name pattern** to `main` (or `development` if using feature-branch strategy).
4.  Enable the following rules:
    *   `Require a pull request before merging` (Set required approving reviews to 1).
    *   `Do not allow bypassing the above settings` (Include administrators).

---

## Phase 5: Team Onboarding (For other developers)

When another team member clones this repository for the first time, they **must** run:

```bash
# Clone the repository
git clone <REMOTE_REPOSITORY_URL>

# Ensure LFS files are pulled properly
git lfs pull
```

If they have not initialized LFS globally on their system, they should run:
```bash
git lfs install
```