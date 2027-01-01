# Compiler

A compiler written from scratch in Python that translates human-readable source code into executable instructions for a simulated computer.

## What does it do?

A compiler acts as a translator between the programming languages developers use and the low-level instructions a computer's processor understands. For example, a statement like `result = 2 + 3 * 4;` describes what a program should do. A compiler determines which machine instructions are needed to perform that calculation and store the result, while checking that the program follows the language's rules.

This project accepts programs written in a small, statically typed, object-oriented language and translates them into **Moon assembly**. The generated instructions can then be executed using the included Moon simulator, taking a program from source code all the way to execution.

## Why build a compiler?

Compilers are fundamental to software development, yet much of what happens between writing code and running a program is hidden behind existing tools. The motivation behind this project is to understand that process by building the machinery from scratch, rather than treating the compiler as a black box.

The project implements the major stages of compilation using only Python's standard library, without relying on a parser generator or an existing compiler framework. It explores the connection between programming languages and computer architecture: how source code is understood, how errors are detected, how data is arranged in memory, and how high-level instructions are translated into machine operations.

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

## Compiler walkthrough

### Example program

The same program is used in every phase below. It declares an integer called `result`, calculates `2 + 3 * 4`, stores the answer, and prints it. This is also the example used in the [quick start](#getting-started).

```text
main
  local
    integer result;
  do
    result = 2 + 3 * 4;
    write(result);
  end
```

### 1. Lexical analysis — from characters to tokens

The lexer reads the source code character by character and groups it into **tokens**: meaningful units such as an identifier, a keyword, a number, or an operator. It records each token's type, original text (lexeme), and source line. It does not evaluate the expression or decide whether the tokens form a valid statement.

For the assignment on line 5, the lexer produces the following token sequence:

| Source text | `result` | `=` | `2` | `+` | `3` | `*` | `4` | `;` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Token type | `id` | `assign` | `intnum` | `plus` | `intnum` | `mult` | `intnum` | `semi` |

**Output:** a token stream, with entries such as `[id, result, 5]` and `[intnum, 2, 5]`. Invalid characters and malformed tokens are reported in the lexical error log.

### 2. Syntax analysis — checking the structure

The parser checks whether the token sequence follows the language's grammar. The **LL(1) predictive parser** uses a parsing table and one lookahead token to choose grammar rules, rather than guessing or backtracking.

Here is a simplified view of how the grammar groups the assignment. A multiplication belongs inside a term, so `3 * 4` binds more tightly than the addition. A missing semicolon or an invalid expression would be a syntax error.

```mermaid
flowchart TD
    S["Assignment statement"] --> I["id: result"]
    S --> EQ["="]
    S --> EX["Arithmetic expression"]
    S --> SC[";"]
    EX --> T1["Term: 2"]
    EX --> PLUS["+"]
    EX --> T2["Term: 3 * 4"]
    T2 --> F1["Factor: 3"]
    T2 --> MUL["*"]
    T2 --> F2["Factor: 4"]
```

**Output:** a record of the grammar rules applied (a derivation), plus any syntax errors. The diagram omits auxiliary grammar rules used by the actual predictive parsing table.

### 3. Abstract syntax tree (AST) — representing the program

During parsing, semantic actions construct a tree that keeps the meaningful structure of the program while removing unnecessary grammar and punctuation. Unlike the original text, the **abstract syntax tree** explicitly represents which operations belong together.

```mermaid
flowchart TD
    PB["ProgramBlock"] --> VD["VarDecl: integer result"]
    PB --> ST["Statement"]
    PB --> WR["Write"]
    ST --> ID["Id: result"]
    ST --> EQ["AssignOp: ="]
    ST --> ADD["AddOp: +"]
    ADD --> N2["IntNum: 2"]
    ADD --> MUL["MultOp: *"]
    MUL --> N3["IntNum: 3"]
    MUL --> N4["IntNum: 4"]
    WR --> RID["Id: result"]
```

This is the example's AST with literal values and identifier names annotated, and empty wrapper nodes and declaration details omitted for readability. Notice that multiplication is a child of addition, preserving the intended order of operations without needing parentheses in the source.

**Output:** an AST that the remaining compiler phases can traverse using the Visitor pattern.

### 4. Semantic analysis — checking the meaning

A syntactically valid program can still be incorrect. Semantic analysis first builds **symbol tables** to record declarations and their scopes, then checks that references resolve to valid declarations and that types and other language rules are respected.

The declaration of `result` creates the following entry in the symbol table for `main`:

| Name | Kind | Type | Scope |
| --- | --- | --- | --- |
| `result` | Local variable | `integer` | `main` |

```mermaid
flowchart LR
    D["integer result"] --> S["main symbol table<br/>result : integer"]
    R["result in assignment<br/>and write"] --> S
    E["2 + 3 * 4"] --> T["Expression type: integer"]
    S --> C["Assignment types match"]
    T --> C
```

The compiler resolves both uses of `result` to the same declaration, verifies that the arithmetic operands are integers, and checks that the expression can be assigned to an integer variable. An undeclared variable or an incompatible assignment would fail here even if its syntax were valid.

**Output:** scoped symbol tables, type information, and semantic diagnostics. The backend proceeds only when no errors have been detected.

### 5. Memory layout — deciding where values live

Before generating instructions, the compiler determines how much space each value needs and where it will be stored. The memory-size visitor extends the symbol tables with sizes and byte offsets for variables, literals, temporary expression results, and function bookkeeping.

The following is the actual **28-byte stack frame** computed for `main`. Offsets are relative to the frame pointer held in Moon register `r14`.

| Byte offset | Size | Slot | Purpose |
| ---: | ---: | --- | --- |
| 0 | 4 B | `__ret_addr` | Return-address bookkeeping |
| 4 | 4 B | `result` | Local integer variable |
| 8 | 4 B | `__lit1` | Literal `2` |
| 12 | 4 B | `__lit2` | Literal `3` |
| 16 | 4 B | `__lit3` | Literal `4` |
| 20 | 4 B | `__tmp1` | Temporary for `3 * 4` |
| 24 | 4 B | `__tmp2` | Temporary for the addition |
| | **28 B** | | **Total frame size** |

The symbol table also records a zero-byte return-value entry because `main` returns `void`; it occupies no additional memory. The memory layout is computed at compile time. The generated instructions will reserve this frame and populate its values at runtime.

**Output:** an AST and symbol tables annotated with memory sizes and offsets, ready for code generation.

### 6. Code generation — producing Moon assembly

The code-generation visitor uses the AST and calculated memory offsets to emit instructions for the Moon processor. Each high-level operation is translated into smaller steps: load operands, perform an operation, store its result, and invoke runtime routines when needed.

```mermaid
flowchart LR
    M["3 * 4<br/>mul → __tmp1"] --> A["2 + __tmp1<br/>add → __tmp2"]
    A --> S["result = __tmp2<br/>load and store"]
    S --> W["write(result)<br/>call putint"]
```

These instructions are an actual excerpt from the generated assembly, with explanatory comments added. Program setup, literal initialization, and the final assignment and output instructions are omitted here to focus on the arithmetic.

```asm
% Multiply 3 by 4; store the result in __tmp1
lw r1,12(r14)
lw r2,16(r14)
mul r3,r1,r2
sw 20(r14),r3

% Add 2 to __tmp1; store the result in __tmp2
lw r1,8(r14)
lw r2,20(r14)
add r3,r1,r2
sw 24(r14),r3
```

`lw` loads a word from memory into a register; `sw` stores a register's value in memory. The offsets match the stack frame from the previous phase. The remaining generated instructions copy the result into its variable slot and call the `putint` runtime routine to display it.

**Output:** a complete `.moon` assembly file. The compiler has produced the instructions, but has not executed them yet.

### 7. Execution — running the generated program

The Moon simulator (a separate runtime tool, not a compiler phase) assembles and executes the generated instructions. The values are now calculated and stored at the locations determined during compilation:

```mermaid
flowchart LR
    M["__tmp1 = 3 × 4 = 12"] --> A["__tmp2 = 2 + 12 = 14"]
    A --> R["result = 14"]
    R --> C["Console: 14"]
```

The verified program output is:

```text
14
```

The original human-readable source has now been translated into executable machine instructions and produced the expected result.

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

```bash
mkdir -p inputs
```

Save the [example program](#example-program) from the walkthrough as `inputs/example.src`.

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
14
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
