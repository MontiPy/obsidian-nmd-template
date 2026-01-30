---
type: daily
date: <% tp.date.now("YYYY-MM-DD") %>
tags:
  - 📅/daily
---

# <% tp.date.now("dddd, MMMM DD, YYYY") %>

## 📅 Daily Standup

### Yesterday
-

### Today
-

### Blockers
-

---

## ✅ Tasks

### High Priority
- [ ] ⏫

### Medium Priority
- [ ] 🔼

### Low Priority
- [ ] 🔽

### In Progress
- [/]

---

## 📆 Meetings Today

```dataview
TABLE time, title, entities
FROM "02_Meetings"
WHERE date = <% tp.date.now("YYYY-MM-DD") %>
SORT time ASC
```

---

## 📝 Quick Notes


---

## 🔗 Links & References

```dataview
LIST
FROM [[<% tp.date.now("YYYY-MM-DD") %>]]
WHERE file.name != "<% tp.date.now("YYYY-MM-DD") %>"
```
