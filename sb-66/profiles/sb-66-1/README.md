# Hermes profile: sb-66-1

A ready-made `config.yaml` for a separate Hermes profile called `sb-66-1`.

## Install

On the machine that runs Hermes:

```bash
hermes profile create sb-66-1
cp sb-66/profiles/sb-66-1/config.yaml ~/.hermes/profiles/sb-66-1/config.yaml
hermes -p sb-66-1 setup     # puts ANTHROPIC_API_KEY in this profile's .env
hermes -p sb-66-1           # chat as sb-66-1
hermes -p sb-66-1 gateway   # optional: run the messaging gateway
```

On Windows the profile folder is `%USERPROFILE%\.hermes\profiles\sb-66-1\`.

## What it sets

| Area | Setting |
|---|---|
| Model | Anthropic API, `claude-opus-5-5`; `claude-haiku-5-5` for titles and compression |
| Tools | Standard toolsets for CLI, Telegram, Slack and Discord; image generation, mixture-of-agents and RL off |
| Subagents | Up to 3 at once, 2 levels deep, no auto-approve |
| Memory | Built-in memory on, **asks before every save** (`write_approval: true`) |
| Gateway | Sessions reset after 24h idle or at 04:00; one session per user in groups |

## Notes

- Keys and bot tokens go only in `~/.hermes/profiles/sb-66-1/.env`, never in `config.yaml`.
- The model menu in `hermes model` ships with Claude 4.x names; the Claude 5 names
  set here are checked against Anthropic's live model list when Hermes starts.
- Use `hermes -p sb-66-1 tools` to switch toolsets with a menu instead of editing YAML.
