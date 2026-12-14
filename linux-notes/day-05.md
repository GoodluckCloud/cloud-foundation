# Day 05 — Opening Paths, Current Directory (pwd), Listing (ls), Moving (cd) & Key Directories

Today I practiced opening directories from the terminal, verifying my current working directory, listing directory contents with flags, searching man pages more precisely, navigating directories, comparing path types, and exploring core Linux directories:

* **xdg-open ~:** Opens the current user's home directory (/home/<username>) in the default file manager.
* **xdg-open /:** Opens the top-level root directory (/) of the filesystem (not /root).
* **open vs. xdg-open:** open is used on macOS for opening files/folders, while xdg-open serves that role on Linux desktop environments.
* **pwd (Print Working Directory):** Displays the full absolute path of the directory I am currently in inside the terminal.
* **ls (List):** Lists the files and subdirectories inside a directory—running ls alone shows the current directory, while passing a path like ls /home/user or ls / inspects that target folder without changing where I am.
* **ls -l (Long listing format):** Displays detailed file metadata including permissions, owner, group, size, and modification date.
* **ls -a (All):** Shows all files including hidden entries starting with . (such as ., .., and .git). Checking man ls confirmed these options and how they combine (e.g., ls -la).
* **Targeted man page search (/<term> vs. / <term>, e.g., / comma in man ls):** Typing / searches inside a manual page, and adding a leading space (like / comma) avoids partial matches inside words like command so I reach the exact flag faster (n for next match, N for previous).
* **cd <path> (Change Directory, e.g., cd /home/user):** Moves my current terminal location into the specified directory.
* **cd ~ (or cd):** Quickly jumps straight back to my home directory (/home/<username>) from anywhere on the machine.
* **cd ..:** Moves up one level to the parent directory of my current location.
* Absolute vs. relative paths: An absolute path starts from / (such as cd /home/user), while a relative path starts from the current directory (pwd) and moves step by step (such as cd user from /home or cd .. to go up).
* **Core Linux directories explored with cd:**
  * /bin: Core executable commands/binaries.
  * /etc: System-wide configuration files.
  * /var: Variable/changing data (caches, spools, state files).
  * /var/log: System and application log files.
