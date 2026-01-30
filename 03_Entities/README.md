# 🗂️ Entities

## Purpose
This folder serves as a database of all entities in your work ecosystem. Each entity has its own note with metadata, related meetings, and action items.

## Entity Types

### 📦 Suppliers
Companies or vendors you work with
- Naming: `Supplier -- COMPANY_NAME`
- Location: `03_Entities/Suppliers/`

### 🎯 Projects
Active or past projects
- Naming: `Project -- PROJECT_CODE`
- Location: `03_Entities/Projects/`

### 🔧 Parts
Components, materials, or products
- Naming: `Part -- PART_NAME`
- Location: `03_Entities/Parts/`

### 👥 People
Key contacts and stakeholders
- Naming: `Person -- FULL_NAME`
- Location: `03_Entities/People/`

### 📋 Activities
Recurring activities or workstreams
- Naming: `Activity -- ACTIVITY_NAME`
- Location: `03_Entities/Activities/`

### 📅 Schedule Items
Milestones, deadlines, or events
- Naming: `ScheduleItem -- ITEM_NAME`
- Location: `03_Entities/ScheduleItems/`

## Templates
Use the **Entity.md** template to create new entity notes. The template will:
- Prompt you to select entity type
- Auto-populate metadata fields
- Create sections for meetings and action items
- Set up Dataview queries for related content

Use the **Project.md** template for more detailed project tracking with:
- Timeline and milestones
- Stakeholder management
- Budget tracking
- Risk assessment

## How Entities Work
- Entities are linked from meeting notes via the `entities:` field
- Each entity note shows all meetings where it was mentioned
- Action items involving the entity are automatically displayed
- Entities can link to other entities (e.g., Supplier → Projects)

## Best Practices
- Create entity notes proactively for frequently mentioned items
- Keep the Summary section up-to-date
- Fill in contact information for suppliers and people
- Use consistent naming conventions
- Link related entities together

## Related
- [[HOME|← Back to Home]]
- [[90_Templates/Entity|Entity Template]]
- [[90_Templates/Project|Project Template]]
