---
title: "Mastering Vim: A Practical Guide for Linux and DevOps Engineers"
date: 2027-01-02 08:00:00 +0100
categories: [Linux, DevOps, Tools]
tags: [vim, linux, terminal, text-editor, devops, bash, yaml, productivity]
description: "A comprehensive, hands-on Vim course covering navigation, editing, search, registers, macros, configuration, automation, and practical DevOps workflows."
---
{% raw %}
# Mastering Vim: A Practical Guide for Linux and DevOps Engineers

Vim is much more than a terminal-based text editor. It is a powerful editing environment designed around speed, precision, and keyboard-driven workflows.

For Linux administrators, DevOps engineers, SREs, and platform engineers, Vim is particularly valuable because it is available in many server environments where graphical editors are not practical.

Whether you are modifying an NGINX configuration, editing a Kubernetes manifest, reviewing application logs, or writing a Bash script over SSH, Vim can help you work efficiently without leaving the terminal.

This course starts with the fundamentals and gradually introduces advanced techniques that can significantly improve your productivity.

## Table of Contents

- [1. Introduction to Vim](#1-introduction-to-vim)
  - [1.1 Understanding Vim and Its Purpose](#11-understanding-vim-and-its-purpose)
  - [1.2 Installing Vim and Opening Files](#12-installing-vim-and-opening-files)
- [2. Understanding Vim Modes](#2-understanding-vim-modes)
  - [2.1 Normal Mode, Insert Mode, and Visual Mode](#21-normal-mode-insert-mode-and-visual-mode)
  - [2.2 Command-Line Mode and Mode Transitions](#22-command-line-mode-and-mode-transitions)
- [3. Navigation and Cursor Movement](#3-navigation-and-cursor-movement)
  - [3.1 Basic and Advanced Navigation](#31-basic-and-advanced-navigation)
  - [3.2 Navigating Files and Matching Structures](#32-navigating-files-and-matching-structures)
- [4. Editing Text Efficiently](#4-editing-text-efficiently)
  - [4.1 Inserting, Deleting, and Replacing Text](#41-inserting-deleting-and-replacing-text)
  - [4.2 Copying, Pasting, and Undoing Changes](#42-copying-pasting-and-undoing-changes)
- [5. Searching and Replacing Text](#5-searching-and-replacing-text)
  - [5.1 Searching Within Files](#51-searching-within-files)
  - [5.2 Search and Replace with Regular Expressions](#52-search-and-replace-with-regular-expressions)
- [6. Working with Files and Buffers](#6-working-with-files-and-buffers)
  - [6.1 Buffers, Windows, and Tabs](#61-buffers-windows-and-tabs)
  - [6.2 Saving, Exiting, and Managing Files](#62-saving-exiting-and-managing-files)
- [7. Visual Editing and Text Objects](#7-visual-editing-and-text-objects)
  - [7.1 Character, Line, and Block Selection](#71-character-line-and-block-selection)
  - [7.2 Understanding Vim Text Objects](#72-understanding-vim-text-objects)
- [8. Registers, Macros, and Advanced Editing](#8-registers-macros-and-advanced-editing)
  - [8.1 Understanding Registers](#81-understanding-registers)
  - [8.2 Recording and Replaying Macros](#82-recording-and-replaying-macros)
- [9. Vim Configuration and Productivity](#9-vim-configuration-and-productivity)
  - [9.1 Understanding the vimrc Configuration File](#91-understanding-the-vimrc-configuration-file)
  - [9.2 Useful Settings and Custom Mappings](#92-useful-settings-and-custom-mappings)
- [10. Vim in Real-World DevOps Workflows](#10-vim-in-real-world-devops-workflows)
  - [10.1 Editing Linux and Infrastructure Configuration](#101-editing-linux-and-infrastructure-configuration)
  - [10.2 Working with Kubernetes, YAML, and Automation](#102-working-with-kubernetes-yaml-and-automation)
- [11. Advanced Vim Techniques](#11-advanced-vim-techniques)
  - [11.1 Splits, Navigation, and External Commands](#111-splits-navigation-and-external-commands)
  - [11.2 Vim as a Powerful Editing Environment](#112-vim-as-a-powerful-editing-environment)
- [12. Troubleshooting and Best Practices](#12-troubleshooting-and-best-practices)
  - [12.1 Common Problems and Their Solutions](#121-common-problems-and-their-solutions)
  - [12.2 Building an Efficient Vim Workflow](#122-building-an-efficient-vim-workflow)
- [13. Practical Projects and Hands-On Labs](#13-practical-projects-and-hands-on-labs)
  - [13.1 Project: Configure and Troubleshoot an NGINX Service](#131-project-configure-and-troubleshoot-an-nginx-service)
  - [13.2 Project: Edit and Validate Kubernetes Manifests](#132-project-edit-and-validate-kubernetes-manifests)
  - [13.3 Project: Automate Repetitive Text Changes](#133-project-automate-repetitive-text-changes)
- [14. Vim Cheat Sheet](#14-vim-cheat-sheet)
  - [14.1 Modes and Navigation](#141-modes-and-navigation)
  - [14.2 Editing and Text Manipulation](#142-editing-and-text-manipulation)
  - [14.3 Search, Replace, and Files](#143-search-replace-and-files)
  - [14.4 Registers, Macros, and Advanced Commands](#144-registers-macros-and-advanced-commands)
- [15. Vim Interview Questions and Answers](#15-vim-interview-questions-and-answers)
  - [15.1 Fundamentals and Modes: Questions 1–20](#151-fundamentals-and-modes-questions-120)
  - [15.2 Navigation and Editing: Questions 21–40](#152-navigation-and-editing-questions-2140)
  - [15.3 Search, Files, and Text Objects: Questions 41–60](#153-search-files-and-text-objects-questions-4160)
  - [15.4 Registers, Macros, and Configuration: Questions 61–80](#154-registers-macros-and-configuration-questions-6180)
  - [15.5 Advanced Usage and DevOps Scenarios: Questions 81–100](#155-advanced-usage-and-devops-scenarios-questions-81100)

---

## 1. Introduction to Vim

### 1.1 Understanding Vim and Its Purpose

Vim is a highly configurable text editor built around keyboard commands and different operating modes. It is an improved version of the traditional Unix editor Vi.

Unlike conventional editors, Vim separates navigation and text manipulation from text insertion. This design allows experienced users to perform complex editing operations without constantly switching between the keyboard and mouse.

For DevOps engineers, this becomes especially useful when working on remote servers through SSH, where graphical interfaces may not be available.

**Why learn Vim?**

- It is available on many Linux and Unix systems.
- It works efficiently over SSH connections.
- It supports powerful search, replacement, and automation features.
- It can edit large configuration files and scripts.
- It allows repetitive editing tasks to be automated.

**Example: Editing a production configuration file**

Imagine that an application server needs a configuration adjustment. You connect to the server through SSH and need to modify an NGINX configuration.

Step by step:

1. Connect to the server:

   ```bash
   ssh admin@server01
   ```

2. Open the configuration file:

   ```bash
   sudo vim /etc/nginx/nginx.conf
   ```

3. Press `i` to enter Insert Mode.
4. Modify the required configuration.
5. Press `Esc` to return to Normal Mode.
6. Type `:wq` and press Enter to save and exit.

The entire operation takes place inside the terminal.

### 1.2 Installing Vim and Opening Files

Vim is commonly preinstalled on Linux distributions. However, minimal server installations may only include a lightweight version or Vi-compatible editor.

You should understand how to install Vim, check its version, and open files from the command line.

**Useful installation commands:**

Ubuntu and Debian:

```bash
sudo apt update
sudo apt install vim
```

RHEL, Rocky Linux, and AlmaLinux:

```bash
sudo dnf install vim-enhanced
```

Check the installed version:

```bash
vim --version
```

Open a file:

```bash
vim application.conf
```

Open a file at a specific line:

```bash
vim +25 application.conf
```

Open multiple files:

```bash
vim file1.txt file2.txt
```

**Example: Preparing a Linux administration environment**

A DevOps engineer receives access to a newly provisioned Ubuntu server. Vim is not installed, and configuration files need to be maintained.

Step by step:

1. Connect to the server using SSH.
2. Check whether Vim is available:

   ```bash
   command -v vim
   ```

3. Install Vim if necessary:

   ```bash
   sudo apt install vim
   ```

4. Verify the installation:

   ```bash
   vim --version
   ```

5. Open a configuration file and make a controlled change.
6. Save the file and verify the resulting configuration.

This workflow establishes Vim as a practical tool in your daily Linux administration environment.

## 2. Understanding Vim Modes

### 2.1 Normal Mode, Insert Mode, and Visual Mode

Vim uses modes to determine how keyboard input should be interpreted.

Understanding these modes is essential because the same key can perform different operations depending on the active mode.

The three most important modes are:

- **Normal Mode:** Used for navigation, deletion, copying, and editing commands.
- **Insert Mode:** Used to enter and modify text directly.
- **Visual Mode:** Used to select text before applying an operation.

When Vim starts, it normally opens in Normal Mode.

Press `i` to enter Insert Mode and `Esc` to return to Normal Mode.

Press `v` to enter character-wise Visual Mode.

Press `V` to select complete lines.

Press `Ctrl+v` to enter block-wise Visual Mode.

**Example: Updating a service configuration**

Suppose an application configuration contains:

```ini
PORT=8080
ENVIRONMENT=development
DEBUG=true
```

You need to change the environment and disable debug mode.

Step by step:

1. Open the file:

   ```bash
   vim application.env
   ```

2. Navigate to `development` using Normal Mode.
3. Press `cw` to change the word.
4. Type `production`.
5. Press `Esc`.
6. Navigate to `true`.
7. Press `cw` and type `false`.
8. Save the changes using `:wq`.

You have used Normal Mode for navigation and Insert Mode for entering replacement text.

### 2.2 Command-Line Mode and Mode Transitions

Command-Line Mode provides access to commands that manage files, search and replace text, configure Vim, and execute certain operations.

You enter this mode by pressing `:` from Normal Mode.

Common commands include:

```vim
:w       " Save the file
:q       " Quit
:wq      " Save and quit
:q!      " Quit without saving
:set nu  " Show line numbers
:set nonu " Hide line numbers
```

You can also use commands such as:

```vim
:e filename
```

This opens another file.

The ability to switch between modes and command operations is what makes Vim powerful.

**Example: Safely modifying a configuration file**

Imagine you are changing an SSH configuration and want to inspect the file before saving.

Step by step:

1. Open the file:

   ```bash
   sudo vim /etc/ssh/sshd_config
   ```

2. Inspect the existing configuration in Normal Mode.
3. Press `i` to modify the required setting.
4. Press `Esc` when editing is complete.
5. Enter `:w` to save.
6. Validate the configuration:

   ```bash
   sudo sshd -t
   ```

7. If validation succeeds, reload the SSH service according to your distribution's service management practices.

This approach separates editing from validation and reduces the risk of introducing configuration errors.

## 3. Navigation and Cursor Movement

### 3.1 Basic and Advanced Navigation

Efficient navigation is one of the most important Vim skills.

Instead of moving through a document character by character, Vim provides commands that jump between words, lines, and file boundaries.

**Basic navigation:**

| Command | Action |
|---|---|
| `h` | Move left |
| `j` | Move down |
| `k` | Move up |
| `l` | Move right |
| `w` | Next word |
| `b` | Previous word |
| `e` | End of word |
| `0` | Beginning of line |
| `^` | First non-blank character |
| `$` | End of line |
| `gg` | First line |
| `G` | Last line |
| `5G` | Go to line 5 |

You can also combine numbers with movement commands.

For example:

```vim
10j
```

Moves down ten lines.

```vim
5w
```

Moves forward five words.

**Example: Navigating a large application log**

You are investigating a service failure in a log file containing thousands of lines.

Step by step:

1. Open the log:

   ```bash
   vim application.log
   ```

2. Jump to the end using `G`.
3. Search for an error using:

   ```vim
   /ERROR
   ```

4. Press `n` to find the next occurrence.
5. Use `gg` to return to the beginning if necessary.
6. Use `Ctrl+f` and `Ctrl+b` to move through pages.

This approach is significantly faster than manually scrolling through a large log file.

### 3.2 Navigating Files and Matching Structures

Vim provides additional navigation commands that help you understand the structure of configuration files and source code.

Useful commands include:

- `%` — Jump between matching brackets or parentheses.
- `H` — Move to the top visible line.
- `M` — Move to the middle visible line.
- `L` — Move to the bottom visible line.
- `Ctrl+d` — Scroll down approximately half a screen.
- `Ctrl+u` — Scroll up approximately half a screen.
- `zz` — Center the current line on the screen.

These commands are particularly useful when working with nested configuration files and programming languages.

**Example: Understanding a nested configuration file**

Consider a JSON configuration:

```json
{
  "application": {
    "database": {
      "host": "db.internal",
      "port": 3306
    }
  }
}
```

Step by step:

1. Open the JSON file.
2. Move the cursor to an opening `{`.
3. Press `%` to jump to its matching closing brace.
4. Repeat the operation to inspect nested objects.
5. Use `zz` to center important sections on the screen.

This makes navigating deeply nested configuration structures easier.

## 4. Editing Text Efficiently

### 4.1 Inserting, Deleting, and Replacing Text

Vim provides many editing commands that operate on individual characters, words, lines, and larger text regions.

Instead of entering Insert Mode for every modification, you can use Normal Mode commands to perform precise changes.

**Insertion commands:**

| Command | Action |
|---|---|
| `i` | Insert before cursor |
| `a` | Insert after cursor |
| `I` | Insert at beginning of line |
| `A` | Insert at end of line |
| `o` | Create a new line below |
| `O` | Create a new line above |

**Deletion commands:**

| Command | Action |
|---|---|
| `x` | Delete character |
| `dw` | Delete a word |
| `dd` | Delete a line |
| `D` | Delete from cursor to line end |
| `d$` | Delete to line end |
| `d0` | Delete to line beginning |

**Change commands:**

| Command | Action |
|---|---|
| `cw` | Change a word |
| `cc` | Change an entire line |
| `C` | Change from cursor to line end |
| `r` | Replace one character |
| `R` | Enter Replace Mode |

**Example: Updating an application configuration**

Suppose the following configuration needs to be updated:

```ini
APP_NAME=old-service
APP_PORT=8080
APP_DEBUG=true
```

Step by step:

1. Open the configuration file.
2. Move to the first line.
3. Use `cw` to replace `old-service`.
4. Enter `new-service`.
5. Press `Esc`.
6. Move to the debug setting.
7. Use `cw` to replace `true` with `false`.
8. Save the changes.

The workflow demonstrates how operators can make targeted modifications without rewriting entire lines.

### 4.2 Copying, Pasting, and Undoing Changes

Copying and pasting in Vim is based on the concepts of yanking and putting.

The `y` command copies text into a register.

The `p` command pastes after the cursor or below the current line.

The `P` command pastes before the cursor or above the current line.

Common commands:

| Command | Action |
|---|---|
| `yy` | Copy current line |
| `3yy` | Copy three lines |
| `yw` | Copy a word |
| `p` | Paste after/below |
| `P` | Paste before/above |
| `u` | Undo |
| `Ctrl+r` | Redo |
| `.` | Repeat the previous change |

**Example: Duplicating a Kubernetes configuration entry**

Suppose you have:

```yaml
replicas: 2
```

You want to create another configuration line as a starting point for editing.

Step by step:

1. Move to the line containing `replicas: 2`.
2. Press `yy` to copy it.
3. Press `p` to paste the line below.
4. Move to the new line.
5. Change its value or key as required.
6. If the modification is incorrect, press `u` to undo.

Remember that duplicated YAML entries must be adjusted carefully. Duplicate keys at the same mapping level can cause unexpected application behavior.

## 5. Searching and Replacing Text

### 5.1 Searching Within Files

Searching is essential when working with large configuration files, source code, and logs.

Vim supports forward and backward searches.

Commands:

```vim
/error
```

Search forward for `error`.

```vim
?error
```

Search backward for `error`.

```vim
n
```

Move to the next matching result.

```vim
N
```

Move to the previous result.

```vim
*
```

Search for the word under the cursor.

```vim
#
```

Search backward for the word under the cursor.

Search behavior can be customized:

```vim
:set ignorecase
:set smartcase
:set hlsearch
:set incsearch
```

**Example: Finding failed application requests**

Imagine that an application log contains thousands of entries and you need to locate failed requests.

Step by step:

1. Open the log:

   ```bash
   vim application.log
   ```

2. Search for:

   ```vim
   /500
   ```

3. Press Enter.
4. Use `n` to move through the matching lines.
5. Inspect the surrounding context.
6. Use `N` to review previous occurrences.

For large logs, remember that tools such as `grep`, `less`, and `journalctl` may be more appropriate for initial filtering. Vim is particularly useful when you need to inspect and edit the resulting text.

### 5.2 Search and Replace with Regular Expressions

Vim's substitution command allows you to replace text across individual lines or entire files.

General syntax:

```vim
:%s/old/new/g
```

Explanation:

- `%` means the entire file.
- `s` means substitute.
- `old` is the search pattern.
- `new` is the replacement.
- `g` replaces all matches on each matching line.

Useful variations:

```vim
:s/old/new/
```

Replace the first occurrence on the current line.

```vim
:%s/old/new/g
```

Replace all occurrences in the file.

```vim
:%s/old/new/gc
```

Ask for confirmation before each replacement.

```vim
:10,20s/old/new/g
```

Replace within lines 10 to 20.

**Example: Updating an environment name**

Suppose a configuration file contains several references to `development`, and you need to change them to `staging`.

Step by step:

1. Open the file:

   ```bash
   vim application.conf
   ```

2. Preview the occurrences using:

   ```vim
   /development
   ```

3. Replace all occurrences:

   ```vim
   :%s/development/staging/gc
   ```

4. Confirm each replacement.
5. Review the modified file.
6. Save the changes.

Using confirmation mode is a good practice when modifying important configuration files.

## 6. Working with Files and Buffers

### 6.1 Buffers, Windows, and Tabs

Vim uses three important concepts for managing multiple files and editing spaces.

- **Buffer:** An in-memory representation of a file.
- **Window:** A viewport displaying a buffer.
- **Tab page:** A collection of windows.

These concepts are related but not interchangeable.

You can open several files as buffers and switch between them without closing the editor.

Useful commands:

```vim
:e file.txt
```

Open a file.

```vim
:ls
```

List buffers.

```vim
:bnext
```

Move to the next buffer.

```vim
:bprev
```

Move to the previous buffer.

```vim
:split file.txt
```

Open a horizontal split.

```vim
:vsplit file.txt
```

Open a vertical split.

**Example: Comparing two configuration files**

A DevOps engineer needs to compare staging and production configurations.

Step by step:

1. Open the staging file:

   ```bash
   vim staging.conf
   ```

2. Open a vertical split:

   ```vim
   :vsplit production.conf
   ```

3. Navigate between windows using `Ctrl+w`, followed by `h` or `l`.
4. Review the differences.
5. Make the required changes.
6. Save both files independently.

This workflow allows you to inspect multiple configuration files side by side.

### 6.2 Saving, Exiting, and Managing Files

Saving and exiting correctly is fundamental to safe Vim usage.

Common commands:

| Command | Action |
|---|---|
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:x` | Save if modified and quit |
| `ZZ` | Save and quit |
| `:q!` | Quit without saving |
| `:w newfile` | Save as another file |
| `:e!` | Reload and discard unsaved changes |

Be careful with commands that discard modifications. In particular, `:q!` and `:e!` can cause you to lose work.

**Example: Creating a backup before changing a configuration**

You need to update a service configuration on a production Linux server.

Step by step:

1. Create a backup:

   ```bash
   sudo cp /etc/nginx/nginx.conf \
     /etc/nginx/nginx.conf.backup
   ```

2. Open the configuration:

   ```bash
   sudo vim /etc/nginx/nginx.conf
   ```

3. Make the required modifications.
4. Save using `:w`.
5. Validate the configuration:

   ```bash
   sudo nginx -t
   ```

6. Reload the service only after successful validation.

The important lesson is that saving a file does not automatically mean the configuration is correct.

## 7. Visual Editing and Text Objects

### 7.1 Character, Line, and Block Selection

Visual Mode allows you to select text before applying an editing command.

There are three main selection types:

- `v`: Character-wise selection.
- `V`: Line-wise selection.
- `Ctrl+v`: Block-wise selection.

Once text is selected, you can delete, copy, replace, indent, or modify it.

Useful commands:

| Command | Action |
|---|---|
| `d` | Delete selection |
| `y` | Copy selection |
| `c` | Change selection |
| `>` | Indent selection |
| `<` | Reduce indentation |
| `=` | Auto-indent selection |

**Example: Commenting multiple lines in a Bash script**

Suppose you want to temporarily disable several commands:

```bash
systemctl restart nginx
systemctl restart redis
systemctl restart mysql
```

Step by step:

1. Move to the first line.
2. Press `Ctrl+v`.
3. Select the first character of the three lines using `j`.
4. Press `I`.
5. Type `#`.
6. Press `Esc`.

The selected lines will receive the comment character.

Note that this technique works by inserting the same text at the selected column. It is especially useful for aligned configuration files and scripts.

### 7.2 Understanding Vim Text Objects

Text objects allow you to operate on meaningful structures rather than manually selecting individual characters.

They are especially powerful when combined with operators such as `d`, `c`, and `y`.

Common text objects:

| Command | Meaning |
|---|---|
| `iw` | Inner word |
| `aw` | A word, including surrounding whitespace |
| `i"` | Inside double quotes |
| `a"` | Around double quotes |
| `i'` | Inside single quotes |
| `i(` | Inside parentheses |
| `a(` | Around parentheses |
| `i{` | Inside braces |
| `a{` | Around braces |
| `ip` | Inner paragraph |
| `ap` | Around paragraph |

For example:

```vim
ci"
```

Changes the text inside double quotes.

```vim
di(
```

Deletes the contents inside parentheses.

```vim
yiw
```

Copies the word under the cursor.

**Example: Changing an application endpoint**

Suppose you have:

```yaml
endpoint: "https://old-api.example.com"
```

You need to change the endpoint.

Step by step:

1. Move the cursor inside the URL.
2. Type `ci"`.
3. Enter the new URL:

   ```text
   https://api.example.com
   ```

4. Press `Esc`.
5. Review the updated configuration.

Text objects reduce the need for precise cursor positioning and make editing more predictable.

## 8. Registers, Macros, and Advanced Editing

### 8.1 Understanding Registers

Registers are storage locations used by Vim to hold copied, deleted, or explicitly recorded text.

They are more flexible than a conventional clipboard because you can maintain multiple independent pieces of text.

Important registers include:

- `"`: Unnamed register.
- `0`: Most recent yank.
- `1` to `9`: Numbered delete registers.
- `a` to `z`: Named registers.
- `+`: System clipboard when clipboard support is available.
- `_`: Black-hole register.

To copy a line into register `a`:

```vim
"ayy
```

To paste from register `a`:

```vim
"ap
```

To inspect registers:

```vim
:registers
```

**Example: Reusing a common configuration value**

Suppose you frequently need to reuse a database hostname in a configuration file.

Step by step:

1. Move to the hostname.
2. Select the required text.
3. Copy it into register `a`:

   ```vim
   "ayiw
   ```

4. Move to another location.
5. Paste the stored value:

   ```vim
   "ap
   ```

6. Repeat wherever the value is required.

Named registers are useful when editing files containing repeated configuration values.

### 8.2 Recording and Replaying Macros

Macros allow you to record a sequence of Vim commands and replay it.

They are useful when the same editing operation must be applied to multiple lines.

To record a macro:

```vim
qa
```

This starts recording into register `a`.

Perform the required editing operations, then press:

```vim
q
```

To replay the macro:

```vim
@a
```

To replay it ten times:

```vim
10@a
```

**Example: Formatting multiple environment entries**

Suppose you have:

```text
database
redis
rabbitmq
elasticsearch
```

You want to add `SERVICE_` before each name and `=enabled` after it.

Step by step:

1. Move to the first line.
2. Start recording:

   ```vim
   qa
   ```

3. Add the prefix and suffix using Normal Mode commands.
4. Move to the next line.
5. Stop recording with `q`.
6. Move to another line.
7. Replay the macro with `@a`.
8. Repeat for the remaining lines.

A macro records keystrokes, so its success depends on the cursor position and the consistency of the input structure. Test it on a small sample before applying it widely.

## 9. Vim Configuration and Productivity

### 9.1 Understanding the vimrc Configuration File

Vim can be customized through a configuration file commonly called `.vimrc`.

On Linux, the user configuration is usually located at:

```bash
~/.vimrc
```

This file allows you to define default behavior, keyboard mappings, display settings, and other preferences.

Example configuration:

```vim
" Enable line numbers
set number

" Show relative line numbers
set relativenumber

" Enable syntax highlighting
syntax on

" Use spaces instead of tabs
set expandtab

" Set indentation width
set shiftwidth=2
set tabstop=2

" Enable search highlighting
set hlsearch

" Enable incremental search
set incsearch

" Ignore case unless uppercase is used
set smartcase

" Show matching brackets
set showmatch

" Enable mouse support
set mouse=a
```

**Example: Preparing a consistent Linux editing environment**

A team uses Vim to maintain shell scripts and configuration files across several servers.

Step by step:

1. Open the Vim configuration:

   ```bash
   vim ~/.vimrc
   ```

2. Add the required settings.
3. Save the file.
4. Restart Vim or reload the configuration:

   ```vim
   :source ~/.vimrc
   ```

5. Open a Bash script.
6. Verify line numbers, indentation, and search behavior.

A shared configuration helps engineers maintain consistent editing behavior across environments.

### 9.2 Useful Settings and Custom Mappings

Vim supports custom keyboard mappings that can simplify frequently used operations.

For example:

```vim
" Save using Ctrl+s in Normal Mode
nnoremap <C-s> :w<CR>

" Clear search highlighting
nnoremap <leader>h :nohlsearch<CR>

" Open a new vertical split
nnoremap <leader>v :vsplit<CR>

" Move between windows
nnoremap <C-h> <C-w>h
nnoremap <C-l> <C-w>l
```

The `<leader>` key is a configurable prefix, commonly set to the backslash by default.

You can change it:

```vim
let mapleader = " "
```

This sets the spacebar as the leader key.

**Example: Building a practical configuration for DevOps work**

You regularly edit Kubernetes manifests, Bash scripts, and infrastructure configuration files.

Step by step:

1. Set two-space indentation:

   ```vim
   set expandtab
   set shiftwidth=2
   set tabstop=2
   ```

2. Enable visible line numbers:

   ```vim
   set number
   ```

3. Enable search highlighting:

   ```vim
   set hlsearch
   ```

4. Add convenient mappings for saving and clearing search highlights.
5. Reload the configuration.
6. Test the settings against a YAML file and a Bash script.

Remember that editor indentation settings do not guarantee valid YAML. Always validate the resulting file with the appropriate parser or application tooling.

## 10. Vim in Real-World DevOps Workflows

### 10.1 Editing Linux and Infrastructure Configuration

Linux administrators frequently modify files related to networking, system services, storage, security, and application configuration.

Vim provides a consistent editing environment for these tasks.

Common files include:

```text
/etc/hosts
/etc/fstab
/etc/ssh/sshd_config
/etc/nginx/nginx.conf
/etc/systemd/system/application.service
```

When editing infrastructure configuration, follow a controlled workflow:

1. Inspect the current configuration.
2. Create a backup.
3. Identify the exact setting that needs modification.
4. Make the change.
5. Save the file.
6. Validate the configuration.
7. Apply or reload the change.
8. Verify the service behavior.

**Example: Modifying a systemd service**

Suppose an application needs an updated environment variable.

Step by step:

1. Inspect the current service:

   ```bash
   systemctl cat application.service
   ```

2. Open the service file or an appropriate override:

   ```bash
   sudo systemctl edit application.service
   ```

3. Add the required override configuration:

   ```ini
   [Service]
   Environment="APP_ENV=production"
   ```

4. Save and exit.
5. Reload systemd:

   ```bash
   sudo systemctl daemon-reload
   ```

6. Restart the application:

   ```bash
   sudo systemctl restart application.service
   ```

7. Verify the result:

   ```bash
   systemctl status application.service
   ```

Using `systemctl edit` is preferable to directly modifying vendor-managed unit files because it creates an override that is easier to maintain.

### 10.2 Working with Kubernetes, YAML, and Automation

Kubernetes environments rely heavily on declarative YAML manifests.

Vim is useful for editing Deployments, Services, ConfigMaps, RBAC resources, and other Kubernetes objects.

Example Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

**Example: Updating a Kubernetes Deployment**

Suppose the application team requests an increase from two to three replicas.

Step by step:

1. Open the manifest:

   ```bash
   vim deployment.yaml
   ```

2. Search for the replica setting:

   ```vim
   /replicas
   ```

3. Change the value from `2` to `3`.
4. Save the file.
5. Validate the manifest:

   ```bash
   kubectl apply --dry-run=client -f deployment.yaml
   ```

6. Review the proposed change.
7. Apply it:

   ```bash
   kubectl apply -f deployment.yaml
   ```

8. Verify the rollout:

   ```bash
   kubectl rollout status deployment/web-app
   ```

9. Inspect the resulting state:

   ```bash
   kubectl get deployment web-app
   ```

The important principle is that Vim is responsible for editing, while Kubernetes tools validate and apply the desired configuration.

## 11. Advanced Vim Techniques

### 11.1 Splits, Navigation, and External Commands

Vim can divide the editing interface into multiple windows.

This allows you to inspect one file while editing another.

Useful commands:

```vim
:split
```

Create a horizontal split.

```vim
:vsplit
```

Create a vertical split.

```vim
Ctrl+w h
```

Move to the left window.

```vim
Ctrl+w j
```

Move to the lower window.

```vim
Ctrl+w k
```

Move to the upper window.

```vim
Ctrl+w l
```

Move to the right window.

Vim can also execute external shell commands.

For example:

```vim
:!ls -la
```

Runs a shell command without leaving Vim.

You can insert command output into a file:

```vim
:r !date
```

This reads the output of the `date` command into the current buffer.

**Example: Reviewing a deployment manifest alongside a service manifest**

Step by step:

1. Open the Deployment:

   ```bash
   vim deployment.yaml
   ```

2. Open a vertical split:

   ```vim
   :vsplit service.yaml
   ```

3. Review the labels and selectors in both files.
4. Navigate between windows using `Ctrl+w`.
5. Correct any mismatch.
6. Save both files.
7. Validate them using:

   ```bash
   kubectl apply --dry-run=client -f .
   ```

This is useful when multiple Kubernetes resources must remain consistent.

### 11.2 Vim as a Powerful Editing Environment

Vim can do more than modify text manually. It supports filtering, formatting, command execution, and integration with external tools.

For example:

```vim
:%!sort
```

Passes the entire buffer through the external `sort` command.

```vim
:10,20!sort
```

Sorts lines 10 through 20.

```vim
:r !kubectl get pods -A
```

Inserts the output of a Kubernetes command into the current buffer.

Be careful when using external filters: commands such as `:%!sort` replace the current buffer content with the command output. Use them only when that behavior is intended.

**Example: Collecting Kubernetes diagnostic output**

A platform engineer wants to create a quick diagnostic report.

Step by step:

1. Open a new Vim buffer:

   ```bash
   vim cluster-report.txt
   ```

2. Insert the pod information:

   ```vim
   :r !kubectl get pods -A
   ```

3. Insert node information:

   ```vim
   :r !kubectl get nodes -o wide
   ```

4. Insert recent events:

   ```vim
   :r !kubectl get events -A --sort-by=.metadata.creationTimestamp
   ```

5. Add headings and notes.
6. Save the report.

This technique combines terminal commands and text editing into a single workflow. Remember to avoid placing sensitive information in reports that will be shared.

## 12. Troubleshooting and Best Practices

### 12.1 Common Problems and Their Solutions

New Vim users often encounter problems related to modes, saving, indentation, and unexpected keyboard behavior.

Understanding the cause of these problems is more useful than memorizing isolated solutions.

Common problems:

- Accidentally typing commands into the file.
- Being unable to exit Vim.
- Losing changes after quitting.
- Unexpected indentation.
- Search highlighting remaining active.
- Clipboard integration not working.
- Editing a file without sufficient permissions.

**Example: You cannot exit Vim**

You opened a file and accidentally entered a command or changed its contents.

Step by step:

1. Press `Esc` to return to Normal Mode.
2. If you want to save changes, type:

   ```vim
   :wq
   ```

3. If you want to discard changes, type:

   ```vim
   :q!
   ```

4. Press Enter.

The key is to understand that `Esc` returns you to Normal Mode, where Vim commands can be entered.

**Example: Clipboard integration does not work**

You try to copy text using the system clipboard register:

```vim
"+y
```

But the text does not appear in your desktop clipboard.

Step by step:

1. Check the Vim build:

   ```bash
   vim --version
   ```

2. Look for clipboard support in the feature list.
3. If clipboard support is missing, install a suitable Vim package for your distribution.
4. Reopen Vim.
5. Test copying with `"+y`.

Clipboard support depends on how Vim was compiled and the environment in which it runs. A remote SSH session may also require additional terminal or clipboard integration.

### 12.2 Building an Efficient Vim Workflow

Learning Vim commands is only the first step. Real productivity comes from combining them into repeatable workflows.

A practical learning strategy is to master a small group of commands and use them consistently.

Focus on:

- Navigation before advanced editing.
- Operators and text objects before macros.
- Search and replace before complex regular expressions.
- Buffers and splits before advanced customization.
- Safe editing and validation before production changes.

**Example: A daily DevOps configuration workflow**

Imagine you need to update an application configuration during a deployment.

Step by step:

1. Connect to the target environment.
2. Inspect the current configuration.
3. Create a backup.
4. Open the file using Vim.
5. Search for the required setting.
6. Modify the relevant text.
7. Review the diff:

   ```bash
   diff -u application.conf.backup application.conf
   ```

8. Validate the configuration.
9. Apply the change.
10. Monitor the service and confirm the expected behavior.

This workflow makes Vim part of a broader engineering process rather than treating it as an isolated editing tool.

## 13. Practical Projects and Hands-On Labs

The following projects turn individual Vim commands into practical engineering skills.

### 13.1 Project: Configure and Troubleshoot an NGINX Service

**Objective:** Use Vim to inspect, modify, and validate an NGINX configuration.

**Scenario:** An NGINX service needs a configuration update to listen on a different application port.

Step by step:

1. Install NGINX on a Linux test machine:

   ```bash
   sudo apt install nginx
   ```

2. Back up the configuration:

   ```bash
   sudo cp /etc/nginx/sites-available/default \
     /etc/nginx/sites-available/default.backup
   ```

3. Open the configuration:

   ```bash
   sudo vim /etc/nginx/sites-available/default
   ```

4. Search for the `listen` directive.
5. Update the port as required.
6. Save the file.
7. Validate the configuration:

   ```bash
   sudo nginx -t
   ```

8. Reload NGINX:

   ```bash
   sudo systemctl reload nginx
   ```

9. Verify the service:

   ```bash
   sudo systemctl status nginx
   ```

**Expected learning outcomes:**

- Navigate configuration files.
- Search and replace directives.
- Save and validate changes.
- Understand the relationship between editing and service operations.

### 13.2 Project: Edit and Validate Kubernetes Manifests

**Objective:** Use Vim to maintain Kubernetes YAML files.

**Scenario:** A Deployment must be updated to use a new image and replica count.

Step by step:

1. Create a project directory:

   ```bash
   mkdir vim-kubernetes-lab
   cd vim-kubernetes-lab
   ```

2. Create a Deployment manifest:

   ```bash
   vim deployment.yaml
   ```

3. Add the following configuration:

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: web-app
   spec:
     replicas: 2
     selector:
       matchLabels:
         app: web-app
     template:
       metadata:
         labels:
           app: web-app
       spec:
         containers:
           - name: nginx
             image: nginx:1.27
             ports:
               - containerPort: 80
   ```

4. Save the file.
5. Change the replica count to three.
6. Update the image version to the version approved for your environment.
7. Validate the manifest:

   ```bash
   kubectl apply --dry-run=client -f deployment.yaml
   ```

8. Apply it to a test cluster:

   ```bash
   kubectl apply -f deployment.yaml
   ```

9. Verify the deployment:

   ```bash
   kubectl get deployment web-app
   ```

**Expected learning outcomes:**

- Edit structured YAML files.
- Understand indentation requirements.
- Use search and replacement.
- Validate changes with Kubernetes tooling.

### 13.3 Project: Automate Repetitive Text Changes

**Objective:** Use Vim macros to transform repetitive configuration entries.

**Scenario:** You have a file containing multiple service names and need to convert each entry into a standardized configuration format.

Initial file:

```text
nginx
redis
mysql
rabbitmq
```

Target format:

```text
SERVICE_nginx=enabled
SERVICE_redis=enabled
SERVICE_mysql=enabled
SERVICE_rabbitmq=enabled
```

Step by step:

1. Open the file:

   ```bash
   vim services.txt
   ```

2. Move to the first line.
3. Start recording:

   ```vim
   qa
   ```

4. Move to the beginning of the line.
5. Insert the prefix `SERVICE_`.
6. Move to the end of the line.
7. Append `=enabled`.
8. Move to the next line.
9. Stop recording with `q`.
10. Apply the macro to the remaining lines using `@a` or an appropriate repeat count.
11. Review the output.
12. Save the file.

**Expected learning outcomes:**

- Understand macro recording.
- Automate repeated editing operations.
- Improve consistency.
- Recognize when automation is more efficient than manual editing.

## 14. Vim Cheat Sheet

This section provides a quick reference for the most important Vim commands.

### 14.1 Modes and Navigation

**Modes**

| Key | Mode or action |
|---|---|
| `Esc` | Return to Normal Mode |
| `i` | Insert before cursor |
| `a` | Insert after cursor |
| `I` | Insert at line beginning |
| `A` | Insert at line end |
| `o` | Open line below |
| `O` | Open line above |
| `v` | Visual character mode |
| `V` | Visual line mode |
| `Ctrl+v` | Visual block mode |
| `R` | Replace Mode |
| `:` | Command-Line Mode |

**Navigation**

| Key | Action |
|---|---|
| `h` | Left |
| `j` | Down |
| `k` | Up |
| `l` | Right |
| `w` | Next word |
| `b` | Previous word |
| `e` | End of word |
| `0` | Start of line |
| `^` | First non-blank character |
| `$` | End of line |
| `gg` | First line |
| `G` | Last line |
| `nG` | Go to line n |
| `Ctrl+f` | Page forward |
| `Ctrl+b` | Page backward |
| `Ctrl+d` | Half-page down |
| `Ctrl+u` | Half-page up |
| `%` | Matching bracket |
| `zz` | Center current line |

### 14.2 Editing and Text Manipulation

**Insert and delete**

| Command | Action |
|---|---|
| `x` | Delete character |
| `dw` | Delete word |
| `dd` | Delete line |
| `3dd` | Delete three lines |
| `D` | Delete to line end |
| `cw` | Change word |
| `cc` | Change line |
| `r` | Replace character |
| `J` | Join current line with next |

**Copy and paste**

| Command | Action |
|---|---|
| `yy` | Copy line |
| `3yy` | Copy three lines |
| `yw` | Copy word |
| `p` | Paste after/below |
| `P` | Paste before/above |
| `u` | Undo |
| `Ctrl+r` | Redo |
| `.` | Repeat last change |

**Indentation**

| Command | Action |
|---|---|
| `>>` | Indent current line |
| `<<` | Unindent current line |
| `3>>` | Indent three lines |
| `3<<` | Unindent three lines |
| `=` | Auto-indent selected text |

### 14.3 Search, Replace, and Files

**Search**

| Command | Action |
|---|---|
| `/text` | Search forward |
| `?text` | Search backward |
| `n` | Next result |
| `N` | Previous result |
| `*` | Search word under cursor forward |
| `#` | Search word under cursor backward |
| `:nohlsearch` | Clear search highlighting |

**Replace**

| Command | Action |
|---|---|
| `:s/a/b/` | Replace first occurrence on current line |
| `:s/a/b/g` | Replace all occurrences on current line |
| `:%s/a/b/g` | Replace throughout the file |
| `:%s/a/b/gc` | Replace throughout with confirmation |
| `:10,20s/a/b/g` | Replace within a line range |

**File management**

| Command | Action |
|---|---|
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:x` | Save if modified and quit |
| `:q!` | Quit without saving |
| `:e file` | Open file |
| `:e!` | Reload and discard changes |
| `:w file` | Save as another file |
| `:ls` | List buffers |
| `:bn` | Next buffer |
| `:bp` | Previous buffer |

### 14.4 Registers, Macros, and Advanced Commands

**Registers**

| Command | Action |
|---|---|
| `"ayy` | Copy line into register a |
| `"ap` | Paste register a |
| `:registers` | Show registers |
| `"+y` | Copy to system clipboard if supported |
| `"+p` | Paste from system clipboard if supported |
| `"_dd` | Delete line without replacing normal registers |

**Macros**

| Command | Action |
|---|---|
| `qa` | Start recording macro a |
| `q` | Stop recording |
| `@a` | Execute macro a |
| `@@` | Repeat last executed macro |
| `10@a` | Execute macro a ten times |

**Splits**

| Command | Action |
|---|---|
| `:split` | Horizontal split |
| `:vsplit` | Vertical split |
| `Ctrl+w h` | Move left |
| `Ctrl+w j` | Move down |
| `Ctrl+w k` | Move up |
| `Ctrl+w l` | Move right |
| `Ctrl+w q` | Close current window |

**External commands**

| Command | Action |
|---|---|
| `:!command` | Execute shell command |
| `:r !command` | Insert command output |
| `:%!sort` | Filter entire buffer through sort |
| `:10,20!sort` | Sort selected line range |

## 15. Vim Interview Questions and Answers

This section contains 100 questions designed to test practical knowledge, command usage, and the ability to solve real editing problems.

### 15.1 Fundamentals and Modes: Questions 1–20

**1. What is Vim?**

Vim is a modal, keyboard-driven text editor commonly used on Linux and Unix systems. It is designed for efficient editing through commands, motions, and text objects.

**2. What is the difference between Vi and Vim?**

Vim stands for Vi Improved. It extends the traditional Vi editor with additional features such as syntax highlighting, improved scripting, visual selection, and more advanced editing capabilities.

**3. What is a modal text editor?**

A modal editor uses different modes to interpret keyboard input. Vim separates navigation, editing, and command operations into different modes.

**4. What is Normal Mode?**

Normal Mode is the default mode used for navigation and editing commands such as deleting, copying, searching, and moving through a file.

**5. How do you enter Insert Mode?**

Press `i` to insert text before the cursor. Other options include `a`, `o`, `O`, `I`, and `A`.

**6. How do you return to Normal Mode?**

Press `Esc`.

**7. What is Visual Mode?**

Visual Mode allows you to select text before performing an operation such as copying, deleting, or indenting.

**8. What is the difference between `v` and `V`?**

`v` selects text character by character, while `V` selects complete lines.

**9. What does `Ctrl+v` do?**

It enters Visual Block Mode, which allows you to select a rectangular region of text.

**10. How do you enter Command-Line Mode?**

Press `:` while in Normal Mode.

**11. How do you save a file?**

Use `:w`.

**12. How do you save and exit Vim?**

Use `:wq` or `:x`.

**13. How do you exit without saving changes?**

Use `:q!`.

**14. What happens when you press `Esc` repeatedly?**

It returns Vim to Normal Mode. Pressing it repeatedly is generally safe.

**15. How do you open a file with Vim?**

Run:

```bash
vim filename
```

**16. How do you open a file at a specific line?**

Run:

```bash
vim +25 filename
```

This opens the file at line 25.

**17. How do you display line numbers?**

Use:

```vim
:set number
```

**18. How do you disable line numbers?**

Use:

```vim
:set nonumber
```

**19. What is Replace Mode?**

Replace Mode allows typed characters to overwrite existing text. Press `R` to enter it and `Esc` to leave it.

**20. Why is understanding Vim modes important?**

Because commands depend on the active mode. Understanding modes prevents accidental editing and makes navigation and text manipulation more efficient.

### 15.2 Navigation and Editing: Questions 21–40

**21. How do you move the cursor left, down, up, and right?**

Use `h`, `j`, `k`, and `l`.

**22. How do you move to the beginning of a line?**

Use `0`.

**23. How do you move to the first non-blank character?**

Use `^`.

**24. How do you move to the end of a line?**

Use `$`.

**25. How do you jump to the beginning of a file?**

Use `gg`.

**26. How do you jump to the end of a file?**

Use `G`.

**27. How do you jump to line 100?**

Use:

```vim
100G
```

**28. What does `w` do?**

It moves the cursor to the beginning of the next word.

**29. What does `b` do?**

It moves the cursor backward to the beginning of the previous word.

**30. What does `e` do?**

It moves the cursor to the end of the current or next word.

**31. How do you delete a complete line?**

Use `dd`.

**32. How do you delete five lines?**

Use `5dd`.

**33. How do you delete a word?**

Use `dw`.

**34. How do you delete from the cursor to the end of a line?**

Use `D` or `d$`.

**35. What does `cw` do?**

It changes the word under the cursor, deleting the relevant text and entering Insert Mode.

**36. What does `cc` do?**

It changes the entire current line.

**37. How do you copy a complete line?**

Use `yy`.

**38. How do you paste copied text?**

Use `p` to paste after or below the cursor and `P` to paste before or above it.

**39. How do you undo an operation?**

Use `u`.

**40. How do you redo an undone operation?**

Use `Ctrl+r`.

### 15.3 Search, Files, and Text Objects: Questions 41–60

**41. How do you search for a word?**

Use `/word` and press Enter.

**42. How do you search backward?**

Use `?word`.

**43. What does `n` do after a search?**

It moves to the next matching occurrence in the search direction.

**44. What does `N` do?**

It moves to the previous matching occurrence.

**45. How do you search for the word under the cursor?**

Use `*` for a forward search or `#` for a backward search.

**46. How do you replace text on the current line?**

Use:

```vim
:s/old/new/g
```

**47. How do you replace text throughout a file?**

Use:

```vim
:%s/old/new/g
```

**48. How do you request confirmation for replacements?**

Use:

```vim
:%s/old/new/gc
```

**49. How do you replace text only between lines 10 and 20?**

Use:

```vim
:10,20s/old/new/g
```

**50. What is a Vim buffer?**

A buffer is an in-memory representation of a file. It can remain open even when it is not currently displayed in a window.

**51. What is a Vim window?**

A window is a viewport that displays a buffer.

**52. What is a Vim tab page?**

A tab page is a collection of windows. It provides another way to organize editing layouts.

**53. How do you list open buffers?**

Use:

```vim
:ls
```

**54. How do you switch to the next buffer?**

Use:

```vim
:bn
```

**55. How do you open a vertical split?**

Use:

```vim
:vsplit filename
```

**56. How do you open a horizontal split?**

Use:

```vim
:split filename
```

**57. How do you move between split windows?**

Use `Ctrl+w` followed by `h`, `j`, `k`, or `l`.

**58. What is a text object?**

A text object represents a structured region such as a word, sentence, paragraph, or text inside brackets or quotation marks.

**59. What does `ciw` do?**

It changes the inner word under the cursor.

**60. What does `di"` do?**

It deletes the text inside the nearest surrounding double quotes, leaving the quotation marks in place.

### 15.4 Registers, Macros, and Configuration: Questions 61–80

**61. What is a Vim register?**

A register is a storage location used to hold text that has been copied, deleted, or recorded.

**62. How do you copy a line into register `a`?**

Use:

```vim
"ayy
```

**63. How do you paste from register `a`?**

Use:

```vim
"ap
```

**64. How do you inspect available registers?**

Use:

```vim
:registers
```

**65. What is the unnamed register?**

It is the default register used by many delete, change, and yank operations.

**66. What is the black-hole register?**

The black-hole register, accessed using `"_`, discards text instead of storing it in the normal registers.

**67. How do you copy text to the system clipboard?**

Use:

```vim
"+y
```

This requires suitable clipboard support.

**68. What is a Vim macro?**

A macro is a recorded sequence of keystrokes that can be replayed to automate repetitive editing operations.

**69. How do you record a macro into register `a`?**

Press:

```vim
qa
```

Perform the editing operations and press `q` to stop recording.

**70. How do you execute a macro?**

Use:

```vim
@a
```

**71. How do you repeat the last executed macro?**

Use:

```vim
@@
```

**72. How do you execute a macro ten times?**

Use:

```vim
10@a
```

**73. What is the purpose of `.vimrc`?**

It is the user's Vim configuration file. It stores preferences, mappings, and other settings.

**74. How do you reload `.vimrc` without restarting Vim?**

Use:

```vim
:source ~/.vimrc
```

**75. How do you enable syntax highlighting?**

Use:

```vim
:syntax on
```

**76. How do you enable relative line numbers?**

Use:

```vim
:set relativenumber
```

**77. How do you configure Vim to use spaces instead of tabs?**

Use:

```vim
:set expandtab
```

**78. How do you configure a two-space indentation width?**

Use:

```vim
:set shiftwidth=2
:set tabstop=2
```

**79. What is a Vim mapping?**

A mapping associates a key sequence with another command or operation, allowing frequently used actions to be triggered more easily.

**80. What is the difference between `map` and `noremap`?**

A recursive mapping may expand other mappings. A non-recursive mapping, such as `nnoremap`, avoids that recursive remapping behavior and is generally safer for custom mappings.

### 15.5 Advanced Usage and DevOps Scenarios: Questions 81–100

**81. How can Vim execute a shell command?**

Use:

```vim
:!command
```

For example:

```vim
:!ls -la
```

**82. How do you insert the output of a shell command into the current buffer?**

Use:

```vim
:r !date
```

**83. What does `:%!sort` do?**

It passes the entire buffer through the external `sort` command and replaces the buffer with the output.

**84. How can you format selected lines using an external command?**

Select the lines and use a filter command such as:

```vim
:!sort
```

Alternatively, specify a line range:

```vim
:10,20!sort
```

**85. How do you create a new line below the cursor?**

Use `o`.

**86. How do you join two lines?**

Use `J` to join the current line with the following line.

**87. How do you repeat the previous editing operation?**

Use `.`.

**88. How do you jump between matching brackets?**

Place the cursor on a bracket and press `%`.

**89. How do you center the current line on the screen?**

Use `zz`.

**90. How can you comment multiple lines in Vim?**

Use Visual Block Mode to select the required column, press `I`, enter the comment character, and press `Esc`.

**91. How would you edit an NGINX configuration safely?**

Create a backup, edit the file using Vim, validate it with `nginx -t`, and reload the service only after successful validation.

**92. How would you update a Kubernetes Deployment manifest?**

Open the YAML file, locate the required field, modify it, validate the manifest, apply it using `kubectl`, and verify the rollout.

**93. Why should YAML indentation be handled carefully in Vim?**

YAML uses indentation to define structure. Incorrect indentation can change the meaning of the document or make it invalid.

**94. How do you investigate an error in a large log file using Vim?**

Open the file, search for relevant terms such as `ERROR`, use `n` and `N` to navigate occurrences, and inspect surrounding context.

**95. How can you compare two configuration files in Vim?**

Open them in separate windows and use Vim's diff mode:

```bash
vimdiff file1.conf file2.conf
```

**96. What should you do before running a macro on hundreds of lines?**

Test it on a small sample, verify the result, and ensure the input structure is consistent.

**97. Why should you use `:set paste` carefully?**

Paste mode changes how Vim handles automatic indentation and other input behavior. It can be useful for terminal pasting, but it should be disabled afterward with `:set nopaste`.

**98. What is the difference between Vim and Neovim?**

Neovim is a community-driven fork of Vim that aims to improve extensibility and development architecture while retaining much of Vim's editing model and command compatibility.

**99. Why is Vim useful for DevOps engineers?**

It works well in terminal-based environments, supports remote administration, and provides efficient editing capabilities for scripts, infrastructure configuration, logs, and application files.

**100. What is the best way to become proficient in Vim?**

Practice daily. Start with modes and navigation, then learn editing operators, search, text objects, registers, macros, and configuration. Apply these skills to real files rather than relying only on memorizing commands.

---

## Final Thoughts

Vim is a tool that rewards consistent practice. At first, its modes and command combinations may feel unfamiliar. However, once the editing model becomes natural, many operations become faster and more precise.

For Linux and DevOps engineers, the real benefit is not simply knowing Vim commands. It is being able to work confidently in terminal-based environments, understand configuration files, and perform controlled changes on remote infrastructure.

**Recommended learning progression:**

1. Master Normal Mode, Insert Mode, and Visual Mode.
2. Practice navigation and basic editing every day.
3. Learn search, replacement, and text objects.
4. Understand buffers, windows, and registers.
5. Automate repetitive operations using macros.
6. Build a practical `.vimrc`.
7. Apply Vim to real Linux, Kubernetes, and automation projects.

The objective is simple: make the editor disappear into your workflow so that you can focus on solving engineering problems rather than thinking about how to edit the file.

**Learn the commands. Understand the workflow. Practice on real systems.**
{% endraw %}
