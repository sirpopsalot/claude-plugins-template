# Claude Plugins

Personal Claude Code plugins shared as templates. Currently includes:

- **tempo** — endurance training system for multi-sport athletes (running, cycling, swimming, strength)

## tempo

Tempo is a Claude Code skill that turns Claude into your personal endurance coach. It manages goals, assesses fitness, builds periodized training plans, tracks progress, and provides coaching support.

### What it does

| Workflow | Triggers |
|---|---|
| Goal Setting | "add a goal", "what am I training for" |
| Fitness Assessment | "am I ready", "should I rest" |
| Plan Building | "plan my week", "what's next" |
| Progress Tracking | "Sunday check-in", "log my workout" |
| Coaching Support | "I'm tired", "I missed a workout" |

### Integrations (optional)

Tempo works best when connected to:

- **Strava** — for activity sync (distance, HR, routes)
- **Garmin** — for recovery (sleep, HRV)
- **Notion** — for tracking weekly plans + workout history
- **Google Calendar** — for schedule visibility

If you don't have all four, tempo still works — it just leans more on what you tell Claude directly.

### Installation

1. Clone or download this repo:
   ```
   git clone https://github.com/sirpopsalot/<this-repo>.git
   ```

2. Copy the tempo skill into your Claude Code skills directory:
   ```
   mkdir -p ~/.claude/skills
   cp -r plugins/tempo/skills/tempo ~/.claude/skills/
   ```

3. Customize the files in `~/.claude/skills/tempo/references/` for your own training (see "Customization" below).

4. Restart Claude Code (or open a new session). The `tempo` skill should appear in your skill list.

### Customization

The files in `references/` ship with example data for a fictional athlete named **Alex** (training for a first marathon and follow-on Olympic triathlon). Replace these with your own:

| File | What to change |
|---|---|
| `SKILL.md` | The "User Context" section (your goals, schedule, injuries). Also: replace the two `<YOUR_*_DB_ID>` placeholders with your Notion database IDs. |
| `references/current-goals.md` | Your active race goals |
| `references/baseline-2026-12-15.md` | Rename to today's date and replace with your fitness assessment |
| `references/plan-2027-spring-marathon.md` | Rename to match your goal and replace with your training plan |
| `references/user-profile.md` | Your schedule, equipment, preferences |
| `references/sports/cycling/routes.md` | Routes from your actual training area |

These files are reusable mostly as-is:

| File | Why |
|---|---|
| `references/coaching-persona.md` | Generic coaching framework — swap your name into the example exchanges |
| `references/workouts.md` | Mostly generic workout library. Replace the "Volume Targets" section at the bottom with your own. |

### Notion Setup (optional)

If you want Notion integration, create two databases:

1. **Weekly Plans** — one row per week, with a Phase / Focus / Total Volume.
2. **Workouts** — one row per planned workout, related to Weekly Plans, with fields for Type (Bike/Run/Swim/Strength), Date, Planned Distance, Actual Distance, Duration, HR, Notes, and a Completed checkbox.

Copy each database ID from the Notion URL (the long alphanumeric string) and paste into `SKILL.md` where it says `<YOUR_WEEKLY_PLANS_DB_ID>` and `<YOUR_WORKOUTS_DB_ID>`.

## License

Use this however you want. No warranty — this is shared as-is for friends to learn from and adapt.
