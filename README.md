# 📝 Linux VI Editor Lab

In this lab, I practiced **basic VI/Vim commands**, including file editing, copy/paste, line movement, and saving changes. This lab reinforces the fundamental workflow of text editing in the Linux terminal.

---

## 📋 Lab Overview

**Goal:**

* Learn and practice Vim/VI editor commands
* Understand different operation modes (command, insert)
* Save, quit, and modify files efficiently
* Move and delete lines inside a file

**Learning Outcomes:**

* Identify the default editor (`vi` or `vim`)
* Switch between **command mode** and **insert mode**
* Save and quit files using `:w`, `:q!`, and `:wq`
* Copy, delete, and paste lines (`yy`, `dd`, `p`)
* Edit files at specific line numbers

---

## 🛠 Step-by-Step Journey

### Step 1: Identify the Default Editor

```bash
which vi
```

* Output indicates `vim` is the default editor

💡 **Tip:** `which <command>` shows the path of the executable.

---

### Step 2: Open a File

**Task:** Open a file for editing.

```bash
vi vi-codecloud.txt
```

* Default mode: **command mode**
* Enter insert mode: Press `i`
* Type text, e.g., `Hello world!`
* Exit insert mode: Press `ESC`
* Save and exit: `:wq!`

💡 **Tip:** Use `:w` to save without quitting, `:q!` to quit without saving.

---

### Step 3: Copy and Move Lines

**Task:** Move a line from one position to another.

```bash
# Copy line 9
9G yy

# Delete original line
9G dd

# Go to line 5
5G

# Paste copied line above/below
P
```

💡 **Tip:**

* `yy` = copy line
* `dd` = delete line
* `p` or `P` = paste after or before cursor
* Use `U` to undo mistakes

---

### Step 4: Delete Multiple Lines

**Task:** Delete the first three lines of a file.

```bash
1G       # Go to first line
d3d      # Delete current line and next 2 lines
:wq      # Save and quit
```

💡 **Tip:** `dNd` deletes **N lines** starting from the current line.

---

### Step 5: Open and Edit Another File

**Task:** Open `/home/user/test_file.txt` and perform line movements.

```bash
vi /home/user/test_file.txt
```

* Copy a line: `yy`

* Delete the original: `dd`

* Move to the target line: `5G`

* Paste: `P`

* Repeat for other line edits or deletions as instructed.

---

## ✅ Key Commands Summary

| Task                   | Command / Key       |
| ---------------------- | ------------------- |
| Open file              | `vi <filename>`     |
| Insert mode            | `i`                 |
| Return to command mode | `ESC`               |
| Save                   | `:w`                |
| Quit without saving    | `:q!`               |
| Save and quit          | `:wq`               |
| Copy line              | `yy`                |
| Delete line            | `dd`                |
| Paste line             | `p` or `P`          |
| Undo last action       | `u`                 |
| Go to specific line    | `N G` (e.g., `5G`)  |
| Delete multiple lines  | `dNd` (e.g., `d3d`) |

---

## 💡 Notes / Tips

* **Modes matter:** Insert mode is for typing, command mode is for editing actions.
* **Undo mistakes:** Press `u` to revert recent changes.
* **Line navigation:** Use `G` with line numbers to jump to a specific line quickly.
* **Save frequently:** Always save (`:w`) before quitting (`:q`).
* **Multi-line operations:** Combine `d` and a number to delete multiple lines efficiently.

---

## 📌 Lab Summary

| Step                         | Status | Key Takeaways                           |
| ---------------------------- | ------ | --------------------------------------- |
| Identify default editor      | ✅      | `vi` or `vim` executable path           |
| Open a file                  | ✅      | Command and insert modes understood     |
| Copy and move lines          | ✅      | `yy`, `dd`, `p` workflow mastered       |
| Delete multiple lines        | ✅      | `dNd` deletes N lines efficiently       |
| Edit files at specific lines | ✅      | `N G` navigates directly to target line |

---

## ✅ References

* [Vim Official Documentation](https://www.vim.org/docs.php)
* [Vim Cheat Sheet](https://vim.rtorr.com/)
* [Linux VI/Vim Guide](https://www.linux.com/training-tutorials/introduction-vim-text-editor/)
