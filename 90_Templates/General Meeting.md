<%*
// ========================================
// CONFIGURATION: Update entity lists here
// ========================================
const PROJECTS = ["31MW", "3MAA", "3MBA", "3MLA", "T90W", "THRU", "TYAT"];
const PEOPLE = ["John Doe"];  // Update with actual people names

// 1. Collect inputs
const meetingTopic = await tp.system.prompt("Meeting topic", "", true);

const meetingType = await tp.system.suggester(
  ["Team Meeting", "Project Review", "1-on-1", "Planning Session", "Standup", "Other"],
  ["team", "project-review", "one-on-one", "planning", "standup", "other"],
  false,
  "Meeting type"
);

const meetingTime = await tp.system.prompt("Meeting time (HH:MM, optional)", "");
const attendeesInput = await tp.system.prompt("Attendees (comma-separated)", "");

// Optional entity links
// Projects selection with dropdown
const projectChoices = [...PROJECTS, "None", "Enter manually..."];
const projChoice = await tp.system.suggester(
  projectChoices, projectChoices, false, "Related project (optional)"
);

let projInput = "";
if (projChoice === "None") {
  projInput = "";
} else if (projChoice === "Enter manually...") {
  projInput = await tp.system.prompt("Related projects (comma-separated)", "");
} else {
  projInput = projChoice;
}

// People selection with dropdown
const peopleChoices = [...PEOPLE, "None", "Enter manually..."];
const peopleChoice = await tp.system.suggester(
  peopleChoices, peopleChoices, false, "Related people (optional)"
);

let peopleInput = "";
if (peopleChoice === "None") {
  peopleInput = "";
} else if (peopleChoice === "Enter manually...") {
  peopleInput = await tp.system.prompt("Related people (comma-separated)", "");
} else {
  peopleInput = peopleChoice;
}
const otherEntitiesInput = await tp.system.prompt("Other entities (comma-separated, optional)", "");

const date = tp.date.now("YYYY-MM-DD");
const dateFormatted = tp.date.now("YYYY-MM-DD dddd");
const nextWeekDate = tp.date.now("YYYY-MM-DD", 7, tp.file.creation_date(), "YYYY-MM-DD");

// 2. Build target path with filename
const fileName = `${date} -- ${meetingTopic}`;
const monthFolder = tp.date.now("YYYY/MM-MMMM");
const targetPath = `02_Meetings/${monthFolder}/${fileName}`;

// 3. Move and rename in one operation
await tp.file.move(targetPath);

// 4. Process links (all optional)
let entities = [];
if (projInput) {
  const projects = projInput.split(",").map(p => `[[Project -- ${p.trim()}]]`);
  entities.push(...projects);
}
if (peopleInput) {
  const people = peopleInput.split(",").map(p => `[[Person -- ${p.trim()}]]`);
  entities.push(...people);
}
if (otherEntitiesInput) {
  const others = otherEntitiesInput.split(",").map(e => `[[${e.trim()}]]`);
  entities.push(...others);
}

// 5. Process attendees
const attendees = attendeesInput ? attendeesInput.split(",").map(a => a.trim()) : [];

// 6. Format as inline YAML array
const entitiesYaml = entities.length > 0 ? JSON.stringify(entities) : "[]";
const attendeesYaml = JSON.stringify(attendees);
-%>
---
type: meeting
meeting_type: <% meetingType %>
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
  - 📝/meeting/<% meetingType %>
next_meeting:
---

# <% dateFormatted %> — <% meetingTopic %>

> [!abstract] Meeting Info
> **Date**: `= this.date`
> **Time**: `= this.time`
> **Type**: <% meetingType.charAt(0).toUpperCase() + meetingType.slice(1).replace("-", " ") %>
> **Attendees**: `= join(this.attendees, ", ")`
> **Related**: `= join(this.entities, ", ")`

## Quick Summary
_Brief overview of the meeting's purpose and outcomes_


## Discussion Log
| # | Topic / Discussion Point | Next Steps | Owner | Due | Status |
|---|--------------------------|------------|-------|-----|--------|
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
TABLE date, title, meeting_type as "Type"
FROM "02_Meetings"
WHERE file.name != this.file.name
  AND (
    contains(string(entities), string(this.entities))
    OR contains(title, this.title)
  )
SORT date DESC
LIMIT 5
```
