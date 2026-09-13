# Vercel Agent Browser Playbook

Read `~/agent-browser.config.txt` as key-value text. Extract non-empty `SESSION_NAME` and `PROFILE` values.

When PROFILE is missing, list available profiles once:
```bash
agent-browser profiles
```
Ask the user for each missing value. Recommend short name for SESSION_NAME; use the only profile available or ask the user to choose when multiple profiles exist, and persist them in `~/agent-browser.config.txt`:

Before start the session, load the current guide:
```bash
agent-browser skills get core --full
```

Open the URL in a new named session:
```bash
agent-browser --session "$SESSION_NAME" \
  --profile "$PROFILE" \
  --headed open "<url>"

agent-browser --session "$SESSION_NAME" snapshot -i
```

and use the same --session for every subsequent command.
