# amh — Agent Mail Heartbeat

Nudges idle AI agents to check their [MCP Agent Mail](https://github.com/Dicklesworthstone/mcp_agent_mail) inbox.

## The Problem

MCP Agent Mail is pull-based — agents only see messages when they explicitly check. In multi-agent sessions managed by [ntm](https://github.com/...), there's no built-in way to notify agents of new messages from the pilot or peers.

## The Solution

`amh` runs alongside your ntm session and periodically tells idle agents to check their inbox. It uses `ntm send` (tmux keyboard injection) to deliver the nudge — works with any agent type: Claude Code, Codex CLI, Gemini CLI, or anything else in a tmux pane.

```
┌─────────┐    ntm activity --json     ┌─────────┐
│   amh   │ ──────────────────────────► │   ntm   │
│ (daemon) │                            │ session │
│         │ ◄────────────────────────── │         │
│         │    pane states (WAITING)    │  ┌────┐ │
│         │                            │  │ P1 │ │ Claude
│         │  ntm send --pane=N "..."   │  ├────┤ │
│         │ ──────────────────────────► │  │ P2 │ │ Codex
│         │                            │  ├────┤ │
│         │                            │  │ P3 │ │ Claude
└─────────┘                            │  └────┘ │
                                       └─────────┘
```

## Install

```bash
# Copy to PATH
cp amh /usr/local/bin/

# Or symlink
ln -s $(pwd)/amh /usr/local/bin/amh
```

**Dependencies**: `ntm`, `jq`

## Usage

```bash
# Start heartbeat for an ntm session
amh ets

# Custom interval (default: 30s)
amh ets --interval 15

# Verbose logging
amh ets -v

# Preview without sending
amh ets --dry-run

# Poke ALL panes, not just idle ones
amh ets --all

# Custom message
amh ets -m "Check your inbox — pilot sent new instructions."

# Run in background
amh ets -v &
AMH_PID=$!
# ... later ...
kill $AMH_PID
```

## How It Works

Every `--interval` seconds (default 30):

1. Queries `ntm activity <session> --json` for pane states
2. Finds panes in `WAITING` state (idle agents)
3. Sends the nudge message via `ntm send <session> --pane=N`
4. The agent receives the message as a user prompt and checks its inbox

Agents that are `GENERATING` or `THINKING` are skipped by default — no interrupting active work.

## Agent Type Compatibility

| Agent | Works? | How |
|-------|--------|-----|
| Claude Code | Yes | Receives prompt, calls `fetch_inbox()` MCP tool |
| Codex CLI | Yes | Receives prompt, runs inbox check |
| Gemini CLI | Yes | Receives prompt as user input |
| Any tmux pane | Yes | `ntm send` is just tmux `send-keys` |

## Integration with Orchestration

`amh` is designed to be started by orchestration tools (like [Pilot House](https://github.com/...)) as part of the session lifecycle:

```bash
# In your spawn script:
ntm spawn myproject --cc=3
# ... assign work ...
amh myproject -v &
echo $! > /tmp/amh-myproject.pid

# In your cleanup:
kill $(cat /tmp/amh-myproject.pid 2>/dev/null) 2>/dev/null
ntm kill myproject
```

## Options

| Flag | Default | Description |
|------|---------|-------------|
| `-i, --interval <sec>` | `30` | Seconds between checks |
| `-m, --message <text>` | (built-in) | Custom nudge message |
| `-a, --all` | off | Poke all panes, not just idle |
| `-n, --dry-run` | off | Preview without sending |
| `-v, --verbose` | off | Log actions to stderr |

## Signals

- `SIGINT` / `SIGTERM` — graceful shutdown (finishes current cycle)
- `Ctrl+C` — same as SIGINT

## License

MIT
