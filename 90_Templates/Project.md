<%*
const projectName = await tp.system.prompt("Project name", "", true);
const projectCode = await tp.system.prompt("Project code (e.g., 3MLA)", "", false);
await tp.file.rename(`Project -- ${projectCode || projectName}`);
-%>
---
type: project
entity_type: project
name: <% projectCode || projectName %>
full_name: <% projectName %>
aliases: [<% projectCode ? `"${projectCode}"` : "" %>]
tags:
  - 📊/project
  - 🏷️/entity/project
created: <% tp.file.creation_date("YYYY-MM-DD") %>
modified: <% tp.file.last_modified_date("YYYY-MM-DD") %>
status: backlog
priority: medium
kanban_status: backlog
start_date:
target_date:
---

# Project: <% projectName %>

> [!info] Project Overview
> **Code**: <% projectCode || "N/A" %>
> **Status**: `= this.kanban_status`
> **Priority**: `= this.priority`
> **Created**: <% tp.file.creation_date("YYYY-MM-DD") %>

> [!tip] Kanban Status Values
> `backlog` → `planning` → `in-progress` → `review` → `completed` → `archived`

## Executive Summary


## Key Stakeholders

### Internal Team
-

### External Partners
-

### Suppliers
-

---

## Timeline & Milestones

| Milestone | Target Date | Status | Notes |
|-----------|-------------|--------|-------|
| Kickoff | | ⚪ | |
| Phase 1 | | ⚪ | |
| Phase 2 | | ⚪ | |
| Completion | | ⚪ | |

**Legend**: 🟢 Complete | 🟡 In Progress | 🔴 Blocked | ⚪ Not Started

---

## Scope & Deliverables

### In Scope
-

### Out of Scope
-

### Key Deliverables
-

---

## Resources

### Budget
- **Allocated**:
- **Spent**:
- **Remaining**:

### Documentation
-

### Tools & Systems
-

---

## Risks & Issues

| Risk/Issue | Impact | Probability | Mitigation | Owner |
|------------|--------|-------------|------------|-------|
| | | | | |

---

## Related Meetings
```dataview
TABLE date, file.link AS Meeting, summary
FROM "02_Meetings"
WHERE contains(entities, this.file.link)
SORT date DESC
```

---

## Open Action Items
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

## Related Parts
```dataview
LIST
FROM "03_Entities/Parts"
WHERE contains(file.outlinks, this.file.link)
```

---

## Notes
