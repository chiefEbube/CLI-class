You are required to **run every command in your terminal** and complete the tasks below. Do not simply read about the commands or copy examples from the internet.

Create a folder called `linux-cli-practice` and perform all tasks inside it.

---

## 1. `mkdir` and `touch` — Prepare Your Workspace

Create the following directory structure:

```text
linux-cli-practice/
├── documents/
├── backups/
└── logs/
```

Inside `documents/`, create these files:

```text
notes.txt
students.txt
commands.txt
```

Inside `logs/`, create:

```text
app.log
error.log
access.log
```

---

## 2. `cp` — Copying Files

Use `cp` to complete the following:

1. Copy `notes.txt` into the `backups/` directory.
2. Copy `students.txt` into `backups/` and rename it to `students-backup.txt`.
3. Copy the entire `logs/` directory into `backups/`.

Verify your work using `find` or `ls`.

---

## 3. `mv` — Moving and Renaming Files

Use `mv` to:

1. Rename `commands.txt` to `linux-commands.txt`.
2. Move `linux-commands.txt` from `documents/` into `backups/`.
3. Move `error.log` from `logs/` into `documents/`.

Check your directories afterward to confirm that the files were moved correctly.

---

## 4. `find` — Finding Files

Use `find` to answer the following:

1. Find every `.txt` file inside `linux-cli-practice`.
2. Find every `.log` file inside `linux-cli-practice`.
3. Find a file named `students.txt`.
4. Find all files inside the directory.
5. Find all files inside `backups/`.

Try using different options such as:

```bash
-name
-type
```

---

## 5. `grep` — Searching File Contents

Add the following content to `students.txt`:

```text
Ada is learning Linux
John is learning Git
Mary is learning Linux
David is learning Docker
Grace is learning Linux
```

Then use `grep` to:

1. Find every line containing the word `Linux`.
2. Find every line containing the word `Git`.
3. Search for `linux` without worrying about uppercase/lowercase differences.
4. Display the line numbers of the matching lines.
5. Search for a word that does not exist and observe the result.

Experiment with:

```bash
grep
grep -i
grep -n
```

---

## 6. `sed` — Editing Text from the Terminal

Using `sed`, modify the contents of `students.txt`.

Perform the following:

1. Replace `Linux` with `Linux CLI`.
2. Replace `Git` with `Git & GitHub`.
3. Display the file after making your changes.
4. Try using `sed` to display only a specific line from the file.

Pay attention to the difference between **printing a modified version of the text** and **actually modifying the file**.

---

## 7. Killing a Process

Start a process that will continue running, for example:

```bash
sleep 300
```

Then:

1. Find the process using a process-management command such as `ps`.
2. Identify its process ID (PID).
3. Kill the process using its PID.
4. Verify that the process has stopped.

Also research and experiment with:

```bash
kill
kill -9
```

> **Important:** Do not kill system processes or processes belonging to other users. Only terminate processes you started yourself for this exercise.

---

## 8. Command Options / Flags

For each of the following commands, experiment with at least **two different options/flags**:

```bash
find
cp
mv
grep
sed
```

For example:

```bash
grep -i
grep -n
```

Your goal is to understand how adding an option changes the behavior of a command.

For every command, answer:

- What does the option do?
- What happens when you use it?
- What happens when you don't use it?

---

## 9. Challenge Task

Now combine multiple commands.

Inside `linux-cli-practice`, create a file called:

```text
report.txt
```

Use Linux commands to:

1. Find all `.txt` files.
2. Search those files for a particular word using `grep`.
3. Save the search results into `report.txt`.
4. Copy `report.txt` into `backups/`.
5. Rename the backup to `final-report.txt`.

Try to accomplish as much of this as possible **without opening a graphical file manager**.

---

# Submission

Your submission should include:

### 1. Terminal Evidence

Take screenshots showing that you successfully executed the commands.

You should have evidence for:

- `cp`
- `mv`
- `find`
- `grep`
- `sed`
- Finding and killing a process
- Using command options/flags
