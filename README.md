# Coding Family Season Greeting

A Bash terminal greeting script that displays an animated holiday and New Year message for the Coding Family community.

## What it does

- Prints a festive greeting in the terminal.
- Uses figlet and toilet to render the year and decorative text.
- Uses tput for terminal positioning, colors, and cursor visibility.
- Repeats the greeting animation until interrupted.

## Requirements

- Bash
- Termux or another Unix-like terminal
- ncurses-utils (for tput)
- figlet and toilet
- wget (used to download the Cricket FIGlet font if it is not present)

## Run

From the repository directory:

~~~bash
bash "season greeting to all supporters.sh"
~~~

The script may attempt to install packages and download a font into the Termux prefix. Review the script before running it, especially outside Termux. Press Ctrl+C to stop the animation.

## Notes

This is a small legacy greeting/demo script, not a continuously maintained application. The greeting text and year are currently hard-coded in the script.
