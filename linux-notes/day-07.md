# Day 07 — Terminal Text Editing (nano)

Today I practiced editing, creating, pasting, wrapping, searching, replacing, and navigating text in the terminal using nano:

* **nano <filename> (e.g., nano text.txt):** Opens an existing file directly in nano for editing; type right away without switching modes.
* **Creating a new file directly (nano <new_filename> + Ctrl + O + Enter):** Opens a new buffer when the file does not exist yet and writes the new file to disk on save without needing touch first.
* **Saving while staying open (Ctrl + O, then Enter):** Runs Write Out to save edits and confirm the filename while keeping the file open in nano.
* **Saving on exit (Ctrl + X, then Y, then Enter):** Initiates exit and saves unsaved changes when prompted with Y and Enter (pressing N discards unsaved edits instead).
* Pasting text (right-click -> Paste in terminal): Pastes clipboard contents into nano at the cursor position (behavior depends on the terminal emulator).
* **Toggling soft wrap (Alt + $ / Alt + Shift + 4 on Windows for Meta + $):** Visually wraps long lines in nano for easier viewing without inserting extra newline characters into the file.
* **Searching text (Ctrl + W, then type term and press Enter):** Opens Where Is to find a word or phrase in the file (Alt + W or Ctrl + W then Enter repeats the search).
* **Search and replace (Ctrl + /, type search term -> Enter, type replacement -> Enter):** Prompts Replace this instance? where Y replaces one match at a time, N skips, and A replaces all matches at once.
* **Jumping to the end or beginning of a document (Alt + / and Alt + \ on Windows):** Alt + / jumps to the end of the file, and Alt + \ jumps back to the beginning.
