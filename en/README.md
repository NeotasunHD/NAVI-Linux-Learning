# NAVI Linux Learning

[Español](../README.md) | **English**

Learn Linux from scratch with an [English-language AI tutoring skill](SKILL.md) and independent hands-on labs. Designed for beginners and system administration students, including learners in Spain's ASIR vocational program.

## Latest release

**v1.3 — Interactive Labs** · December 31, 2026

Explore the [Linux permissions lab](#linux-permissions-lab): predict who can read a report when a single digit changes, practise eight challenges and review the reasoning behind each answer. The tutoring methodology remains at v1.2.

[Releases](https://github.com/NeotasunHD/NAVI-Linux-Learning/releases) · [Changelog (Spanish)](../CHANGELOG.md)

## Linux permissions lab

**[Open the simulator file on GitHub](labs/permissions-linux.html)**

Select **Download raw file** (next to **Raw**), save the HTML file and open it in your browser. It works offline, without installing Linux or loading the skill. Commands and sample files are simulated.

**First challenge:** A report has mode `640`. Who gains access when the mode changes to `644`?

1. Under **View permissions for**, select **Others** and check whether they can read it.
2. In **Symbolic chmod**, select `o+r` and click **Simulate change**. Compare the result with your prediction.
3. Switch from **File** to **Directory** to see how the meaning of `x` changes. Then try the **8 challenges** or use the **Quick reference**.

The simulator covers basic owner, group and other permission bits. Effective access can also depend on parent directories, access control lists (ACLs) and other system restrictions.

## What makes it different?

- Every command is explained: syntax, arguments, options, meaning and expected result, even if previously taught.
- Predict outcomes and interpret simulated output before opening a terminal.
- Practise one operation or concept at a time, checking results before moving on.
- Revisit previous lessons through cumulative review and active recall.
- Understand the reasons behind mistakes; distinguish syntax errors, misconceptions and unverified results.
- Assess only taught material, with solutions separated from exercises.
- Practise safely in your own lab, with warnings before destructive changes.

## Getting started

1. Download or copy [SKILL.md](SKILL.md).
2. Import it into an AI assistant that supports skills, following the platform's instructions. Otherwise, attach or paste the instructions into a conversation and ask the assistant to follow them.
3. Specify your distribution, skill level and goal. For example:

> I'm starting Linux from scratch on Ubuntu. Follow this skill and teach me how to navigate directories. I want to understand every part of each command and practise before moving on.

4. Keep a progress summary at the end of each lesson so you can resume later.

No repository software installation is required. An Ubuntu virtual machine is recommended for practising safely.

## Example materials

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | English tutor instructions |
| [Permissions lab](labs/permissions-linux.html) | Downloadable simulator, eight challenges and reference |
| [First lesson](examples/first-lesson.md) | Beginner navigation lesson |
| [Without a terminal](examples/without-terminal.md) | Prediction and interpretation exercises |
| [Validation kit](docs/validation.md) | Six reproducible tutor tests and feedback template |
| [LICENSE](../LICENSE) | MIT license |

## Upcoming labs

Proposals, not scheduled releases: users and groups, processes and services, networking, and Bash variables, conditions and loops.

## Status and limitations

This English edition follows project v1.3 and tutor methodology v1.2. It is not an official qualification course or a substitute for system documentation. Tutor behavior depends on the assistant and available tools; it must not fabricate command execution, links or results.

The six conversational validation cases are still awaiting real user results. The lab and tutoring skill can be used independently.

## License and contributions

MIT. [Open an issue](https://github.com/NeotasunHD/NAVI-Linux-Learning/issues/new) or submit a pull request with suggestions and reproducible feedback. Include steps, expected behavior and actual results; do not include personal data or credentials.
