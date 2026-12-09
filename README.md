# Barony‑Character‑Planner

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-1d4ed8?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-4f46e5?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-db2777?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-e11d48?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0284c7?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

The **Barony‑Character‑Planner** is a lightweight, cross‑platform tool that helps players of the strategy‑role‑playing game *Barony* design, refine, and manage their character builds. Whether you’re a casual player who wants a quick character sheet or a serious strategist looking to optimize stats, skills, and equipment, this planner gives you an intuitive interface, powerful data‑driven insights, and the ability to export your plans in multiple formats.

---

## Overview

In *Barony*, character progression is a complex interplay between base attributes, skill trees, equipment, and class‑specific perks. The official game client provides a basic character editor, but it lacks advanced visualization, comparison tools, and the ability to simulate long‑term builds. The Barony‑Character‑Planner fills that gap by offering:

- **Comprehensive attribute and skill management** – view, edit, and track changes across multiple builds.
- **Dynamic stat calculation** – instantly recalculate derived stats (e.g., damage, defense, movement) when you tweak a skill or equip an item.
- **Build comparison** – overlay multiple builds side‑by‑side to identify strengths and weaknesses.
- **Export & import** – save builds as JSON, CSV, or plain text for sharing or backup.
- **Cross‑platform GUI** – runs on Windows, macOS, and Linux via a single executable.

The project is written in Python 3.11+ and uses the `PySide6` framework for the UI, `pydantic` for data validation, and `jsonschema` for ensuring compatibility with the game's data files. All source code is open‑source under the MIT license, and contributions are welcome.

---

## Key Features

- **Drag‑and‑Drop Skill Tree**
 Click, drag, and drop skill nodes to rearrange or preview potential builds. Hover over nodes to see detailed descriptions, prerequisites, and cooldowns.

- **Live Stat Dashboard**
 A real‑time dashboard displays all core stats (Strength, Agility, Intelligence, etc.) and derived metrics such as attack power, critical chance, and health regeneration. Changes to any node or equipment immediately update the dashboard.

- **Equipment Slot Manager**
 Equip items from the game’s database or custom items you create. The planner automatically applies stat bonuses, weight, and restrictions, and highlights any conflicts (e.g., two‑handed weapons with shields).

- **Build History & Versioning**
 Every change you make is recorded in a history log. You can revert to any previous state, compare two versions, or merge changes from different branches of a build.

- **Export to Multiple Formats**
 Export your build to JSON (compatible with the game’s import tool), CSV for spreadsheet analysis, or a plain text summary for quick reference.

- **Import Existing Builds**
 Load builds created in earlier versions of the planner or exported from the game’s editor. The import tool automatically resolves deprecated fields and warns about missing data.

- **Stat‑Optimization Engine**
 A built‑in optimizer suggests the most efficient skill and equipment combinations to reach a target stat threshold (e.g., “Maximize damage while keeping health above 2000”).

- **Cross‑Platform Packaging**
 A single bundled executable is available for Windows, macOS, and Linux. No additional dependencies are required beyond the standard runtime libraries.

- **Extensible Plugin System**
 Developers can write plugins to add new skill trees, custom stat calculations, or integrate with external services (e.g., community build databases).

---

## Configuration

The planner reads its configuration from a `config.yaml` file located in the same directory as the executable (or in the user’s home directory under `.barony-character-planner/`). The file is optional; the application will use default settings if it is missing.

```yaml
# config.yaml
theme: "dark" # Options: light, dark, system
default_save_path: "./builds"
auto_update: true # Check for updates on startup
language: "en_US" # Locale code
```

### Available Options

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `theme` | string | UI color scheme | `system` |
| `default_save_path` | string | Directory for exported builds | Current working directory |
| `auto_update` | boolean | Enable/disable update checks | `true` |
| `language` | string | Locale for UI strings | `en_US` |

You can edit the configuration file with any text editor. The application watches the file for changes and reloads settings automatically.

---

## Usage

### 1. Launch the Application

```bash
# Windows
.\BaronyCharacterPlanner.exe

# macOS
./BaronyCharacterPlanner.app/Contents/MacOS/BaronyCharacterPlanner

# Linux
./BaronyCharacterPlanner
```

Upon first launch, the application will create a default `config.yaml` in your user directory if one does not exist.

### 2. Create a New Build

1. Click **File → New Build**.
2. Give your build a name (e.g., *“Nightmare Knight”*) and choose a class from the dropdown.
3. The skill tree will load with all nodes locked.

### 3. Allocate Skill Points

- **Drag‑and‑Drop**: Drag a skill node to a free slot.
- **Right‑Click**: Open the context menu to unlock prerequisites or set a skill to “locked”.
- **Hotkeys**: Use `Ctrl + N` to unlock the next available node, `Ctrl + Shift + N` to unlock all prerequisites.

The skill point counter updates in real time. If you exceed the available points, the application will warn you and prevent the action.

### 4. Equip Items

1. Open the **Equipment** panel.
2. Drag an item from the list into the appropriate slot (e.g., *“Sword of Dawn”* into the *Weapon* slot).
3. The stat dashboard will reflect the item’s bonuses instantly.

If you have a custom item, click **Import Item** and provide a JSON file that follows the schema:

```json
{
 "name": "Custom Bow",
 "type": "Weapon",
 "damage": 35,
 "weight": 4.5,
 "attributes": {
    "strength": 5,
    "agility": 3
 },
 "description": "A lightweight bow favored by scouts."
}
```

### 5. Review the Dashboard

The right‑hand panel shows:

- **Base Stats** – Strength, Agility, Intelligence, etc.
- **Derived Stats** – Attack, Defense, Accuracy, Health, Mana.
- **Equipment Slots** – Current item in each slot with a quick‑view tooltip.
- **Build Summary** – Total skill points spent, remaining points, and a short description.

### 6. Export Your Build

1. Click **File → Export**.
2. Choose the desired format: JSON, CSV, or Text.
3. Select the destination folder (defaults to the path in `config.yaml`).

The exported file can be imported back into the planner or shared with the community.

### 7. Import an Existing Build

- **File → Import**
- Browse for a JSON file created by the planner or exported from the game’s editor.
- The application will validate the file, resolve any missing fields, and load the build into a new tab.

### 8. Using the Optimizer

1. Click **Tools → Optimize**.
2. Set target stat thresholds (e.g., *Attack ≥ 120*, *Health ≥ 2500*).
3. Choose optimization goals: *“Maximize Damage”*, *“Balance Stats”*, or *“Minimize Weight”*.
4. Click **Run**. The optimizer will suggest a set of skill points and equipment that best meet your criteria.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Application crashes on launch | Missing runtime libraries | Re‑install the latest runtime (Python 3.11+). |
| Skill tree nodes do not unlock | Prerequisites not met | Ensure prerequisite nodes are unlocked first. |
| Exported JSON is empty | No build selected | Select a build tab before exporting. |
| Dashboard shows negative health | Over‑equipped weight penalty | Reduce weight or adjust gear. |
| Import fails with “Invalid schema” | File format mismatch | Verify the JSON schema or use the built‑in validator. |

If the issue persists, check the log file located in `~/.barony-character-planner/logs/` for detailed error messages.

---
