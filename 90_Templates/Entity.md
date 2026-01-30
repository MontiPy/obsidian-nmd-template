<%*
// 1. Interactive entity type selection
const entityType = await tp.system.suggester(
  ["Supplier", "Project", "Part", "Person", "Activity", "Schedule Item"],
  ["supplier", "project", "part", "person", "activity", "schedule-item"],
  false,
  "Select entity type"
);

// 2. Get the display name for the entity type
const typeDisplayName = entityType.charAt(0).toUpperCase() + entityType.slice(1).replace("-", " ");

// 3. Prompt for entity name
const entityName = await tp.system.prompt(`${typeDisplayName} name (e.g., RESRG, ABC123)`, "", true);

// 4. Auto-rename the file based on type and name
await tp.file.rename(`${typeDisplayName} -- ${entityName}`);
-%>
---
type: entity
entity_type: <% entityType %>
name: <% entityName %>
aliases: []
tags:
  - 🏷️/entity/<% entityType %>
created: <% tp.file.creation_date("YYYY-MM-DD") %>
modified: <% tp.file.last_modified_date("YYYY-MM-DD") %>
status: active
---

# <% typeDisplayName %> -- <% entityName %>

> [!info] Quick Info
> **Type**: <% typeDisplayName %>
> **Status**: Active
> **Created**: <% tp.file.creation_date("YYYY-MM-DD") %>

## Summary


## Key Metadata

### Contact Information
- **Primary Contact**:
- **Email**:
- **Phone**:

### Details
- **Location**:
- **Notes**:

---

## Related Entities

### Linked Projects


### Linked Suppliers


---

## Meetings linked to this entity
```dataview
TABLE date, file.link AS Meeting, summary
FROM "02_Meetings"
WHERE contains(entities, this.file.link)
SORT date DESC
```

---

## Open Action Items involving this entity
```dataviewjs
const tasks = await dv.pages('"02_Meetings"')
  .where(p => p.entities && p.entities.some(e => e.path === dv.current().file.path))
  .file.tasks
  .where(t => !t.completed);

if (tasks.length > 0) {
  dv.taskList(tasks, false);
} else {
  dv.paragraph("_No open action items_");
}
```

---

## Notes & History

```dataview
TABLE file.mtime as "Modified"
FROM "04_Notes"
WHERE contains(file.outlinks, this.file.link)
SORT file.mtime DESC
```
