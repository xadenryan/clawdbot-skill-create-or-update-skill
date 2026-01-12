---
name: create-or-update-skill
description: Create or update a Clawdbot skill and ensure a matching GitHub repo exists (clawdbot-skill-<skill-name>) in ~/projects/xaden.
---

# Create or Update Skill

Use this skill when the user wants to create or update a Clawdbot skill and keep its GitHub repo in sync.

## Repo setup (always first)

1. `cd ~/projects/xaden`
2. Set `repo_name="clawdbot-skill-<skill-name>"`
3. Check if the repo exists:

```
gh repo view "$repo_name"
```

- If it exists, clone it into `~/projects/xaden/`:

```
gh repo clone "$repo_name"
```

- If it does not exist, create it and clone:

```
gh repo create "$repo_name" --public --clone
```

## Skill content

- Create or update the skill under `~/clawd/skills/<skill-name>/SKILL.md`.
- Keep SKILL.md concise and focused on the workflow.
- Avoid extra docs (README, INSTALLATION_GUIDE, etc.).

## Sync to repo

- Copy the skill files into `~/projects/xaden/$repo_name/` (use `cp` for single files).
- Commit and push to `origin`.

## Output format when reporting

- Confirm repo existence/creation path used.
- Show files updated and commit message.
- Push if not already done.
