# 🏢 By Supplier Dashboard

> [!abstract] Overview
> This dashboard provides a comprehensive view of all supplier-related activity including meetings, action items, projects, and parts.

---

## 📊 Supplier Summary

### All Suppliers
```dataview
TABLE
  status,
  created as "Created",
  file.mtime as "Last Modified"
FROM "03_Entities/Suppliers"
SORT status ASC, name ASC
```

---

## 📈 Meeting Activity by Supplier

### Meeting Count by Supplier
```dataview
TABLE
  rows.file.link as "Meetings",
  length(rows) as "Count",
  max(rows.date) as "Last Meeting"
FROM "02_Meetings"
FLATTEN entities as entity
WHERE meta(entity).path AND contains(meta(entity).path, "Suppliers")
GROUP BY entity
SORT length(rows) DESC
```

### Recent Meetings by Supplier
```dataview
TABLE
  date,
  title as "Meeting",
  summary,
  attendees
FROM "02_Meetings"
WHERE entities
FLATTEN entities as supplier
WHERE contains(string(supplier), "Supplier")
SORT date DESC
LIMIT 20
```

---

## ✅ Action Items by Supplier

### Open Action Items
```dataviewjs
const meetings = dv.pages('"02_Meetings"');
const supplierTasks = new Map();

for (let meeting of meetings) {
    if (meeting.entities) {
        const suppliers = meeting.entities.filter(e =>
            e.path && e.path.includes("Suppliers")
        );

        for (let supplier of suppliers) {
            const supplierName = supplier.path || supplier;
            if (!supplierTasks.has(supplierName)) {
                supplierTasks.set(supplierName, []);
            }
            const openTasks = meeting.file.tasks.filter(t => !t.completed);
            if (openTasks.length > 0) {
                supplierTasks.get(supplierName).push({
                    meeting: meeting.file.link,
                    tasks: openTasks
                });
            }
        }
    }
}

// Sort by number of tasks
const sorted = Array.from(supplierTasks.entries())
    .sort((a, b) => {
        const aCount = a[1].reduce((sum, m) => sum + m.tasks.length, 0);
        const bCount = b[1].reduce((sum, m) => sum + m.tasks.length, 0);
        return bCount - aCount;
    });

if (sorted.length === 0) {
    dv.paragraph("_No open action items_");
} else {
    for (let [supplier, meetingData] of sorted) {
        const totalTasks = meetingData.reduce((sum, m) => sum + m.tasks.length, 0);
        dv.header(3, `${supplier} (${totalTasks} tasks)`);

        for (let data of meetingData) {
            dv.paragraph(`**From ${data.meeting}:**`);
            dv.taskList(data.tasks, false);
        }
    }
}
```

---

## 🎯 Projects by Supplier

### Supplier-Project Relationships
```dataview
TABLE
  entity as "Related Supplier",
  status,
  target_date as "Target Date"
FROM "03_Entities/Projects"
WHERE entity_type = "project"
FLATTEN file.outlinks as entity
WHERE contains(string(entity), "Supplier")
SORT status ASC, target_date ASC
```

---

## 🔧 Parts by Supplier

### Supplier-Part Relationships
```dataview
TABLE
  entity as "Related Supplier",
  status
FROM "03_Entities/Parts"
FLATTEN file.outlinks as entity
WHERE contains(string(entity), "Supplier")
SORT entity ASC
```

---

## 📊 Supplier Metrics

### Supplier Engagement Overview
```dataviewjs
const suppliers = dv.pages('"03_Entities/Suppliers"');
const meetings = dv.pages('"02_Meetings"');

const metrics = [];

for (let supplier of suppliers) {
    // Count meetings
    const supplierMeetings = meetings.filter(m =>
        m.entities && m.entities.some(e =>
            e.path === supplier.file.path
        )
    );

    // Count open tasks
    let openTasks = 0;
    for (let meeting of supplierMeetings) {
        openTasks += meeting.file.tasks.filter(t => !t.completed).length;
    }

    // Find last meeting
    const lastMeeting = supplierMeetings.length > 0
        ? supplierMeetings.sort((a, b) => b.date - a.date)[0].date
        : null;

    metrics.push([
        supplier.file.link,
        supplierMeetings.length,
        openTasks,
        lastMeeting ? lastMeeting.toString() : "Never",
        supplier.status || "unknown"
    ]);
}

// Sort by meeting count
metrics.sort((a, b) => b[1] - a[1]);

dv.table(
    ["Supplier", "Meetings", "Open Tasks", "Last Meeting", "Status"],
    metrics
);
```

---

## 🔍 Supplier Deep Dive

### Select a Supplier
_Click on any supplier above to see detailed information in their entity note._

### Most Active Suppliers (Last 30 Days)
```dataview
TABLE
  length(rows) as "Meetings",
  max(rows.date) as "Last Meeting"
FROM "02_Meetings"
WHERE date >= date(now) - dur(30 days)
FLATTEN entities as entity
WHERE meta(entity).path AND contains(meta(entity).path, "Suppliers")
GROUP BY entity
SORT length(rows) DESC
LIMIT 10
```

---

## 📅 Upcoming Supplier Meetings

### Next 7 Days
```dataview
TABLE
  date,
  title as "Meeting",
  entities as "Suppliers",
  time
FROM "02_Meetings"
WHERE date >= date(now) AND date <= date(now) + dur(7 days)
WHERE entities
SORT date ASC
```

---

## 🎨 Quick Actions

- Create new supplier: Use [[90_Templates/Entity|Entity Template]]
- Schedule meeting: Use [[90_Templates/Meeting|Meeting Template]]
- View all suppliers: Browse [[03_Entities/Suppliers|Suppliers Folder]]
- View all meetings: Check [[Recent Meetings|Recent Meetings Dashboard]]

---

[[HOME|← Back to Home]]
