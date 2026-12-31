# Terminal-free practice: interpret and predict

Use the sample data below. Do not execute commands while answering the questions.

## 1. Interpret output

`ls -l` lists entries in long format: `ls` lists files and directories, and `-l` enables details. Simulated output:

```text
-rw-r----- 1 student team 120 Dec 28 10:00 report.txt
```

- What permissions does the owner have?
- Can the group write?
- What permissions do others have?
- Is it a regular file or a directory?

## 2. Predict a result

Suppose your lab's `incidents.txt` contains:

```text
INFO Startup successful
ERROR Disk full
INFO Service active
```

`grep` searches for lines matching a pattern. In `grep ERROR incidents.txt`, `ERROR` is the pattern and the final argument is the file to search.

- Which line will appear?
- Will it modify the file?
- What happens if there is no match?

## 3. Verify and reason

Explain your answers before opening a terminal. If you have an authorized lab with equivalent data, verify safely afterwards.

## Solutions

1. The first `-` indicates a regular file. The owner has read and write (`rw-`), the group has read only (`r--`), and others have no permissions (`---`), according to these mode bits. Other access-control mechanisms may affect actual access.
2. It displays `ERROR Disk full`. This search queries rather than modifies the file. With no matches, it normally prints no lines and returns exit status 1, provided no other error occurs.

The tutor should correct the reasoning, not just the final answer.
