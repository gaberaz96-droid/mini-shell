[README (7).md](https://github.com/user-attachments/files/35572656/README.7.md)
# Mini Shell

A small Unix-like command-line shell implemented in C++. The project demonstrates command tokenization, parsing, process creation, pipelines, input/output redirection, background execution, and basic built-in commands.

## Overview

The shell reads a command line, tokenizes it, builds a command representation, and executes external programs using POSIX process and file-descriptor APIs. It supports pipelines and common redirection operators, and it maintains a log file.

This is an educational mini-shell, not a complete replacement for Bash or another production shell.

## Features

Based on the supplied source:

- Interactive command prompt.
- Tokenization of command lines.
- Execution of external programs using `fork()` and `execvp()`.
- Waiting for child processes using `waitpid()`.
- Multiple simple commands connected through pipes (`|`).
- Input redirection (`<`).
- Output redirection (`>`).
- Output append (`>>`).
- Standard error redirection (`2>`).
- Combined standard output and standard error redirection (`>>&`).
- Background execution using `&`.
- Built-in `cd` command, including defaulting to `$HOME` when no directory is supplied.
- Built-in `exit` command.
- Command table printing for parsed commands.
- Command logging to `myshell.log`.
- Makefile-based compilation and cleanup.

## Technology stack

- C++
- C++11
- GNU Compiler Collection (`g++`)
- POSIX APIs: `fork`, `execvp`, `pipe`, `dup2`, `open`, `close`, `waitpid`, and `chdir`
- Make

## Repository structure

```text
mini-shell/
├── Makefile
├── command.cc
├── command.h
├── tokenizer.cc
├── tokenizer.h
├── myshell.log
└── README.md
```

`out.txt` and other output files may be generated during local runs and are not required source files.

## Architecture

### Tokenizer

`tokenizer.cc` reads the command line and classifies tokens such as:

- Command and argument tokens.
- Pipe (`|`).
- Output redirection (`>`).
- Append redirection (`>>`).
- Input redirection (`<`).
- Background marker (`&`).
- Standard error redirection (`2>`).
- Combined output/error redirection (`>>&`).

### Command representation and execution

`command.h` and `command.cc` define the command and simple-command structures. The parser groups tokens into commands and records redirection and background settings.

The execution path uses POSIX process management:

1. Parse the input into simple commands.
2. Create pipes where required.
3. Fork child processes.
4. Connect standard input/output/error with `dup2()`.
5. Execute external commands with `execvp()`.
6. Wait for foreground processes.
7. Allow background commands to continue without blocking the prompt.

### Built-in commands

- `cd`: changes the shell's current working directory.
- `exit`: terminates the shell.

Built-ins are handled by the shell process rather than executed as external programs.

## Requirements

- Linux, macOS, or another POSIX-compatible environment.
- `g++` with C++11 support.
- `make`.

The project uses POSIX system calls and is not intended to compile unchanged with a standard Windows-only compiler environment.

## Build

From the repository directory:

```bash
make
```

This builds the executable:

```text
myshell
```

The Makefile uses:

```make
g++ -std=c++11 -Wall -Wextra -pedantic -g command.cc tokenizer.cc -o myshell
```

To remove generated build and output files:

```bash
make clean
```

## Run

Start the shell:

```bash
./myshell
```

Enter commands at the prompt. Use `exit` to leave the shell.

## Usage examples

### Run a command

```bash
ls -la
```

### Change directory

```bash
cd /tmp
cd
```

The second form attempts to change to the directory specified by `$HOME`.

### Pipe commands

```bash
ls -l | grep ".cc"
cat command.cc | grep "fork"
```

### Redirect standard input

```bash
sort < names.txt
```

### Redirect standard output

```bash
ls -l > listing.txt
```

### Append standard output

```bash
echo "another line" >> listing.txt
```

### Redirect standard error

```bash
ls missing-file 2> errors.txt
```

### Redirect standard output and error

```bash
command >>& combined-output.txt
```

### Run in the background

```bash
sleep 10 &
```

These examples use the operators recognized by the project's tokenizer. Complex shell quoting, expansion, globbing, and shell scripting syntax should not be assumed to work like Bash.

## Build artifacts and logging

- `myshell` is the compiled executable.
- `myshell.log` is used by the shell's logging implementation.
- `make clean` removes the executable and selected output/log files.

## Current limitations

- Tokenization is whitespace-oriented and does not implement full shell quoting or escaping semantics.
- No complete Bash-compatible variable expansion, command substitution, globbing, job control, or shell scripting support is provided.
- Only the built-ins implemented in the source (notably `cd` and `exit`) should be expected.
- Error handling and edge cases may differ from a production shell.
- The shell depends on POSIX process and file-descriptor behavior.

## Future improvements

- Add quoted strings and escape-sequence handling.
- Add environment-variable expansion.
- Add command history and line editing.
- Add more built-in commands.
- Improve job control and background-process reporting.
- Add parser and execution tests.
- Improve error messages for malformed pipelines and redirections.

## License

No license file is included. Add a license before distributing or accepting contributions.

## Author

Developed as a C++ systems-programming project. Add the author's name and profile links here.
