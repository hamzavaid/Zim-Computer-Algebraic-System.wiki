# Description

**Zim 2.0 Computer Algebraic System**

**Zim** is an exact symbolic mathematics engine written in TypeScript. It parses mathematical expressions into a structured abstract syntax tree, performs deterministic symbolic simplification, solves several classes of equations and systems, and exposes the same mathematics engine through a programmatic API, command-line interface, and local graphical interface.

Zim 2.0 is a complete redesign of the original JavaScript implementation. The original system is preserved in [`legacy/`](https://github.com/hamzavaid/Zim-Computer-Algebraic-System/tree/main/legacy) for historical comparison, while the current implementation lives in the TypeScript workspace under [`packages/`](https://github.com/hamzavaid/Zim-Computer-Algebraic-System/tree/main/packages).

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Expression Pipeline](#expression-pipeline)
- [Exact Arithmetic](#exact-arithmetic)
- [Parser and AST](#parser-and-ast)
- [Simplification Engine](#simplification-engine)
- [Equation Solvers](#equation-solvers)
- [Linear Systems](#linear-systems)
- [Public API](#public-api)
- [JSON API v1](#json-api-v1)
- [Command-Line Interface](#command-line-interface)
- [Graphical Interface](#graphical-interface)
- [Installation](#installation)
- [Development Commands](#development-commands)
- [Repository Structure](#repository-structure)
- [Testing and Regression Datasets](#testing-and-regression-datasets)
- [Continuous Integration](#continuous-integration)
- [Current Limitations](#current-limitations)
- [Design Principles](#design-principles)
- [Legacy Implementation](#legacy-implementation)

---

# Overview

Zim is designed around a small symbolic mathematics core rather than around direct string manipulation.

A mathematical expression such as:

```text
x^2 + 2*x + 1 = 0
```

is processed through several distinct layers:

```text
Source Text
    │
    ▼
Lexer
    │
    ▼
Parser
    │
    ▼
Abstract Syntax Tree
    │
    ├──► Formatter
    ├──► LaTeX Renderer
    ├──► Simplifier
    ├──► Solver
    ├──► Serializer
    └──► Evaluation / Visitors
```

This architecture keeps parsing, symbolic manipulation, equation solving, presentation, and external interfaces independent from one another.

The same core engine is used by:

- the Node.js API,
- the command-line interface,
- the versioned JSON protocol,
- and the browser GUI.

---

# Features

## Symbolic expressions

Zim currently supports:

- integers
- finite decimals
- exact rational numbers
- variables
- unary positive and negative operators
- addition
- subtraction
- multiplication
- division
- modulo
- powers
- function calls
- absolute-value notation
- equations

Examples:

```text
1/3 + 1/6
x^2 + 4*x + 4
sqrt(x + 1)
abs(x)
exp(2*x)
ln(x)
x^2 = 4
```

Finite decimal input is converted to exact rational values internally rather than immediately becoming floating-point numbers.

---

## Symbolic simplification

The simplifier currently includes rewrite systems for:

- constant folding
- algebraic identities
- signs
- powers
- safe cancellation
- like terms

Examples:

```text
1 * (2 + 3)
```

becomes:

```text
5
```

and:

```text
1/3 + 1/6
```

becomes exactly:

```text
1/2
```

The simplifier can also return the individual rewrite rules that were applied.

---

## Equation solving

Zim supports several equation classes.

### Linear equations

Example:

```text
2*x + 4 = 10
```

Result:

```text
x = 3
```

### Quadratic equations

Example:

```text
x^2 = 4
```

Result:

```text
x = -2, 2
```

Both real and selected complex-domain solving are supported.

Example:

```text
x^2 + 1 = 0
```

with the complex domain enabled gives:

```text
x = -i, i
```

### Higher-degree polynomials

Zim can solve a number of higher-degree polynomial forms symbolically, including:

- polynomials with exact rational roots
- reducible polynomial factors
- binomial equations
- power-composition forms

The polynomial solver combines:

- exact coefficient representation
- rational-root candidate generation
- exact polynomial evaluation
- synthetic division
- recursive reduction to lower-degree equations

For unsupported irreducible factors, Zim returns an explicit `unsupported` result rather than silently approximating the answer.

### Rational equations

Equations containing the variable in a denominator can be converted into rational-polynomial representations.

Zim performs:

1. rational-function conversion,
2. cross multiplication,
3. polynomial solving,
4. denominator exclusion checking.

Example forms include:

```text
1/x = 2
```

Candidate solutions that invalidate an original denominator are filtered from the final result.

### Transcendental equations

Zim contains targeted symbolic support for several transcendental patterns.

Currently recognized forms include selected:

- exponential equations
- natural logarithms
- logarithmic combinations
- square-root equations
- standard trigonometric patterns
- Lambert W forms

The transcendental solver is intentionally pattern-based. Zim does not attempt arbitrary symbolic rearrangement of every possible transcendental expression.

---

# Architecture

The repository is organized as an npm workspace:

```text
Zim-Computer-Algebraic-System/
│
├── packages/
│   ├── core/
│   ├── cli/
│   └── gui/
│
├── datasets/
│   ├── regression/
│   ├── future/
│   └── gui/
│
├── scripts/
├── legacy/
├── .github/
├── package.json
└── README.md
```

The three primary packages are intentionally separated.

## `@zim/core`

Contains all symbolic mathematics functionality.

Responsibilities include:

- tokenization
- parsing
- AST construction
- exact rational arithmetic
- normalization
- symbolic simplification
- equation solving
- system solving
- evaluation
- formatting
- LaTeX generation
- serialization
- public API definitions

No GUI or CLI logic belongs in the core package.

## `@zim/cli`

Provides a terminal interface around `@zim/core`.

The CLI does not implement mathematics itself. It acts as another client of the symbolic engine.

## `@zim/gui`

Provides a local browser application and HTTP server.

The GUI communicates with the mathematics engine through the serialized API contract rather than directly manipulating internal solver structures.

---

# Expression Pipeline

A typical request follows this path:

```text
"x^2 + 1 = 0"
        │
        ▼
      Lexer
        │
        ▼
      Tokens
        │
        ▼
      Parser
        │
        ▼
       AST
        │
        ▼
 Solver Dispatcher
        │
        ├── Linear Solver
        ├── Quadratic Solver
        ├── Polynomial Solver
        ├── Rational Equation Solver
        └── Transcendental Solver
        │
        ▼
   SolveResult
        │
        ├── Plain-text Formatter
        ├── LaTeX Formatter
        └── API Serializer
```

This separation makes the solver independent of the input and output interfaces.

---

# Exact Arithmetic

One of Zim's central design decisions is avoiding unnecessary floating-point arithmetic.

Internally, exact numeric expressions can be represented as:

```ts
{
  kind: "constant",
  value: bigint
}
```

or:

```ts
{
  kind: "rational",
  numerator: bigint,
  denominator: bigint
}
```

For example:

```text
0.5
```

can be represented exactly as:

```text
1/2
```

rather than as an IEEE-754 approximation.

Exact arithmetic is used extensively throughout:

- simplification
- polynomial coefficients
- rational root testing
- quadratic solving
- rational equations
- linear-system elimination

---

# Parser and AST

Zim uses a custom lexer and parser.

The parser builds a strongly typed abstract syntax tree.

Core expression node types include:

```text
Constant
Rational
Variable
UnaryExpression
BinaryExpression
FunctionExpression
Equation
```

For example:

```text
x + 2
```

conceptually becomes:

```text
BinaryExpression(+)
├── Variable(x)
└── Constant(2)
```

An equation:

```text
x + 2 = 5
```

becomes:

```text
Equation
├── BinaryExpression(+)
│   ├── Variable(x)
│   └── Constant(2)
└── Constant(5)
```

## Supported syntax

Examples:

```text
12
.5
12.50
x
velocity2
_internal
-x
+x
x^2
x * y
x / 3
x % 2
x mod 2
x + y
(x + 1)
sqrt(x)
f(x, y)
|x|
x = 4
```

Implicit multiplication such as `2x` is not currently supported. Use `2 * x`.

---

# Simplification Engine

Zim's simplifier is rule-driven.

The default rule sequence currently contains:

```text
constant folding
identity rules
sign rules
power rules
safe cancellation
like-term rules
```

Each rule receives an expression and simplification context and may return a rewritten expression.

The engine repeatedly applies rules until no further changes occur.

A maximum iteration count protects against accidental infinite rewrite cycles.

## Domain-safe simplification

Zim avoids transformations that are only conditionally valid.

For example:

```text
x / x
```

is not automatically reduced to:

```text
1
```

because `x = 0` would make the original expression undefined.

A caller can explicitly supply known nonzero variables:

```js
simplify(parse("x/x + x^0"), {
  nonZeroVariables: ["x"]
});
```

---

# Equation Solvers

The solver dispatcher determines which subsystem should handle an equation.

```text
Equation
   │
   ├── variable denominator?
   │       └── Rational Equation Solver
   │
   ├── transcendental structure?
   │       └── Transcendental Solver
   │
   └── polynomial
           │
           ├── degree ≤ 1 → Linear Solver
           ├── degree = 2 → Quadratic Solver
           └── degree > 2 → Polynomial Solver
```

Possible result classifications include:

```text
solution
multiple-solutions
identity
no-solution
unsupported
```

---

# Linear Systems

Zim supports simultaneous linear equations using exact Gaussian elimination.

Example:

```text
x + y = 5
x - y = 1
```

Result:

```text
x = 3
y = 2
```

The result is classified as one of:

```text
unique
infinite
no-solution
unsupported
```

---

# Public API

After building the project, the core API can be consumed from Node.js.

```js
const {
  parse,
  simplify,
  solve,
  solveSystem,
  format,
  toLatex,
  execute
} = require("@zim/core");
```

## Parsing

```js
const ast = parse("x^2 + 2*x + 1");
console.log(ast);
```

## Simplification

```js
const ast = parse("1/3 + 1/6 + x * 0");

const result = simplify(ast, {
  debug: true
});

console.log(format(result.expression));
```

## Solving

```js
const solution = solve(
  parse("x^2 = 4"),
  {
    variable: "x"
  }
);
```

## Complex domain

```js
const solution = solve(
  parse("x^2 + 1 = 0"),
  {
    variable: "x",
    domain: "complex"
  }
);
```

## Systems of equations

```js
const system = solveSystem(
  [
    parse("x + y = 5"),
    parse("x - y = 1")
  ],
  ["x", "y"]
);
```

---

# JSON API v1

Zim exposes a stable serialized API contract through:

```text
version: "1.0"
```

Supported operations are:

```text
parse
simplify
solve
solve-system
format
latex
```

The machine-readable JSON Schema is stored at:

[`packages/core/schema/api-v1.schema.json`](https://github.com/hamzavaid/Zim-Computer-Algebraic-System/blob/main/packages/core/schema/api-v1.schema.json)

Example request:

```json
{
  "version": "1.0",
  "operation": "solve",
  "expression": "x^2 = 2",
  "variable": "x"
}
```

---

# Command-Line Interface

Build the project first:

```sh
npm run build
```

## Parse

```sh
node packages/cli/dist/cli.js parse "x^2 = 4"
```

## Simplify

```sh
node packages/cli/dist/cli.js simplify "1 * (2 + 3)"
```

## Simplification trace

```sh
node packages/cli/dist/cli.js simplify --trace "1 * (2 + 3)"
```

## Solve

```sh
node packages/cli/dist/cli.js solve --variable x "x^2 = 4"
```

## Complex solving

```sh
node packages/cli/dist/cli.js solve --variable x --domain complex "x^2 + 1 = 0"
```

## Systems

```sh
node packages/cli/dist/cli.js system --variables x,y "x + y = 5; x - y = 1"
```

## LaTeX

```sh
node packages/cli/dist/cli.js latex "x^2 = 1/4"
```

## REPL

```sh
node packages/cli/dist/cli.js repl
```

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Operation completed successfully |
| `2` | Invalid command or input |
| `3` | Input was valid but the requested solve operation is unsupported |

---

# Graphical Interface

Start the GUI with:

```sh
npm run start:gui
```

Then open:

```text
http://127.0.0.1:3210
```

The port can be changed with `ZIM_GUI_PORT`.

## GUI capabilities

The interface currently supports:

- parsing expressions
- simplifying expressions
- solving equations
- selecting real or complex solve domains
- displaying plain-text results
- native MathML rendering
- displaying LaTeX
- viewing serialized AST structures
- viewing transformation steps
- expression history
- copying plain text
- copying LaTeX
- copying JSON responses
- light and dark themes
- keyboard execution
- backend error display

The browser communicates with:

```text
POST /api/v1
```

and uses the same core API as the CLI and programmatic interface.

---

# Installation

## Requirements

- Node.js 20 or newer
- npm

Clone the repository:

```sh
git clone https://github.com/hamzavaid/Zim-Computer-Algebraic-System.git
cd Zim-Computer-Algebraic-System
```

Install dependencies:

```sh
npm install
```

Run the full validation suite:

```sh
npm run check
```

---

# Development Commands

```sh
npm run build
npm run build:core
npm run build:cli
npm run build:gui
npm test
npm run lint
npm run format:check
npm run check
npm run clean
```

The cleanup script removes generated:

```text
packages/core/dist
packages/cli/dist
packages/gui/dist
```

---

# Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── datasets/
│   ├── future/
│   ├── gui/
│   └── regression/
│
├── legacy/
│
├── packages/
│   ├── cli/
│   ├── core/
│   └── gui/
│
├── scripts/
│   └── clean.js
│
├── package.json
└── README.md
```

---

# Testing and Regression Datasets

The core test suite covers areas including:

```text
lexer
parser
normalization
simplification
rewrite rules
polynomials
linear solving
quadratic solving
advanced solvers
rational visitors
public API
legacy parsing compatibility
future datasets
```

The CLI and GUI maintain independent test suites as well.

## Regression datasets

[`datasets/regression`](https://github.com/hamzavaid/Zim-Computer-Algebraic-System/tree/main/datasets/regression)

contains cases used to ensure previously supported behavior continues working.

## Future capability datasets

[`datasets/future`](https://github.com/hamzavaid/Zim-Computer-Algebraic-System/tree/main/datasets/future)

contains advanced equation families and capability-boundary cases.

---

# Continuous Integration

GitHub Actions validates pushes and pull requests against:

```text
Node.js 20
Node.js 22
```

Each CI run performs:

```sh
npm ci
npm run check
```

That verifies installation, build, tests, linting, and formatting.

---

# Current Limitations

Current important boundaries include:

- general irreducible cubic formulas
- general irreducible quartic formulas
- arbitrary numerical root approximation
- nonlinear systems
- arbitrary transcendental rearrangement
- interval-valued solution sets
- general symbolic inequalities
- implicit multiplication

Zim intentionally returns `unsupported` instead of silently producing unreliable results.

---

# Design Principles

## Exact before approximate

Where possible, Zim retains rational and integer values exactly.

## Explicit unsupported states

Unsupported symbolic forms are distinct from mathematically having no solution.

## Domain-safe algebra

Transformations that change the valid mathematical domain are not performed unless their assumptions are known.

## Deterministic rewriting

Simplification is implemented as an ordered rule system rather than string replacement.

## Interface separation

```text
CLI ──────┐
          │
GUI ──────┼──► Core
          │
API ──────┘
```

## Structured mathematics

Expressions are represented as AST nodes rather than repeatedly manipulating raw strings.

## Stable external protocol

External applications can use API v1 rather than depending directly on internal classes.

---

# Legacy Implementation

The original JavaScript implementation is preserved under:

[`legacy/`](https://github.com/hamzavaid/Zim-Computer-Algebraic-System/tree/main/legacy)

It is retained for:

- historical comparison
- regression testing
- observing the evolution of Zim's architecture

It is not imported by the production Zim 2 core.

---

# Example Workflow

```sh
npm install
npm run build
node packages/cli/dist/cli.js solve --variable x "x^2 - 5*x + 6 = 0"
```

Or start the GUI:

```sh
npm run start:gui
```

and visit:

```text
http://127.0.0.1:3210
```

Validate the entire repository with:

```sh
npm run check
```

---

# Project Status

Zim 2.0 currently provides:

```text
custom lexer
custom parser
typed AST
exact rational arithmetic
normalization
rewrite-based simplification
linear solver
quadratic solver
higher-order polynomial solver
rational-equation solver
selected transcendental solving
exact linear-system solver
structured solve results
text formatter
LaTeX generation
JSON serialization
versioned API
CLI
REPL
local browser GUI
regression datasets
automated tests
GitHub Actions CI
```

Future development can extend these layers independently without requiring a redesign of the entire system.

---

# Source

Repository:

https://github.com/hamzavaid/Zim-Computer-Algebraic-System
