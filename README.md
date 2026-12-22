# Jack Compiler

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Compiler](https://img.shields.io/badge/Compiler_Design-00599C?style=for-the-badge)
![Algorithms](https://img.shields.io/badge/Algorithms-238636?style=for-the-badge)

## Project Overview

A compiler for the Jack programming language, developed in Python as part of the Nand to Tetris course at the Hebrew University of Jerusalem.

The project translates high-level Jack programs into virtual machine (VM) instructions through lexical analysis, syntax analysis, symbol management, and code generation.

## Compilation Pipeline

```mermaid
flowchart TD
    A[Jack Source Code] --> B[Tokenizer]
    B --> C[Compilation Engine]
    C --> D[Symbol Table]
    D --> C
    C --> E[VM Writer]
    E --> F[VM Code]
```

## Core Components

| Component | Responsibility |
| --- | --- |
| JackTokenizer | Lexical analysis and token extraction |
| CompilationEngine | Recursive descent parsing and code generation |
| SymbolTable | Variable management and scope handling |
| VMWriter | Generation of virtual machine instructions |
| JackAnalyzer | Syntax analysis and XML output |
| JackCompiler | Main compilation entry point |

## Key Features

- Tokenization and syntax analysis.
- Recursive descent parsing.
- Symbol table and scope management.
- Expression and statement compilation.
- Support for functions, methods, and constructors.
- Conditional statements and loops.
- Array and string handling.
- Virtual machine code generation.

## Technical Skills

- Python
- Compiler Design
- Data Structures and Algorithms
- Object-Oriented Programming
- Recursion
- Computer Architecture
- Low-Level Programming

## Source Code Availability

This repository presents the architecture and functionality of an academic project completed as part of the Nand to Tetris course.

The source code is not publicly available in accordance with the course creators' guidelines.

Developed as a collaborative academic project at the Hebrew University of Jerusalem.
