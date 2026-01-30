<%*
const decisionTitle = await tp.system.prompt("Decision title", "", true);
await tp.file.rename(`Decision -- ${decisionTitle}`);
-%>
---
type: decision
title: "<% decisionTitle %>"
date: <% tp.file.creation_date("YYYY-MM-DD") %>
status: proposed
decision_maker: ""
stakeholders: []
tags:
  - 🔖/decision
impact: medium
---

# Decision: <% decisionTitle %>

> [!warning] Decision Record
> **Date**: <% tp.file.creation_date("YYYY-MM-DD") %>
> **Status**: 🟡 Proposed
> **Impact**: Medium
> **Decision Maker**:

## Context & Background

### Problem Statement


### Constraints
-

### Success Criteria
-

---

## Options Considered

### Option 1:

**Pros:**
-

**Cons:**
-

**Estimated Cost/Effort**:

---

### Option 2:

**Pros:**
-

**Cons:**
-

**Estimated Cost/Effort**:

---

### Option 3:

**Pros:**
-

**Cons:**
-

**Estimated Cost/Effort**:

---

## Decision

### Selected Option


### Rationale


### Expected Outcomes
-

---

## Implementation Plan

### Action Items
- [ ] ⏫ Define implementation steps
- [ ] 🔼 Assign owners
- [ ] 🔼 Set timeline

### Timeline
- **Decision Date**:
- **Implementation Start**:
- **Target Completion**:

---

## Stakeholders & Communication

### Decision Makers
-

### Informed Parties
-

### Communication Plan
-

---

## Impact Assessment

### Affected Systems/Processes
-

### Affected Teams/People
-

### Risk Mitigation
-

---

## Follow-up & Review

### Review Date:

### Success Metrics
-

### Lessons Learned
_To be filled after implementation_


---

## Related Documentation

### Related Meetings
```dataview
TABLE date, file.link AS Meeting, summary
FROM "02_Meetings"
WHERE contains(file.outlinks, this.file.link)
SORT date DESC
```

### Related Entities

