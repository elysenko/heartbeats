# Heartbeat Configs

Each agent that needs a scheduled heartbeat gets a file named `{name}.md` in this directory. The `{name}` must match the bridge agent name (i.e., the agent lives at `/home/ubuntu/claude-matrix-bridge-{name}/`).

## File Format

```
enabled: true
cron: 0 9 * * 1-5

---

(freeform task description — this is the exact message injected into the agent's Matrix room on each heartbeat)
```

## Fields

- `enabled`: `true` or `false`. Set to `false` to disable without deleting the config.
- `cron`: Standard 5-field cron expression controlling when the heartbeat fires.
- Everything after `---` is the task prompt sent to the agent's Matrix room verbatim.

## Common Cron Expressions

| Expression      | Meaning                  |
|-----------------|--------------------------|
| `* * * * *`     | Every minute             |
| `*/30 * * * *`  | Every 30 minutes         |
| `0 * * * *`     | Every hour               |
| `0 9 * * *`     | Daily at 9am             |
| `0 9 * * 1-5`   | Weekdays at 9am          |
| `0 9 * * 1`     | Every Monday at 9am      |

## Applying Changes

After adding, editing, or removing config files, run:

```bash
sudo /home/ubuntu/claude-matrix-bridge/apply-heartbeats.sh
```

This creates or removes systemd `.service` and `.timer` units for each config and reloads systemd.

## Checking Status

```bash
systemctl list-timers 'claude-heartbeat-*'
```

## How It Works

1. `apply-heartbeats.sh` scans this directory for `*.md` files.
2. For each `{name}.md` with `enabled: true`, it creates:
   - `/etc/systemd/system/claude-heartbeat-{name}.service`
   - `/etc/systemd/system/claude-heartbeat-{name}.timer`
3. The timer fires `inject-heartbeat.py {name}`, which logs in as the agent's bot user and posts the task text to the agent's Matrix room.
