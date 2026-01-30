# 📥 Triage Inbox

> [!abstract] Purpose
> Process all items in triage status. Nothing should stay in triage - review it, extract action items, then mark as completed.

---

## 🔴 Needs Processing

### Meetings to Review
```dataview
TABLE
  date,
  title as "Meeting",
  entities as "Related"
FROM "02_Meetings"
WHERE status = "triage"
SORT date DESC
```

### Captures to Process
```dataview
TABLE
  created as "Captured",
  Category as "Category"
FROM "00_Inbox"
WHERE status = "triage" OR processed = false
SORT file.ctime DESC
```

---

## 🟡 In Processing

### Currently Being Reviewed
```dataview
TABLE
  date,
  title as "Title",
  type as "Type"
FROM ""
WHERE status = "processing"
SORT file.mtime DESC
```

---

## 📊 Triage Metrics

```dataviewjs
// Count items by status from specific folders (matches display queries above)
const triageMeetings = dv.pages('"02_Meetings"')
    .where(p => p.status === "triage");

const triageCaptures = dv.pages('"00_Inbox"')
    .where(p => p.status === "triage" || p.processed === false);

const processingItems = dv.pages()
    .where(p => p.status === "processing");

const meetings = triageMeetings.length;
const captures = triageCaptures.length;
const total = meetings + captures;

dv.paragraph(`
### Current Inbox Status
- **Meetings to Review**: ${meetings}
- **Captures to Process**: ${captures}
- **Currently Processing**: ${processingItems.length}
- **Total in Triage**: ${total}
`);

if (total === 0) {
    dv.paragraph("✅ **Inbox Zero!** All items have been processed.");
}
```

---

## 📝 Processing Workflow

> [!tip] Triage Steps
> 1. **Review** the meeting/capture content
> 2. **Extract** action items (add 📅 due dates)
> 3. **Link** to relevant entities
> 4. **Add** inline fields for key decisions
> 5. **Update** status to `completed`

### Quick Status Update
To mark an item as processed, change its frontmatter:
```yaml
status: triage     # → Change to
status: completed  # ← This
```

---

## 🔍 Recently Completed

### Last 5 Processed Items
```dataview
TABLE
  date,
  title as "Title",
  file.mtime as "Processed"
FROM "02_Meetings"
WHERE status = "completed"
SORT file.mtime DESC
LIMIT 5
```

---

## 🎯 Key Decisions This Week

```dataview
TABLE
  file.link as "Meeting",
  Key-Decision as "Decision"
FROM "02_Meetings"
WHERE Key-Decision
  AND date >= date(now) - dur(7 days)
SORT date DESC
```

---

## ⏫ High Priority Tasks (From Triage)

```tasks
not done
(description includes ⏫) OR (priority is high)
path includes 02_Meetings
sort by due
limit 10
```

---

## 🔗 Quick Actions

- [[Actions|View All Action Items]]
- [[Weekly Review|Weekly Review]]
- [[HOME|Back to Home]]

---

*Process your triage inbox daily to stay on top of decisions and action items!*
