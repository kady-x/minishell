# Mini Shell

## Overview
`minishell` is a Unix-like command-line interpreter written in C using **Flex (Lex)** for lexical analysis and **Bison (Yacc)** for grammar parsing, executing commands via POSIX system calls (`fork`, `execvp`, `waitpid`, `pipe`, `dup2`, `open`, `close`).

## Project Structure
```text
.
├── src/
│   ├── command.h / command.c     # Command and Pipeline data structures
│   ├── builtins.h / builtins.c   # Built-in commands (cd, pwd, exit)
│   ├── executor.h / executor.c   # Process execution, redirection, and pipes
│   └── main.c                    # Main REPL loop and prompt handling
├── parser/
│   ├── shell.l                   # Flex scanner specification
│   └── shell.y                   # Bison parser grammar
├── screenshots/                  # Execution screenshots for required test cases
├── Makefile                      # Build configuration
└── README.md                     # Project documentation