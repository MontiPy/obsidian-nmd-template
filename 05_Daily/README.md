# 📅 Daily Notes

## Purpose
This folder contains daily notes for tracking daily activities, tasks, and reflections. Daily notes provide a chronological journal of your work and help maintain momentum across projects.

## Structure
Daily notes are organized by date:
```
05_Daily/
├── 2026-01-28.md
├── 2026-01-29.md
└── ...
```

## Using Daily Notes

### Creating Daily Notes
1. **Manual**: Use the Daily template from `90_Templates/Daily.md`
2. **Automatic**: Configure Periodic Notes plugin (see Configuration below)
3. **Calendar**: Click on a date in the Calendar plugin

### Daily Note Template
Each daily note includes:
- **Daily Standup**: Yesterday/Today/Blockers
- **Tasks**: Prioritized task list
- **Meetings Today**: Auto-populated from meeting notes
- **Quick Notes**: Capture thoughts and observations
- **Links & References**: Automatically shows backlinks

## Workflow

### Morning Routine
1. Open today's daily note (or create it)
2. Review yesterday's note
3. Fill in "Today" section with goals
4. Check meetings scheduled for today
5. Prioritize tasks

### During the Day
- Check off completed tasks
- Add quick notes and observations
- Link to meeting notes as they're created
- Capture blockers or issues

### Evening Review
- Mark completed tasks
- Note any carryover items for tomorrow
- Add reflections or learnings

## Configuration

### Periodic Notes Plugin Settings
To auto-create daily notes:

1. Open Settings → Periodic Notes
2. Enable "Daily Notes"
3. Set the following:
   - **Format**: `YYYY-MM-DD`
   - **Folder**: `05_Daily`
   - **Template**: `90_Templates/Daily.md`
   - **Open on startup**: (Optional) Enable to open today's note automatically

### Calendar Plugin
The Calendar plugin will automatically:
- Show dots for days with notes
- Allow clicking to create/open daily notes
- Use the configured template

## Best Practices

### Daily Note Tips
- Keep it simple - don't overthink it
- Use checkboxes for tasks
- Link liberally to meetings and entities
- Review yesterday's note each morning
- Keep notes focused on work activities

### What to Include
✅ Tasks and action items
✅ Meeting highlights (link to full meeting notes)
✅ Quick observations and learnings
✅ Blockers and issues
✅ Links to relevant entities and projects

### What NOT to Include
❌ Full meeting transcripts (use Meeting notes)
❌ Detailed project plans (use Project notes)
❌ Long-form documentation (use 04_Notes)

## Linking Strategy

### Link FROM Daily Notes
- Link to meeting notes: `[[2026-01-28 -- RESRG -- Weekly]]`
- Link to entities: `[[Supplier -- RESRG]]`
- Link to projects: `[[Project -- 3MLA]]`

### Link TO Daily Notes
- Meeting notes can reference the daily note
- Tasks can include date links
- Entities show backlinks from daily notes

## Archive Strategy

### Monthly Archival Process

**Every month (end of each month):**
1. Create archive folder: `99_Archive/Daily/YYYY/MM-Month/`
2. Move completed month's daily notes to archive
3. Keep current month active for easy access

**Example**: End of January 2026:
- Move all files from `05_Daily/2026-01-*.md`
- To: `99_Archive/Daily/2026/01-January/`

**Recommended**: Set monthly calendar reminder for first day of new month

### When to Archive
- Daily notes older than 3-6 months
- Can be moved to `99_Archive/Daily/YYYY/MM-Month/`
- Keep recent months readily accessible

### Archive Structure (Already Created)
```
99_Archive/
└── Daily/
    └── 2026/
        ├── 01-January/
        ├── 02-February/
        ├── 03-March/
        └── ... (through 12-December)
```

## Queries & Reviews

### This Week's Notes
```dataview
LIST
FROM "05_Daily"
WHERE file.name >= string(date(now) - dur(7 days))
SORT file.name DESC
```

### Notes with Incomplete Tasks
```dataview
TASK
FROM "05_Daily"
WHERE !completed
SORT file.name DESC
LIMIT 20
```

### Most Productive Days (by completed tasks)
```dataviewjs
const dailyNotes = dv.pages('"05_Daily"');
const productivity = [];

for (let note of dailyNotes) {
    const completed = note.file.tasks.filter(t => t.completed).length;
    if (completed > 0) {
        productivity.push([note.file.link, completed]);
    }
}

productivity.sort((a, b) => b[1] - a[1]);

dv.table(
    ["Date", "Completed Tasks"],
    productivity.slice(0, 10)
);
```

## Related
- [[HOME|← Back to Home]]
- [[90_Templates/Daily|Daily Note Template]]
- [Periodic Notes Plugin Documentation](https://github.com/liamcain/obsidian-periodic-notes)

---

*Start your daily note practice today! Consistency is key to making this valuable.*
