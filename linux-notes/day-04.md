+-# Day 04 — Manual Pages (man), Sections, type, which & help

Today I practiced reading manual pages, searching inside a page, reading syntax blueprints, finding commands by keyword and section, identifying command types and file locations, and checking shell builtins:

* **man <command> (e.g., man ncal):** Opens the manual page for a command in the terminal.
* Moving forward and backward: Press Space or f to move forward, and b to move backward.
* **Searching inside man:** Type / followed by a search pattern (such as /-w to find -w / -2w options in ncal), press Enter, and press n to jump to the next match.
* Quitting: Press q to exit the manual page and return to the prompt.
* **SYNOPSIS section:** Shows the command's syntax pattern—bold words are typed literally, placeholders are replaced with values, [brackets] are optional, ... means repeatable, and | means a choice between options.
* **Keyword search (man -k <keyword>, e.g., man -k passwd):** Searches manual page names and descriptions for matching keywords so I can find relevant commands and topics.
* **Manual sections (man <section> <name>, e.g., man 5 passwd):** Opens a specific manual section when a topic has multiple entries—for example, man 1 passwd covers the passwd command (section 1: user commands), while man 5 passwd covers the /etc/passwd file format (section 5: file formats).
* **type <command> (e.g., type ncal, type cd):** Identifies whether a command is an external executable file (in /bin or /usr/bin), a shell builtin, or an alias.
* **which <command> (e.g., which ncal):** Prints the exact executable file path for external commands found in PATH (such as /bin or /usr/bin).
* **Shell builtins & help <builtin> (e.g., help cd):** Commands built into the shell itself do not always have a man page, so help displays their built-in usage and options.
