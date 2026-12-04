# pomodoro-timer

Plan pomodoro sessions and keep a session log.

## Usage

```bash
python3 -c "from timer import *; print(format_seconds(1500)); print(plan_session(2))"
python3 -c "from timer import *; print(format_plan(plan_session(2)))"
python3 -c "from timer import *; print(session_total(plan_session(2)))"
python3 -c "from timer import *; print(weekly_stats('sessions.csv'))"
python3 -c "from timer import *; print(summary('sessions.csv'))"
```

## Features

- Session planning with work and break blocks
- Human-readable numbered plans via format_plan(plan)
- Total plan duration in seconds via session_total(plan)
- Readable mm:ss formatting
- CSV logging with dated rows via log_session(path, kind, seconds, day=None)
- Seven-day work totals with weekly_stats(path, today=None)
- Daily goal progress with daily_goal(path, goal_minutes, day=None)
- Overall totals with summary(path), including legacy two-column logs

## Tests

```bash
python3 -m unittest -q
```

## Additional API

- `plan_with_long_breaks(rounds, work, short_break, long_break, interval)` inserts a long break every interval rounds.

## License

MIT
