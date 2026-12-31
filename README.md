# Compiler

A compiler written from scratch in Python that translates human-readable source code into executable instructions for a simulated computer.

## What does it do?

A compiler acts as a translator between the programming languages developers use and the low-level instructions a computer's processor understands. For example, a statement like `write(2 + 3);` describes what a program should do. A compiler determines which machine instructions are needed to perform that calculation and display the result, while checking that the program follows the language's rules.

This project accepts programs written in a small, statically typed, object-oriented language and translates them into **Moon assembly**. The generated instructions can then be executed using the included Moon simulator, taking a program from source code all the way to execution.

## Why build a compiler?

Compilers are fundamental to software development, yet much of what happens between writing code and running a program is hidden behind existing tools. The motivation behind this project is to understand that process by building the machinery from scratch, rather than treating the compiler as a black box.

The project implements the major stages of compilation using only Python's standard library, without relying on a parser generator or an existing compiler framework. It explores the connection between programming languages and computer architecture: how source code is interpreted, how errors are detected, how data is arranged in memory, and how high-level instructions are translated into machine operations.

Intermediate outputs make it possible to inspect each stage of the transformation, while the Moon simulator provides a tangible result: a program that actually runs.

## Features

- **Handwritten lexer and LL(1) parser:** tokenizes source code, applies a table-driven predictive grammar, and reports lexical and syntax errors.
- **Abstract syntax tree (AST):** represents program structure independently of its textual syntax, using semantic actions during parsing.
- **Semantic analysis:** uses scoped symbol tables to resolve identifiers, validate types, check function signatures and calls, and detect invalid declarations and class relationships.
- **Memory layout:** computes object sizes, array storage, stack frames, variable offsets, and space for function parameters, return values, and expression temporaries.
- **Assembly generation:** emits Moon instructions for integer expressions, assignments, conditionals, loops, integer I/O, function calls, and array and object-member access.

## How it works

```mermaid
flowchart TD
    A["Source code (.src)"] --> B["Lexical analysis<br/>Characters → tokens"]
    B --> C["Syntax analysis & AST construction<br/>Tokens → program tree"]
    C --> D["Semantic analysis<br/>Symbol tables & type checking"]
    D --> E["Memory layout<br/>Sizes & stack offsets"]
    E --> F["Code generation<br/>Moon assembly (.moon)"]
    F --> G["Moon simulator<br/>Program execution"]
```

The frontend determines whether a program is syntactically and semantically valid. The backend then uses the AST and symbol tables to determine how values are stored and which assembly instructions implement the program. The semantic and backend passes traverse the AST using the **Visitor design pattern**, keeping each compiler phase separate from the underlying node structures.

Code generation is skipped when the compiler detects syntax or semantic errors.

## Getting started

### Prerequisites

- Python **3.10+** (no third-party Python packages required).
- A C compiler such as GCC or Clang, to build the included Moon simulator.
- Git, to clone the repository.

The commands below use a macOS/Linux shell (or WSL on Windows).

### 1. Clone the repository

```bash
git clone https://github.com/TAssalian/compiler.git
cd compiler
```

### 2. Create a source program

Save the following as `inputs/example.src` (create the `inputs/` directory first).

```text
square(integer n) : integer
  do
    return (n * n);
  end;

main
  local
    integer i;
  do
    i = 1;
    while (i <= 3)
      do
        write(square(i));
        i = i + 1;
      end;
  end
```

This program defines a function, calls it inside a loop, and prints the squares of the integers from 1 to 3.

### 3. Compile the program

From the repository root:

```bash
python3 -m backend.client inputs/example.src
```

On success, the compiler produces `outputs/example.moon` along with the symbol tables and diagnostic log. To compile every `.src` file in a directory, pass the directory instead:

```bash
python3 -m backend.client inputs/
```

### 4. Run the generated assembly

Build the simulator from its included C source (rather than depending on the checked-in, platform-specific binary), then load the generated program and the integer I/O utility routines:

```bash
cc moon.c -o outputs/moon_sim
./outputs/moon_sim outputs/example.moon util.m
```

Expected program output (excluding the simulator's loading messages and cycle counter):

```text
1
4
9
```

## Inspect individual compiler phases

Each frontend phase has a standalone command-line driver, so intermediate results can be inspected without running the generated assembly. All output files are written to `outputs/`, using the input file's basename.

| Phase | Command | Generated files |
| --- | --- | --- |
| Lexical analysis | `python3 -m frontend.lexer.lexer_driver inputs/example.src` | `.outlextokens`, `.outlextokensflaci`, `.outlexerrors` |
| Syntax analysis | `python3 -m frontend.parser.parser_driver inputs/example.src` | `.outderivation`, `.outsyntaxerrors` |
| AST construction | `python3 -m frontend.ast.driver.ast_driver inputs/` | `.outast` |
| Semantic analysis | `python3 -m frontend.semantics.client inputs/example.src` | `.outsymboltables`, `.outsemanticerrors` |
| Full compilation | `python3 -m backend.client inputs/example.src` | `.outsymboltables`, `.outsemanticerrors`, `.moon` |

For failed full compilations, inspect the diagnostic log; the corresponding assembly file is left empty. The `inputs/` and `outputs/` directories are ignored by Git and are created locally as needed.

## Repository structure

| Path | Responsibility |
| --- | --- |
| [`frontend/lexer/`](frontend/lexer/) | Character-level scanning and token definitions |
| [`frontend/parser/`](frontend/parser/) | Predictive parsing table, parser, and derivation tracing |
| [`frontend/ast/`](frontend/ast/) | AST node types, semantic actions, and tree serialization |
| [`frontend/semantics/`](frontend/semantics/) | Symbol tables, name resolution, type checking, and diagnostics |
| [`backend/visitors/compute_mem_size_visitor.py`](backend/visitors/compute_mem_size_visitor.py) | Memory allocation and offset computation |
| [`backend/visitors/code_gen_visitor.py`](backend/visitors/code_gen_visitor.py) | Stack-based Moon assembly generation |
| [`backend/client.py`](backend/client.py) | End-to-end compiler driver |
| [`moon.c`](moon.c), [`util.m`](util.m), [`lib.m`](lib.m) | Included Moon simulator and assembly libraries |

## Scope and limitations

- The source language includes integer and floating-point types, arrays, functions, classes, and inheritance. The executable backend primarily targets integer operations: floating-point memory allocation exists, but floating-point literals and arithmetic are not fully implemented.
- The compiler targets the simulated Moon instruction set rather than a production CPU architecture. It does not include a dedicated optimization pass.

The included Moon simulator and libraries are separate runtime tools, credited in their source files to Peter Grogono and Nagi B. F. Mikhail.
