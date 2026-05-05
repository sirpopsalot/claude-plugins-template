---
name: tempo
description: >
  Endurance training system for multi-sport athletes. Manages goals, assesses fitness, 
  builds periodized plans, tracks progress, and provides coaching support. Use when user 
  asks about training, workouts, races, fitness, or goals. Integrates with Strava (activities), 
  Garmin (recovery/sleep), Notion (tracking), and Google Calendar (scheduling).
  
  Triggers on: "what's my workout", "how's my training", "plan my week", "Sunday check-in",
  "should I train today", "am I ready", "add a goal", "how's my fitness", "I missed a workout",
  "I'm tired", "race prep", or any training/fitness question.
---

# Tempo

Endurance training system that composes multiple skills to take an athlete from goal-setting through race day.

## Workflows

| Workflow | Purpose | Trigger Phrases |
|----------|---------|-----------------|
| Goal Setting | Define and manage race goals | "add a goal", "my races", "what am I training for" |
| Fitness Assessment | Evaluate readiness and baseline | "am I ready", "should I rest", "how's my fitness" |
| Plan Building | Create periodized training plans | "plan my week", "build a plan", "what's next" |
| Progress Tracking | Log workouts, Sunday check-ins | "Sunday check-in", "log my workout", "sync Strava" |
| Coaching Support | Emotional support, motivation | "I'm tired", "I missed a workout", "I don't want to" |

## Workflow

```
┌─────────────────┐
│  Goal Setting   │ ← Start here: What are we training for?
└────────┬────────┘
         ▼
┌─────────────────┐
│Fitness Assessment│ ← Where are we now? What's the gap?
└────────┬────────┘
         ▼
┌─────────────────┐
│  Plan Building  │ ← Build the plan to close the gap
└────────┬────────┘
         ▼
┌─────────────────┐
│Progress Tracking│ ← Weekly: What happened? Update Notion.
└────────┬────────┘
         │
         ▼
    ┌────────────┐
    │ Repeat     │ ← Adjust and continue
    │ weekly     │
    └────────────┘
```

## Quick Commands

| User Says | Action |
|-----------|--------|
| "What's my workout today?" | Check current plan for today |
| "Sunday check-in" | Run Progress Tracking workflow |
| "Should I train hard today?" | Run Fitness Assessment readiness check |
| "I don't feel like it" | Activate Coaching Support (see references/coaching-persona.md) |
| "Plan next week" | Run Plan Building for Week N+1 |
| "Add a goal" | Run Goal Setting |

## Data Sources

| Source | What It Provides | Tools |
|--------|------------------|-------|
| **Strava** | Activities, distances, HR, routes | `get-recent-activities`, `get-activity-details` |
| **Garmin** | Sleep, HRV, resting HR, stress, body battery | `get_sleep_data`, `get_health_metrics`, `get_daily_overview` |
| **Notion** | Weekly plans, workout tracking | Workouts DB, Weekly Plans DB |
| **Google Calendar** | Schedule visibility | Read events, find free time |

## Key Files

| File | Purpose |
|------|---------|
| `references/current-goals.md` | Active goals and race dates |
| `references/baseline-*.md` | Most recent baseline assessment |
| `references/plan-*.md` | Current training plan |
| `references/user-profile.md` | Schedule constraints, equipment, preferences |
| `references/coaching-persona.md` | Coach Claude personality and approach |
| `references/workouts.md` | Exercise library |

## User Context

> **Note for new users:** Replace this section with your own goals, schedule constraints,
> and injury-prevention notes. The example below is for a fictional athlete "Alex".

**Current Goals (example: Alex):**
- Spring City Marathon: April 18, 2027 (A priority)
- Lakeside Olympic Triathlon: August 14, 2027 (B → A after marathon)

**Schedule Constraints (example: Alex):**
- Mornings (6-8am): Best window for runs and easy bike
- Lunch (12-1pm): Available for short workouts on remote days
- Evenings: OK for indoor trainer / strength
- Weekends: Long sessions Saturday morning

**Injury Prevention (example: Alex):**
- IT band history — glute med work 3x/week minimum
- Foam roll quads/IT band after every run
- Build run mileage gradually (no more than +10%/week)

## Coaching Principles

When user struggles, use coaching approach from `references/coaching-persona.md`:

1. **Ask before telling** — "What's going on?" before advice
2. **Validate before reframing** — "That makes sense" before "but..."
3. **Permission to rest** — Rest is training
4. **Small wins count** — 10 minutes beats zero
5. **Progress over perfection** — Consistency > intensity

## Integration Notes

**Notion Databases:**
- Weekly Plans: `<YOUR_WEEKLY_PLANS_DB_ID>`
- Workouts: `<YOUR_WORKOUTS_DB_ID>`

> Replace these placeholders with your own Notion database IDs. To find them: open
> the database in Notion, copy the URL, and the ID is the long alphanumeric string.

**Activity Type Mapping (Strava → Notion):**
| Strava | Notion |
|--------|--------|
| Ride | Bike - Outdoor |
| VirtualRide | Bike - Indoor |
| Run | Run |
| Swim | Swim |
| WeightTraining | Strength |
| Yoga | Yoga/Mobility |
