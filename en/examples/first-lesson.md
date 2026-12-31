# Example lesson: finding your way around Linux

Illustrative beginner lesson using Ubuntu and Bash, not an actual session transcript. No administrator privileges required.

## Goal

Understand the current working directory, list its contents and navigate.

## Active recall

If you have practised before, what is the difference between absolute and relative paths? If this is your first lesson, explain the concept before assessing it.

## Guided practice

### 1. Where am I?

```bash
pwd
```

- `pwd` (Print Working Directory): displays the current directory's absolute path.
- No arguments in this example. Does not modify files.
- The displayed path depends on the actual terminal location.

**Predict without a terminal:** Suppose you are in `/home/student/practice`. Which path will appear? Will the command change directories? Wait for the learner's reasoning before asking them to run it. Then wait for the actual result and ask what it means.

### 2. What is inside this directory?

```bash
ls -l
```

- `ls`: lists entries in the current directory.
- `-l`: long format, including permissions, owner, size and other details.
- This is a query; it does not change files. Output depends on actual contents; an empty directory may display only a total.

**Predict without a terminal:** If there are no visible files or subdirectories, do you expect rows with file names? Will anything change? Wait for the answer before verification.

### 3. Go to the home directory

```bash
cd ~
```

- `cd` (Change Directory): changes the terminal's working directory.
- `~`: Bash expands this symbol to the user's home directory.
- It changes the working location, not the files. A successful command normally displays no text.

**Predict without a terminal:** If you are in `/home/student/practice` and your home is `/home/student`, where will you be afterwards? Has any file moved? Wait for reasoning before checking with `pwd` (Print Working Directory, displays the current absolute path without changing files).

## Independent exercises

1. Display the current directory's absolute path.
2. List visible entries in long format.
3. Enter your home directory and verify the current path.

## Solutions

1. `pwd` (Print Working Directory) displays the current absolute path without arguments or file changes.
2. `ls -l`: `ls` lists visible entries; `-l` gives long format with permissions, owner, size and other details. No files are modified.
3. `cd ~`: `cd` changes the working directory; `~` expands to the home directory. No files move. Then `pwd` (Print Working Directory) displays the resulting path without modifying it.

## Closing review

Which commands query information, and which changes the terminal's state? Revisit these concepts before working with files in future sessions.

Record actual evidence: concepts practised, observed results, corrected errors, open questions and next topic.
