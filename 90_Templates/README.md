# Templates Guide

This folder contains 7 reusable templates for creating consistent notes.

## Templates

### Supplier Meeting.md
**Use for**: Meetings with suppliers
**Prompts**: Supplier, Projects, Parts, Topic, Time, Attendees
**Creates**: `YYYY-MM-DD -- SUPPLIER -- TOPIC.md` in 02_Meetings/YYYY/MM-Month/
**Features**: Auto-links to supplier entity, tracks supplier-related projects and parts

### General Meeting.md
**Use for**: Internal meetings, team meetings, 1-on-1s, planning sessions
**Prompts**: Topic, Meeting Type, Time, Attendees, Optional entity links
**Creates**: `YYYY-MM-DD -- TOPIC.md` in 02_Meetings/YYYY/MM-Month/
**Features**: Flexible entity linking, meeting type categorization (team, project-review, one-on-one, planning, standup)

### Entity.md
**Use for**: Suppliers, People, Activities, Schedule Items (not Projects - use Project.md)
**Prompts**: Entity type, Entity name
**Creates**: `TYPE -- NAME.md` in appropriate 03_Entities/ subfolder

### Project.md
**Use for**: Project tracking with comprehensive structure
**Prompts**: Project name, Project code
**Creates**: `Project -- CODE.md` in 03_Entities/Projects/

### Decision.md
**Use for**: Important decision documentation (ADR format)
**Prompts**: Decision title
**Creates**: `Decision -- TITLE.md` in 04_Notes/ or 02_Meetings/

### Daily.md
**Use for**: Daily journal entries (auto-created by Periodic Notes)
**Auto-creates**: `YYYY-MM-DD.md` in 05_Daily/

### Capture.md
**Use for**: Quick inbox captures for later processing
**Use**: Manual file creation, then apply template

## How to Use Templates

1. Create new note or use keyboard shortcut
2. Open command palette (Ctrl/Cmd + P)
3. Type "Templater: Insert Template"
4. Select the template
5. Answer the prompts
6. Template auto-creates and renames the file

## Maintaining Entity Dropdowns

Several templates use dropdown menus for entity selection (suppliers, projects, people) to improve speed and consistency. These dropdowns use **static arrays** defined at the top of each template file.

### Current Entity Counts
- **Suppliers**: 5 (BWI, Faurecia, Murakami, RESRG, TS Tech)
- **Projects**: 7 (31MW, 3MAA, 3MBA, 3MLA, T90W, THRU, TYAT)
- **People**: 1 (placeholder - update as needed)

### When to Update Entity Lists

**Immediate Update (for frequent entities)**:
- New supplier you'll meet with regularly
- New project that appears in multiple meetings
- Team member you'll reference often

**Weekly Review (for consistency)**:
- Compare template arrays with actual entities in `03_Entities/` folders
- Add any entities used 3+ times in the past week
- Remove entities that are no longer active

### How to Update Entity Lists

1. **Open the template file**:
   - `Supplier Meeting.md` for suppliers and projects
   - `General Meeting.md` for projects and people

2. **Find the CONFIGURATION section** at the top (lines 2-6):
   ```javascript
   // CONFIGURATION: Update entity lists here
   const SUPPLIERS = ["BWI", "Faurecia", "Murakami", "RESRG", "TS Tech"];
   const PROJECTS = ["31MW", "3MAA", "3MBA", "3MLA", "T90W", "THRU", "TYAT"];
   ```

3. **Add the new entity** to the appropriate array:
   ```javascript
   const SUPPLIERS = [..., "NewSupplier"];
   const PROJECTS = [..., "NewProject"];
   const PEOPLE = [..., "New Person"];
   ```

4. **Save the template**

### Using the Fallback Option

All dropdowns include fallback options ("Other (type manually)", "Enter manually...", "Enter custom list...") for:
- **One-time entities**: Rarely-used suppliers, temporary projects
- **New entities**: Before adding them to the static list
- **Multiple entities**: When you need to enter a comma-separated list

The fallback option works identically to the old text prompt behavior, so your workflow doesn't change.

### Templates Using Dropdowns

| Template | Dropdowns | Arrays to Maintain |
|----------|-----------|-------------------|
| **Supplier Meeting.md** | Suppliers, Projects | `SUPPLIERS`, `PROJECTS` |
| **General Meeting.md** | Projects, People | `PROJECTS`, `PEOPLE` |

**Note**: The `PROJECTS` array appears in both templates and should be kept synchronized.
