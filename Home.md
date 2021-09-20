# What is gvos?

**GOVS 3** is a simple operating system written in assembly x86. It can load and run files from a file system, it has a series of usefull [[system-defined interrupts|System defined interrupts]] and a basic shell to interact with all. It runs or x86_64 processor, and needs at least 1MB of ram.

# Commands

* `R <file_name>`: loads and runs the program _\<file_name\>_
* `T`: prints to the screen the file list in the form of a table
* `I <file_name>`: prints info about the file _\<file_name\>_

# Programs

Right now, the OS comes with three programs, but soon more will be added:
* `edit`: a program that allows to view files either in ascii or hexadecimal form
* `3d`: a small 3d engine, it shows a demo spinning cube
* `calc`: a program that evaluates simple expressions
* `game`: a demo showcasing GVOS's graphic capabilities. You can move around with w, a, s and d.