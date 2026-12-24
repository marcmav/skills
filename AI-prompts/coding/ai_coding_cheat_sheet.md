# Coding with AI: cheat sheet

**Core idea:** the AI predicts likely text from its training and its context. It doesn't know what you left out, and sounding right isn't the same as being right. Give it what it needs, work in small steps, and verify.

## Before you send a prompt

- [ ] **Goal:** what should exist or change?
- [ ] **Context:** which files, versions, full error?
- [ ] **Constraints:** what must not change? Name it exactly.
- [ ] **Examples:** which input gives which output, including failures?
- [ ] **Done means:** how will we both know it worked?

Skip what the task doesn't need. The test: *"If I leave this out, could the AI reasonably choose something I don't want?"*

| Weak | Strong |
|---|---|
| "Make it better" | "Remove the extra request in `login`" |
| "Don't break anything" | "Don't change the password check or rate limit" |
| "Handle errors" | "Unknown ID returns `404`" |

## Prompt templates

### Build or change something

```text
Goal: [what should change, and why]
Context: [files, framework and version, similar code to follow]
Constraints: [what to keep, what to avoid]
Examples:
- [input] -> [expected output]
- [bad input] -> [expected error]
Done means: [tests or behavior to check]

First, propose a plan and list your assumptions. Ask me about anything
that would change the solution. Don't write code yet.
```

### Debug

```text
Expected: [what should happen]
Actual: [what happens]
Steps to reproduce: [exact input, time and UTC offset if relevant]
Full traceback: [paste]
Already tried: [what, and the result]

Explain the most likely cause and how to confirm it.
Don't change code yet.
```

### Make an agent fix something

```text
Fix [bug]. Only change what the fix needs.
Don't delete, skip or weaken any test.
Done means [specific test] and the full test suite pass.
If you think a test is wrong, or you need to change something else,
stop and ask me.
```

### Review a change

```text
Review this diff. Don't edit anything.
Look for: missing or invalid data, permission and ownership checks,
injection, exposed secrets, hidden errors, unrelated changes.
For each problem: file, line, how to trigger it, suggested fix.
```

## The working loop

1. **Commit**, so you can go back.
2. **Plan**, then correct the plan.
3. **Implement one small step.**
4. **Read `git diff`.** The explanation can be wrong; the diff shows what changed.
5. **Test:** the original bug, the failure cases, and what already worked.
6. **Commit** and repeat.

For a one-line fix, skip the plan. After two or three failed fixes, go back to the last commit and start a new chat with a clean summary.

## Verify AI code

- [ ] I can explain every line
- [ ] Type checker and linter pass
- [ ] I chose the expected test results from the requirement, not from the code
- [ ] Empty, missing and duplicate data are handled
- [ ] A successful response really did the work (for example, the row is in the database)
- [ ] A user can't access another user's data by changing an ID
- [ ] No secrets in code, no SQL built from user input, no `except: pass`
- [ ] New packages and methods really exist

**Authentication** is who you are. **Authorization** is what you may do. Check both.

## Manage the context

- Include the smallest set of information that is enough.
- Point to a similar file to copy the style from.
- Start a new chat for each new task.
- A new chat doesn't have the old chat's files, unless the app adds them.

**Instruction file** (`CLAUDE.md`, `AGENTS.md`): short rules that are specific, useful for most tasks, and hard to discover from the code.

```markdown
# [Project]
- Python 3.12, FastAPI, PostgreSQL
- Run tests: `pytest -q`
- Install packages with `uv add`, never `pip install`
- Annotate all types
- Database access goes in `app/repositories/`, never in routes
```

Leave out secrets, today's task, tutorials, and vague advice like "write clean code".

## Which tool do I need?

| Need | Use |
|---|---|
| A rule for almost every task | Instruction file |
| A procedure I keep repeating | Skill |
| Something that must always happen | Hook |
| Something that must be blocked or approved | Permissions |
| A large search or an independent review | Subagent |
| Connect an AI app to an external system | MCP server |
| My own program calling a service | The service's API, no MCP |

Instructions **ask** the model. Hooks and permissions are **enforced** by the program around it.

## How agents work

```text
goal -> model picks an action -> harness runs it -> result -> repeat -> done
```

- **Model:** chooses the next step. It only writes text.
- **Harness** (such as Claude Code): runs tools, checks permissions, sets limits.
- **You:** set the goal, approve actions, review the result.

**Good fit:** several steps, a checkable result, easy to undo.
**Poor fit:** unclear goal, no way to check, irreversible actions.

**Watch for:** early mistakes that spread, unrequested changes, edited tests, repeated failed attempts.

## Tools and MCP

- One clear action per tool: `get_order_status`, not `do_order`.
- The name and description tell the model when to use it.
- Treat the model's arguments as untrusted input and validate them.
- Take the user's identity from the login session, never from the model.
- Give the least access possible, such as a read-only database user.
- Return short results and honest errors.

```python
from mcp.server.fastmcp import FastMCP

mcp: FastMCP = FastMCP("orders")


@mcp.tool()
def get_order_status(order_id: int) -> str:
    """Get the status of one order by its ID. Read-only."""
    return find_status(order_id)  # your own function


if __name__ == "__main__":
    mcp.run()
```

The import can differ between SDK versions, so check the current docs.

## Prompt injection

Text the AI reads (issues, web pages, READMEs) can contain hidden commands. The danger is highest when an agent has all three:

1. Access to private data
2. Exposure to untrusted content
3. A way to send data out

Remove at least one. Use containers without production secrets, limit the network, and approve anything public yourself. Telling the model to ignore bad instructions isn't enough.

## Common mistakes

| Mistake | Do this instead |
|---|---|
| "It doesn't work, fix it" | Give evidence and ask for the cause first |
| Letting an agent edit uncommitted work | Commit first |
| Trusting `200` or "Done!" | Check the real result |
| Letting the AI define what is correct | Decide the expected results yourself |
| Adding more context just in case | Add only what the task needs |
| Giving admin access for later | Give the least access that works now |
