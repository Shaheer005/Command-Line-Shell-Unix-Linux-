# Command-Line-Shell-Unix-Linux-
Developed a Unix-based shell supporting built-in commands, external program execution, piping, I/O redirection, and background processes using POSIX system calls (fork, exec, pipe, dup2). Focused on process management, inter-process communication, and kernel-level interaction.


## Overview
This project implements a custom Unix-based command-line shell written in C that directly interacts with the Linux kernel using POSIX system calls. The shell provides a functional command-line interface capable of executing built-in and external commands, handling piping, input/output redirection, and background processes.

The project demonstrates core operating system concepts including process creation, inter-process communication, and system-level I/O management.

---

## Features
- Built-in command support (`cd`, `pwd`, `exit`)
- External program execution using `fork()` and `execvp()`
- Command piping (`|`) using UNIX pipes
- Input (`<`) and output (`>`) redirection
- Background process execution using `&`
- Custom shell prompt displaying current working directory

---

## System Concepts Demonstrated
- Process management and scheduling
- Kernel-level interaction via system calls
- Inter-process communication (IPC)
- File descriptor manipulation
- Command parsing and error handling

---

## Technologies Used
- **Language:** C
- **Operating System:** Linux (Ubuntu / Kali)
- **Compiler:** GCC
- **Debugger:** GDB

---

## How to Run
./myshell

---
## Sample Commands
ls
pwd
cd /home/user
ls | grep txt
cat input.txt > output.txt
sleep 10 &

---
```bash
gcc myshell.c -o myshell
