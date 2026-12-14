# Day 06 — Creating Files & Directories, Paths, Timestamps, File Type, Tab Completion & Naming Rules

Today I practiced creating files and directories, targeting paths, modifying timestamps, inspecting file types, speeding up input with Tab completion, and following safe naming/case rules:

* **touch <filename> (e.g., touch chicken.txt):** Creates an empty file if missing, or updates its access and modification timestamps if it already exists.
* **Multiple files (touch <file1> <file2> ..., e.g., touch dog.txt bone.txt):** Creates multiple files at once separated by spaces.
* **Creating in a subfolder without moving into it (touch <dir>/<filename>, e.g., from salt after mkdir pepper, running touch pepper/index.php):** Creates index.php inside pepper while keeping the current working directory in salt.
* **Creating in a parent directory (touch ../<filename>, e.g., touch ../bean.txt):** Uses .. to create a file one level up without leaving the current directory.
* **Creating in the home directory (touch ~/<filename>, e.g., touch ~/mine.txt):** Uses ~ to create a file directly inside /home/<username> from anywhere on the machine.
* **Modifying timestamps (touch):** Updates a file's timestamps—either to the current time by default or to a specific date/time (such as -d or -t).
* **file <filename> (e.g., file chicken.pdf):** Inspects actual file contents/headers to identify the real file type rather than trusting the extension alone.
* **Tab completion (Tab key, e.g., typing just then Tab for just-for-me-and-you.jpg):** Autocompletes long filenames and paths (press Tab twice when multiple matches exist).
* **Characters to avoid in filenames (e.g., spaces, <, >, ", ;, =):** Spaces split arguments into multiple files, < and > trigger shell redirection, ; separates commands, and " or = can cause shell parsing issues.
* **Case sensitivity (e.g., touch App APP aPP):** Linux treats uppercase and lowercase letters as distinct, creating separate files (App, APP, and aPP).
* **mkdir <dir_name> (e.g., mkdir user or mkdir user dog):** Creates one or multiple directories in the current working directory.
* **Creating a directory in home (mkdir ~/<dir_name>, e.g., mkdir ~/June):** Uses ~ to create a folder directly inside /home/<username> from anywhere.
* **Nested parent and child directories (mkdir -p <parent>/<child>, e.g., mkdir -p Love/Hate):** Creates missing parent directories along with nested child folders in one command without failing if parent folders already exist.
