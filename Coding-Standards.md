# NonVitari - C# Coding Standards

This document defines the official coding style and naming conventions for all C# scripts in NonVitari projects. These rules ensure code readability and maintain consistent integration with IDE tools like VS Code and Rider.

---

## 1. General Rules

*   **Language:** All code elements (classes, functions, variables, comments) must be written in **English**.
*   **Spacing:** Use **4 spaces** for indentation (do not use tabs).
*   **Braces:** Use **Allman style** (braces on a new line):
    ```csharp
    if (isAlive)
    {
        DoSomething();
    }
    ```

---

## 2. Naming Conventions

### A. Classes, Structs, Enums & Interfaces
Use **PascalCase** (Capitalize the first letter of each word).

| Element            | Rule                                      | Example                                         |
| :----------------- | :---------------------------------------- | :---------------------------------------------- |
| **Class / Struct** | `PascalCase` (Nouns)                      | `HealthSystem`, `PlayerController`              |
| **Enum Type**      | `PascalCase`                              | `PlayerTypes`, `GameState`                      |
| **Enum Value**     | `PascalCase`                              | `PlayerTypes.PlayerInput`, `GameState.MainMenu` |
| **Interface**      | `IPascalCase` (Starts with a capital `I`) | `IDamageable`, `IInteractable`                  |

### B. Functions / Methods
Use **PascalCase** and start with a verb.
*   `public void TakeDamage(int amount)`
*   `private void InitializeComponents()`

### C. Variables & Fields
The casing and prefixes depend strictly on access modifiers and Unity attributes:

| Modifier / Attribute            | Rule                                  | Example                            |
| :------------------------------ | :------------------------------------ | :--------------------------------- |
| **`public` / `protected`**      | `PascalCase`                          | `MaxHealth`, `CurrentState`        |
| **`private` / `internal`**      | `_camelCase` (Starts with underscore) | `_currentHealth`, `_movementSpeed` |
| **`[SerializeField] private`**  | `camelCase` (No underscore)           | `moveSpeed`, `healthConfig`        |
| **`const` / `static readonly`** | `ALL_CAPS`                            | `GRAVITY`                          |

---

## 3. Unity Specific Best Practices

### A. Script Structure & Ordering
To keep files clean, maintain the following top-to-bottom order inside every class:

1.  **Fields & Variables:**
    *   `[SerializeField]` fields first (grouped by context using `[Header]`).
    *   `public` / `protected` fields.
    *   `private` fields.
2.  **Unity Lifecycle Methods:** `Awake()`, `Start()`, `Update()`, `FixedUpdate()`, `OnEnable()`, `OnDisable()`.
3.  **Public Methods / Interface Implementations.**
4.  **Private Methods / Helper Functions.**

### B. Attributes
Always use Unity attributes to organize the Inspector for artists and designers:
*   Use `[Header("Section Name")]` to group variables visualy.
*   Use `[Tooltip("Description")]` to document what a variable does directly in the editor.
*   Use `[SerializeField]` instead of making fields `public` just to see them in the inspector. Keep data encapsulated.

Example:
```csharp
[Header("Movement Settings")]
[Tooltip("Top speed of the character in meters per second.")]
[SerializeField] private float maxSpeed = 5f;
```