# Skills

Skills I use with Claude. Each one is a folder with a `SKILL.md` file holding the instructions.

| Skill | What it does |
|---|---|
| [cs-tutor](skills/cs-tutor/SKILL.md) | Teaches any programming language or computer science topic as an interactive lesson: one section and one question at a time, with two attempts per question |
| [job-application-email](skills/job-application-email/SKILL.md) | Turns a job post into a short, honest application email in the language of the post, plus a list of what to check before sending |

## Usage

**cs-tutor**

```
TUTOR binary search
```

Claude replies with a roadmap, the first section and one question, then waits for your answer. Start a message with `quick:` to get a direct answer, and say `stop tutor` to end the lesson.

**job-application-email**

```
candidatura

[paste the job post here]
```

Claude replies with the role that fits you best, the email ready to copy, and the points to check. It needs to know your background, so attach your CV if Claude doesn't have it.

## Install

**Claude Code**

```bash
git clone https://github.com/marcmav/skills.git
mkdir -p ~/.claude/skills
cp -r skills/skills/cs-tutor ~/.claude/skills/
```

Replace `cs-tutor` with the skill you want.

**Claude app:** zip the skill's folder and upload it from the Plugins page.

## Add a skill

1. Copy `template/` to `skills/your-skill-name/`.
2. Fill in `SKILL.md`. Keep `name` the same as the folder.
3. Write a `description` that says when to use the skill, since that is how Claude decides to load it.

## License

[MIT](LICENSE)
