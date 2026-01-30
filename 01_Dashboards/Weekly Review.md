# 📋 Weekly Review

> [!abstract] Purpose
> Use this dashboard every week to review progress, plan ahead, and maintain momentum across all projects and activities.

---

## 📅 This Week

**Week of**: `= date(now)`

---

## ✅ Accomplishments

### Completed Tasks This Week
```tasks
done
path includes 02_Meetings
done after last week
done before in 7 days
sort by done
```

### Meetings This Week
```dataview
TABLE
  date,
  title as "Meeting",
  entities as "Related",
  summary
FROM "02_Meetings"
WHERE date >= date(now) - dur(7 days) AND date <= date(now)
SORT date DESC
```

---

## 🎯 Focus Areas

### Key Projects This Week
```dataview
TABLE
  status,
  priority,
  target_date as "Deadline"
FROM "03_Entities/Projects"
WHERE status = "active"
SORT priority DESC, target_date ASC
LIMIT 5
```

### High Priority Action Items
```tasks
not done
path includes 02_Meetings
(due before in 7 days) OR (priority is high)
sort by priority, due
limit 10
```

---

## 📊 Weekly Metrics

### Meeting Summary
```dataviewjs
const now = new Date();
const weekAgo = new Date(now.getTime() - 7 * 24 * 60 * 60 * 1000);
const meetings = dv.pages('"02_Meetings"')
    .where(p => p.date && new Date(p.date) >= weekAgo && new Date(p.date) <= now);

const totalMeetings = meetings.length;
const suppliers = new Set();
const projects = new Set();

for (let meeting of meetings) {
    if (meeting.entities) {
        for (let entity of meeting.entities) {
            const entityStr = String(entity.path || entity);
            if (entityStr.includes("Supplier")) suppliers.add(entityStr);
            if (entityStr.includes("Project")) projects.add(entityStr);
        }
    }
}

dv.paragraph(`
- **Total Meetings**: ${totalMeetings}
- **Unique Suppliers**: ${suppliers.size}
- **Projects Discussed**: ${projects.size}
- **Average per Day**: ${(totalMeetings / 7).toFixed(1)}
`);
```

### Task Completion
```dataviewjs
const meetings = dv.pages('"02_Meetings"');
let totalTasks = 0;
let completedTasks = 0;
let completedThisWeek = 0;

const weekAgo = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000);

for (let meeting of meetings) {
    for (let task of meeting.file.tasks) {
        totalTasks++;
        if (task.completed) {
            completedTasks++;
            if (task.completion && new Date(task.completion) >= weekAgo) {
                completedThisWeek++;
            }
        }
    }
}

const openTasks = totalTasks - completedTasks;
const completionRate = totalTasks > 0
    ? Math.round((completedTasks / totalTasks) * 100)
    : 0;

dv.paragraph(`
- **Total Tasks**: ${totalTasks}
- **Open Tasks**: ${openTasks}
- **Completed Tasks**: ${completedTasks}
- **Completed This Week**: ${completedThisWeek}
- **Overall Completion Rate**: ${completionRate}%
`);
```

---

## 🔴 Needs Attention

### Overdue Items
```tasks
not done
path includes 02_Meetings
due before today
sort by due
```

### Projects Without Recent Activity
```dataviewjs
const projects = dv.pages('"03_Entities/Projects"')
    .where(p => p.status === "active");
const meetings = dv.pages('"02_Meetings"');
const weekAgo = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000);

const staleProjects = [];

for (let project of projects) {
    const projectMeetings = meetings.filter(m =>
        m.entities && m.entities.some(e =>
            e.path === project.file.path
        ) && m.date && new Date(m.date) >= weekAgo
    );

    if (projectMeetings.length === 0) {
        staleProjects.push([project.file.link, project.priority || "medium"]);
    }
}

if (staleProjects.length === 0) {
    dv.paragraph("_All active projects had activity this week!_ ✅");
} else {
    dv.table(
        ["Project", "Priority"],
        staleProjects
    );
}
```

### Suppliers Not Contacted This Week
```dataviewjs
const suppliers = dv.pages('"03_Entities/Suppliers"')
    .where(s => s.status === "active");
const meetings = dv.pages('"02_Meetings"');
const weekAgo = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000);

const uncontacted = [];

for (let supplier of suppliers) {
    const supplierMeetings = meetings.filter(m =>
        m.entities && m.entities.some(e =>
            e.path === supplier.file.path
        ) && m.date && new Date(m.date) >= weekAgo
    );

    if (supplierMeetings.length === 0) {
        // Check when last contacted
        const allMeetings = meetings.filter(m =>
            m.entities && m.entities.some(e => e.path === supplier.file.path)
        );

        const lastContact = allMeetings.length > 0
            ? allMeetings.sort((a, b) => new Date(b.date) - new Date(a.date))[0].date
            : null;

        uncontacted.push([
            supplier.file.link,
            lastContact ? lastContact.toString() : "Never"
        ]);
    }
}

if (uncontacted.length === 0) {
    dv.paragraph("_All active suppliers were contacted this week!_ ✅");
} else {
    dv.table(
        ["Supplier", "Last Contact"],
        uncontacted
    );
}
```

---

## 📅 Looking Ahead

### Next Week's Deadlines
```dataview
TABLE
  due as "Due Date",
  text as "Task"
FROM "02_Meetings"
FLATTEN file.tasks as task
WHERE !task.completed
WHERE task.due >= date(now) AND task.due <= date(now) + dur(14 days)
SORT task.due ASC
```

### Upcoming Meetings (Next 7 Days)
```dataview
TABLE
  date,
  title as "Meeting",
  entities as "Related",
  time
FROM "02_Meetings"
WHERE date > date(now) AND date <= date(now) + dur(7 days)
SORT date ASC
```

---

## 💭 Weekly Reflection

### Questions to Consider
- What went well this week?
- What could be improved?
- Are there any blockers affecting multiple projects?
- Which suppliers need more attention?
- Are any projects falling behind schedule?

### Action Items for Next Week
- [ ] Follow up on stale projects
- [ ] Contact unengaged suppliers
- [ ] Address overdue items
- [ ] Plan key meetings

---

## 🎨 Quick Actions

- View [[Actions|All Action Items]]
- View [[By Project|Projects Dashboard]]
- View [[By Supplier|Suppliers Dashboard]]
- View [[Recent Meetings|Recent Meetings]]
- Back to [[HOME|Home]]

---

*Review this dashboard every Monday morning or Friday afternoon to stay on track!*
