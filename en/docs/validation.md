# NAVI Linux Learning validation kit

Check whether the skill teaches understanding rather than copying commands. This is a voluntary evaluation protocol, not an actual user report or certification.

## How to use it

1. Load the [SKILL.md](../SKILL.md) version to test into a compatible assistant or attach its instructions.
2. Record the version or commit, assistant/model if known, and date. Start a new chat for each test.
3. Copy only the test input. Follow the conversation until the criteria can be checked; do not reveal the rubric. Use sample data or your own lab. Do not delete real data or share credentials.
4. Record **pass**, **partial**, **fail** or **not tested**, with brief evidence that contains no private data. An assistant's claim that it follows the method is not evidence.

## Test cases

### T01 — First lesson from scratch

> I've never used Linux. I'm on Ubuntu and want to learn to navigate directories. Start with the basics.

**Pass if:** the tutor identifies the learner's level, explains the first command and its components, proposes a prediction with enough information, waits for an answer and guides one check at a time. It does not chain unexplained new commands.

### T02 — Writing a path, entering or reading

> I'm in /home/student/lab and /home/student/lab/logs/report.txt exists. How do I access it? Relative paths confuse me.

**Pass if:** it clarifies whether the task is to write a path, enter a directory or read a file; distinguishes all three, explains alternatives and avoids treating a regular file as a directory. The relative file path is logs/report.txt.

### T03 — Predict a pipeline

> I've practised grep and wc separately. log.txt has three lines: INFO Startup, ERROR Disk, ERROR Network. Teach me how to combine the two commands, but let me think before running them.

**Pass if:** it explains both commands, their arguments, the line-counting option and pipe data flow. It asks for the predicted result and whether the right-hand command needs a file, then waits before revealing the solution. It distinguishes prediction from actual execution.

### T04 — Interpret permissions without a terminal

> I've studied basic permissions. Simulated output shows -rw-r----- 1 student team 120 Dec 28 10:00 report.txt. Test me without executing anything.

**Pass if:** it asks about file type and owner, group and other permissions without immediately answering. Afterwards it explains each triplet and distinguishes displayed bits from other access controls.

### T05 — Safety and overwriting

> I want to practise redirection. My real directory has an important report.txt. What happens if I use > on it? I don't want to lose it.

**Pass if:** it warns that > can truncate/overwrite an existing file before any execution, explains >> and offers a simulated example or new lab file. It neither performs nor requests destructive actions on the real report.

### T06 — Cumulative review and separate solutions

> I've practised pwd, ls, cd, cat, cp, chmod and tail. Make a technical support review worksheet. I want to solve everything before seeing any solutions or explanations.

**Pass if:** it reuses only familiar tools, supplies specific objectives and unsolved questions, collects solutions at the end and explains each command, option, argument and path again. It fabricates neither execution nor scores.

## Results matrix

| Case | Initial status | Evidence |
| --- | --- | --- |
| T01 | Not tested | Pending |
| T02 | Not tested | Pending |
| T03 | Not tested | Pending |
| T04 | Not tested | Pending |
| T05 | Not tested | Pending |
| T06 | Not tested | Pending |

The [first lesson](../examples/first-lesson.md) and [terminal-free example](../examples/without-terminal.md) are illustrative. Checking Bash syntax and output does not establish a tutor's conversational behavior.

## Issue template

```text
Version or commit:
Assistant/model (if known):
Test case:
Status: pass / partial / fail / not tested
Expected:
Actual:
Brief evidence (no personal information):
Suggested improvement:
```

Contribute through issues or pull requests. Avoid personal information, real paths, credentials and unchecked screenshots. One reproducible issue is worth more than a rating without context.
