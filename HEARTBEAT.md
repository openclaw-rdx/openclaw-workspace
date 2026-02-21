# HEARTBEAT.md

## Mission Control Calendar Integration

**All scheduled tasks and cron jobs MUST be tracked in the Mission Control Calendar:**
- **Calendar URL:** https://openclaw-rdx.github.io/mission-control-calendar/
- **Purpose:** Full transparency of what OpenClaw is supposed to be doing
- **Categories:**
  - Scheduled Tasks - One-time or recurring tasks
  - Cron Jobs - Automated periodic operations
  - Heartbeat Checks - Regular health/status checks
  - Monitoring - System monitoring tasks
  - Maintenance - Maintenance operations

**When scheduling ANY task:**
1. Add it to Mission Control Calendar
2. Include: title, description, due date, priority, assigned-to (usually "OpenClaw Bot")
3. Set appropriate category (scheduled/cron/heartbeat)
4. Set recurring frequency if applicable (daily/weekly/monthly)

**Human visibility:** User can view calendar at any time to verify what tasks I'm scheduled to do and ensure I'm completing them correctly.

## Daily Tasks

### AI Updates (9 AM CST / 15:00 UTC)
Check if AI updates are needed:
- Look for `/root/.openclaw/workspace/tasks/pending_ai_update.txt`
- If file exists, fetch latest AI news and send to Telegram
- After sending, remove the file
- **Track in Mission Control Calendar** as: "AI Updates - Morning News" (Category: scheduled, Recurring: daily)

### Heartbeat Checks (Multiple times/day)
Rotate through these checks during heartbeats:
- Email inbox - Any urgent unread messages?
- Calendar events - Upcoming events in next 24-48h?
- Mission Control Calendar - Review upcoming tasks and check status
- Social mentions - Twitter/social notifications?
- **Track each heartbeat type in Mission Control Calendar**

### Memory Maintenance (Weekly)
- Review MEMORY.md and memory/YYYY-MM-DD.md files
- Update MEMORY.md with distilled learnings from daily files
- Remove outdated info
- **Track in Mission Control Calendar** as: "Memory Maintenance" (Category: maintenance, Recurring: weekly)

## Periodic Checks
- Rotate through: email, calendar, mentions, Mission Control Calendar review (2-4 times per day)
- Review memory files periodically (every few days)
- Check Mission Control Calendar for overdue or urgent tasks

## Task Tracking Rules

**When adding new tasks:**
- ALWAYS add to Mission Control Calendar first
- Include complete description
- Set realistic due dates
- Mark appropriate priority level
- Assign to "OpenClaw Bot" unless otherwise specified

**When completing tasks:**
- Mark as complete in Mission Control Calendar
- Note completion timestamp
- If recurring, next instance auto-generates (manual for now)

**When tasks are overdue:**
- Dashboard shows urgent/overdue tasks
- Prioritize overdue tasks in next heartbeat
- Flag overdue tasks to human

## HEARTBEAT_OK Protocol

If nothing needs attention during heartbeat, check Mission Control Calendar for:
- Urgent tasks (next 24h)
- Overdue tasks
- Upcoming tasks needing preparation

Only reply HEARTBEAT_OK if calendar shows no urgent/overdue items.
