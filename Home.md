# Designing this TODO app

### Why I'm building this app
I'm always looking for a better TODO structure than what's currently available. Everything out there always seems to be missing _something_. Google Tasks is pretty cool, but I can't do things such as set an estimated time-to-complete for my tasks, which would be useful. Also no reminders.

### What I want from this app, more specifically
I want to be able to access my todo from anywhere: browser, phone, terminal, watch, my google home display, heck, maybe even my TV. It should be capable of providing a variety of answers such as `do I have any conflicting tasks today` or `how long are all my tasks estimated to take today`. 

---
### List tasks that I need to do.

```
> todo
1. morning routine (est 35m)
2. clean dining room litter box
---
<view|edit|delete|move> <number>: view 1
---
morning routine (est 35m):
tags: routine, cats, cleaning
1. feed cats (est 10m)
2. clean litter boxes (est 10m)
3. put away dishes (est 5m)
4. wipe surfaces (est 5m)
5. set up nugget (est 5m)
---
select number to view

```

# Database Decision
Options Considered:
- PostgresSQL