# Day 03 — Terminal Arrow Keys, Argument Order & Short vs. Long Flags

Today I practiced terminal navigation shortcuts, command argument order, and equivalent short/long flags:

* Left / Right arrows: Move the cursor left and right through the current line to fix typos or edit flags without retyping the whole command.
* Up / Down arrows: Cycle backward through previously run commands and forward through command history.
* **Multiple arguments (ncal):**
  * ncal 2021 shows the full calendar for 2021.
  * ncal July 2021 works because ncal expects the month first and the year second ([month] [year]).
  * ncal 2021 July fails because the arguments are in the wrong order.
* Short flags vs. long flags: Commands often offer a single-dash short form and a double-dash long form that do the same thing (such as -u and --universal, or -r and --reverse). Short flags can also be combined after one dash like -ru, which matches --reverse --unique—useful for fast typing in the terminal while long flags stay clear in scripts and notes.
