<%*
// ========================================
// CONFIGURATION: Update entity lists here
// ========================================
const SUPPLIERS = ["BWI", "Faurecia", "Murakami", "RESRG", "TS Tech"];
const PROJECTS = ["31MW", "3MAA", "3MBA", "3MLA", "T90W", "THRU", "TYAT"];

// 1. Collect inputs with better defaults
// Supplier selection with dropdown
const supplierChoices = [...SUPPLIERS, "Other (type manually)"];
const supplierSelected = await tp.system.suggester(
  supplierChoices, supplierChoices, false, "Select supplier"
);

let supplier;
if (supplierSelected === "Other (type manually)") {
  supplier = await tp.system.prompt("Supplier name", "", true);
} else {
  supplier = supplierSelected;
}

// Projects selection with multi-select pattern
const projectChoices = [...PROJECTS, "None", "Enter custom list..."];
const proj1 = await tp.system.suggester(
  projectChoices, projectChoices, false, "Select first project (or None)"
);

let projInput = "";
if (proj1 === "None") {
  projInput = "";
} else if (proj1 === "Enter custom list...") {
  projInput = await tp.system.prompt("Projects (comma-separated)", "");
} else {
  // Offer second project
  const proj2Choices = [...PROJECTS.filter(p => p !== proj1), "None", "Add more..."];
  const proj2 = await tp.system.suggester(
    proj2Choices, proj2Choices, false, "Select second project (optional)"
  );

  if (proj2 === "None") {
    projInput = proj1;
  } else if (proj2 === "Add more...") {
    projInput = proj1 + "," + await tp.system.prompt("Additional projects", "");
  } else {
    projInput = proj1 + "," + proj2;
  }
}
const partsInput = await tp.system.prompt("Parts (comma-separated, optional)", "");
const meetingTopic = await tp.system.prompt("Meeting topic", "", true);
const meetingTime = await tp.system.prompt("Meeting time (HH:MM, optional)", "");
const attendeesInput = await tp.system.prompt("Attendees (comma-separated)", "");

const date = tp.date.now("YYYY-MM-DD");
const dateFormatted = tp.date.now("YYYY-MM-DD dddd");
const nextWeekDate = tp.date.now("YYYY-MM-DD", 7, tp.file.creation_date(), "YYYY-MM-DD");

// 2. Build target path with filename
const fileName = `${date} -- ${supplier} -- ${meetingTopic}`;
const monthFolder = tp.date.now("YYYY/MM-MMMM");
const targetPath = `02_Meetings/${monthFolder}/${fileName}`;

// 3. Move and rename in one operation
await tp.file.move(targetPath);

// 4. Process links
const projects = projInput ? projInput.split(",").map(p => `[[Project -- ${p.trim()}]]`) : [];
const parts = partsInput ? partsInput.split(",").map(p => `[[Part -- ${p.trim()}]]`) : [];
let entities = [`[[Supplier -- ${supplier}]]`];
if (projects.length > 0) entities.push(...projects);
if (parts.length > 0) entities.push(...parts);

// 5. Process attendees
const attendees = attendeesInput ? attendeesInput.split(",").map(a => a.trim()) : [];

// 6. Format as inline YAML array
const entitiesYaml = JSON.stringify(entities);
const attendeesYaml = JSON.stringify(attendees);
-%>
---
type: meeting
meeting_type: supplier
created: <% tp.file.creation_date("YYYY-MM-DD") %>
modified: <% tp.file.last_modified_date("YYYY-MM-DD") %>
date: <% date %>
time: <% meetingTime || "TBD" %>
title: "<% meetingTopic %>"
entities: <%- entitiesYaml %>
attendees: <%- attendeesYaml %>
status: triage
summary: ""
tags:
  - 📝/meeting/supplier
  - 🏢/<% supplier.toLowerCase() %>
next_meeting:
---

# <% dateFormatted %> — <% meetingTopic %>

> [!abstract] Meeting Info
> **Date**: `= this.date`
> **Time**: `= this.time`
> **Supplier**: `= this.entities[0]`
> **Attendees**: `= join(this.attendees, ", ")`
> **Related**: `= join(this.entities, ", ")`

## Quick Summary
_Brief overview of the meeting's purpose and outcomes_


## Discussion Log
| # | Concern / Topic | Next Steps | Owner | Due | Status |
|---|------------------|------------|-------|-----|--------|
| 1 | | | | | 🟡 |

**Legend**: 🟢 Complete | 🟡 In Progress | 🔴 Blocked | ⚪ Not Started

## Key Decisions
Key-Decision::

## Action Items
- [ ] ⏫ High priority task 📅 <% nextWeekDate %>
- [ ] 🔼 Medium priority task 📅 <% nextWeekDate %>
- [ ] 🔽 Low priority task

## Inline Fields
Action-Owner::
Next-Review::

## Follow-up
- **Next Meeting**:
- **Topics for Next Time**:
  -

---

## Related Meetings
```dataview
TABLE date, summary
FROM "02_Meetings"
WHERE contains(entities, this.entities[0])
  AND file.name != this.file.name
SORT date DESC
LIMIT 5
```
