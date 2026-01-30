# Vault Improvement Recommendations

This document captures improvement recommendations based on comparing your vault system to methodologies from Medium articles and research into potential Obsidian alternatives.

---

## Medium Article Comparison Summary

### Your System vs. Article Methodology

| Feature | Article | Your System | Winner |
|---------|---------|-------------|--------|
| Organization | Loose folders + tags | Strict 00-99 hierarchy | ✅ You |
| Dashboards | Basic Dataview | 9 comprehensive dashboards | ✅ You |
| Meeting Status | Triage → Done workflow | Hardcoded "completed" | ✅ Them |
| Project Management | Kanban boards | Static tables | ✅ Them |
| Task Tracking | Priority symbols, statuses | Basic due dates | ✅ Them |

### Key Insight

Your vault already has excellent foundations (8/10 rating). The article's methodology excels in **workflow dynamism** - treating notes as living documents that progress through states rather than static records.

---

## High-Value Features to Adopt

### 1. Triage Workflow
**Current**: Meetings created with `status: completed`
**Recommended**: Start meetings as `status: triage`

```yaml
---
status: triage  # Not "completed" - needs review
---
```

Workflow: `triage` → `processing` → `completed`

This creates a "inbox zero" style system for meeting notes, ensuring action items get extracted before a meeting is marked done.

### 2. Kanban Boards
**Current**: Static project tables
**Recommended**: Visual Kanban boards

Benefits:
- Drag-and-drop status changes
- Visual progress tracking
- Markdown-backed (portable)

**Plugin Options (as of 2025):**
| Plugin | Description |
|--------|-------------|
| **Kanban** | Most popular (2M+ downloads), search "kanban" |
| **Kanban Plus** | Newer fork with extra features |
| **CardBoard** | Alternative card-based view |

> ⚠️ **Note**: The "Projects" plugin by Marcus Olsson was discontinued in May 2025 and removed from the community plugin list.

### 3. Enhanced Task Metadata
**Current**: Basic `due::` dates
**Recommended**: Full task symbols and statuses

```markdown
- [ ] Basic task
- [/] In-progress task
- [x] Completed task
- [-] Cancelled task

Priority symbols:
- [ ] ⏫ High priority task
- [ ] 🔼 Medium priority
- [ ] 🔽 Low priority

Dates:
- [ ] Task ⏳ 2024-01-15 (scheduled)
- [ ] Task 📅 2024-01-20 (due)
- [ ] Task 🛫 2024-01-10 (start)
```

### 4. Inline Dataview Fields
**Current**: YAML frontmatter only
**Recommended**: Add inline fields for dynamic capture

```markdown
## Meeting Notes

Key-Decision:: Approved Q2 budget increase
Action-Owner:: John Smith
Next-Review:: 2024-02-01
```

Query these with:
```dataview
TABLE Key-Decision, Action-Owner
FROM "30-39 Meetings"
WHERE Key-Decision
```

### 5. Nested Emoji Tags
**Current**: Flat tag structure
**Recommended**: Hierarchical tags with visual prefixes

```markdown
#📝/meeting/supplier
#📝/meeting/internal
#🏢/resrg
#🏢/hap
#📊/project/active
#📊/project/completed
```

Benefits:
- Visual scanning in edit mode
- Hierarchical filtering (`#📝/meeting` gets all meetings)
- Consistent categorization

---

## Implementation Phases

### Phase 1: Quick Wins (This Week)
- [x] Change meeting template to `status: triage` ✅ Implemented
- [x] Add inline field examples to templates ✅ Implemented
- [ ] Install Tasks plugin if not present

### Phase 2: Workflow Enhancement (Next 2 Weeks)
- [ ] Install Kanban plugin (search "kanban" in community plugins)
- [ ] Create one Kanban board for active projects
- [x] Update task format to include priority symbols ✅ Implemented in templates

### Phase 3: Full Integration (Ongoing)
- [x] Gradually add nested emoji tags to new notes ✅ Templates updated with emoji tags
- [x] Create Dataview queries for inline fields ✅ Triage dashboard created
- [ ] Review and process triage items weekly

---

## ✅ Implementation Summary

**Completed on 2026-01-29:**

1. **Triage Workflow** - All meeting templates now start with `status: triage`
2. **Enhanced Task Metadata** - Priority symbols (⏫🔼🔽) added to all templates
3. **Inline Dataview Fields** - `Key-Decision::`, `Action-Owner::`, `Next-Review::` fields added
4. **Nested Emoji Tags** - All templates updated:
   - `📝/meeting/supplier` - Meeting tags
   - `🏢/supplier-name` - Supplier tags
   - `📊/project` - Project tags
   - `🏷️/entity/type` - Entity tags
   - `📅/daily` - Daily note tags
   - `📥/inbox` - Inbox/capture tags
   - `🔖/decision` - Decision tags
5. **Kanban-Ready Projects** - Added `kanban_status` field with workflow states
6. **Triage Dashboard** - New `01_Dashboards/Triage.md` created
7. **HOME.md Updated** - Added triage workflow to daily workflow and best practices