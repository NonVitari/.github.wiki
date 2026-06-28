# NonVitari - New Project Setup Guide

This document serves as a mandatory checklist to follow every time a new Unity project or repository is created within the organization.

---

## Phase 1: Local Unity Project Creation

1.  **Create the Unity Project:**
    *   Open Unity Hub and create a new project using the approved Unity LTS version.
    *   Set the project name and saving location (outside of any existing Git repositories).
2.  **Configure Editor Settings:**
    *   Open the project in Unity.
    *   Go to **Edit > Project Settings > Editor**.
    *   Set **Version Control Mode** to `Visible Meta Files`.
    *   Set **Asset Serialization Mode** to `Force Text`.
3.  **Configure IDE (VS Code):**
    *   Go to **Edit > Preferences > External Tools**.
    *   Select **Visual Studio Code** as the `External Script Editor`.
    *   Check both **Embedded packages** and **Local packages**.
    *   Click **Regenerate project files**.
4.  **Close Unity:**
    *   Close the Unity Editor before initializing Git to avoid file locking issues.

---

## Phase 2: Git & Repository Initialization

Run these commands in the root directory of the newly created project:

1.  **Initialize Git Repository:**
    ```bash
    git init
    ```
2.  **Add .gitignore:**
    *   Create a `.gitignore` file in the root folder.
    *   Ensure it includes standard Unity definitions (Library/, Temp/, Logs/, Obj/, Target/, etc.).
3.  **Initialize and Configure Git LFS:**
    ```bash
    # Initialize LFS in your local environment
    git lfs install
    ```
4.  **Add .gitattributes:**
    *   Create a `.gitattributes` file in the root folder.
    *   Paste the NonVitari standard configuration (including Text Normalization, Unity Smart Merge, and Git LFS tracking extensions).
5.  **Configure Unity Smart Merge (Optional but recommended per machine):**
    *   Run this command to tell Git how to use Unity's YAML merge tool when conflicts occur:
    ```bash
    # Note: Adjust the path to UnityYAMLMerge based on your OS (Linux/Windows/macOS)
    git config merge.unityyamlmerge.name "Unity SmartMerge"
    git config merge.unityyamlmerge.driver "'/home/user/Unity/Hub/Editor/6000.4.8f1/Editor/Data/Tools/UnityYAMLMerge' merge -p %O %B %A %A"
    ```

---

## Phase 3: GitHub Organization Setup

1.  **Create Remote Repository:**
    *   Go to the **NonVitari** GitHub Organization.
    *   Create a new blank repository (**Do not** initialize with README, .gitignore, or License since we already created them locally).
2.  **Link and Push Initial Code:**
    ```bash
    # Link the remote repository using SSH
    git remote add origin git@github.com:NonVitari/repo-name.git

    # Rename the default branch to main (if necessary).
    git branch -M main

    # Stage configuration files first
    git add .gitignore .gitattributes
    git commit -m "chore: initial repository configuration and LFS tracking"

    # Add the rest of the project files
    git add .
    git commit -m "feat: initial Unity project structure"

    # Push to GitHub
    git push -u origin main
    ```

---

## Phase 4: Branch Protection Rules

1.  Go to the repository on GitHub and navigate to **Settings > Branches**.
2.  Click **Add branch protection rule**.
3.  Set **Branch name pattern** to `main`.
4.  Enable the following rules:
    *   `Require a pull request before merging` (Set required approving reviews to 1).
    *   `Do not allow bypassing the above settings` (Include administrators).

---

## Phase 5: Team Onboarding (For other developers)

When another developer clones this repository for the first time, they **must** run:

```bash
# Clone the repository
git clone <REMOTE_REPOSITORY_URL>

# Ensure LFS files are pulled properly
git lfs pull
```

If they have not installed LFS, they can run the following command:
```bash
git lfs install --system
```

---