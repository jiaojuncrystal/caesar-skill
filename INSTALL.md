# Install

## Codex / Claude-style local skill install

If you want to install this skill into a project:

```bash
mkdir -p .claude/skills
git clone https://github.com/YOUR_NAME/caesar-skill .claude/skills/caesar-skill
```

If you want it available globally:

```bash
git clone https://github.com/YOUR_NAME/caesar-skill ~/.claude/skills/caesar-skill
```

If your environment uses Codex skills directly under `~/.codex/skills`, you can also place the folder there:

```bash
git clone https://github.com/YOUR_NAME/caesar-skill ~/.codex/skills/caesar-skill
```

## Minimal requirement

The only required file for the skill itself is:

```text
SKILL.md
```

Everything else in this repository exists to make the package easier to understand, audit, extend, and redistribute.

## After Installation

Restart the client if your environment does not hot-reload skills.
