---
type: index
tags:
  - home
  - index
---

# 🏠 NMD Notes Home

> [!abstract] Welcome
> This is your central hub for NMD project management, meetings, and entity tracking.

---

## 📊 Dashboards

### Core Dashboards
- [[Triage|📥 Triage Inbox]] ⭐ *NEW*
- [[Actions|📋 Open Action Items]]
- [[Recent Meetings|📅 Recent Meetings]]

### By Entity Type
- [[By Supplier|🏢 By Supplier]]
- [[By Project|🎯 By Project]]
- [[Entity Overview|🗂️ Entity Overview]]

### Reviews & Analysis
- [[Weekly Review|📋 Weekly Review]]
- [[Monthly Summary|📊 Monthly Summary]]

### Resources
- [[Dataview Examples|🔍 Dataview Examples]]

---

## ⚡ Quick Actions

### Create New Note
- **New Meeting**: Use Meeting template from Templates
- **New Entity**: Use Entity template from Templates
- **Quick Capture**: Use Capture template for inbox items
- **New Project**: Use Project template from Templates
- **Decision Log**: Use Decision template for important decisions

---

## 📁 Key Sections

### [[00_Inbox|📥 Inbox]]
Unprocessed notes and quick captures

### [[02_Meetings|🤝 Meetings]]
All meeting notes organized by date

### [[03_Entities|🗂️ Entities]]
- [[03_Entities/Suppliers|Suppliers]]
- [[03_Entities/Projects|Projects]]
- [[03_Entities/Parts|Parts]]
- [[03_Entities/People|People]]
- [[03_Entities/Activities|Activities]]
- [[03_Entities/ScheduleItems|Schedule Items]]

### [[04_Notes|📝 General Notes]]
Reference materials and documentation

### [[05_Daily|📅 Daily Notes]]
Daily logs and task tracking (configured with Periodic Notes)

### [[99_Archive|📦 Archive]]
Completed or outdated items

---

## 📈 Recent Activity

### Latest Meetings (Last 7 Days)
```dataview
TABLE date, title, summary
FROM "02_Meetings"
WHERE date >= date(now) - dur(7 days)
SORT date DESC
LIMIT 5
```

### Recently Modified Notes
```dataview
TABLE file.mtime as "Last Modified", type
FROM ""
WHERE file.name != "HOME"
SORT file.mtime DESC
LIMIT 10
```

---

## 🎯 Current Focus

### Active Projects
```dataview
TABLE status, target_date as "Target", priority
FROM "03_Entities/Projects"
WHERE status = "active"
SORT priority DESC, target_date ASC
```

### Urgent Action Items
```tasks
not done
path includes 02_Meetings
due before in 3 days
sort by due
limit 10
```

---

## 📚 Templates

All templates are located in [[90_Templates|Templates folder]]:
- **Meeting.md** - For meeting notes with automatic entity linking
- **Entity.md** - For suppliers, people, parts, activities, etc.
- **Project.md** - For comprehensive project tracking
- **Decision.md** - For decision logs and rationale
- **Capture.md** - For quick inbox captures
- **Daily.md** - For daily notes (auto-created by Periodic Notes)

---

## 🏷️ Tags Overview

```dataview
TABLE length(rows) as "Count"
FROM ""
FLATTEN file.tags as tag
WHERE tag
GROUP BY tag
SORT length(rows) DESC
LIMIT 15
```

---

## 📊 Statistics

```dataviewjs
const meetings = dv.pages('"02_Meetings"').length;
const entities = dv.pages('"03_Entities"').length;
const inbox = dv.pages('"00_Inbox"').length;
const daily = dv.pages('"05_Daily"').length;
const archived = dv.pages('"99_Archive"').length;

// Calculate tasks
let openTasks = 0;
let completedTasks = 0;
for (let meeting of dv.pages('"02_Meetings"')) {
    for (let task of meeting.file.tasks) {
        if (task.completed) completedTasks++;
        else openTasks++;
    }
}

dv.paragraph(`
- **Total Meetings**: ${meetings}
- **Total Entities**: ${entities}
- **Daily Notes**: ${daily}
- **Open Tasks**: ${openTasks}
- **Completed Tasks**: ${completedTasks}
- **Inbox Items**: ${inbox}
- **Archived Items**: ${archived}
`);
```

---

---

## 💡 Getting Started

### First Time Setup
1. ✅ **Periodic Notes Configured**: Daily notes will auto-create in `05_Daily/`
2. 📝 **Create Your First Meeting**: Use the Meeting template
3. 🗂️ **Add Key Entities**: Create supplier and project notes
4. 📊 **Explore Dashboards**: Check out the various dashboard views

### Daily Workflow
1. **Morning**: Open today's daily note (auto-created)
2. **During Day**: Create meeting notes as needed
3. **End of Day**: Process [[Triage|Triage Inbox]] - review meetings, extract actions
4. **Throughout**: Check [[Actions|Action Items]] dashboard
5. **Weekly**: Review [[Weekly Review|Weekly Review]] dashboard
6. **Monthly**: Check [[Monthly Summary|Monthly Summary]]

### Best Practices
- Link entities in meeting notes for automatic tracking
- Use priority symbols: `⏫` high, `🔼` medium, `🔽` low
- Use checkboxes with due dates: `- [ ] ⏫ Task 📅 2026-02-01`
- Use inline fields for key decisions: `Key-Decision:: approved budget`
- Process [[Triage|triage inbox]] daily - nothing stays in triage!
- Archive old notes quarterly

---

*Last updated: Enhanced with comprehensive dashboards and tools*
