# Zim 2.0 Computer Algebraic System

**Zim** is an exact symbolic mathematics engine written in TypeScript. It is designed to be embedded into developer tools, educational software, engineering applications, command-line workflows, and local web applications that need deterministic symbolic parsing, simplification, equation solving, exact arithmetic, structured output, or mathematical formatting.

Zim parses mathematical input into a typed abstract syntax tree, performs symbolic transformations using deterministic rewrite rules, solves supported classes of equations, and exposes the same mathematics engine through three primary interfaces:

- a programmatic TypeScript/Node.js API,
- a command-line interface,
- and a local graphical interface backed by a versioned JSON API.

Zim 2.0 is a complete redesign of the original JavaScript implementation. The original system is preserved under [`legacy/`](https://github.com/hamzavaid/Zim-Computer-Algebraic-System/tree/main/legacy) for historical comparison, while the current implementation lives under [`packages/`](https://github.com/hamzavaid/Zim-Computer-Algebraic-System/tree/main/packages).

---

## Contents

- [Overview](#overview)
- [How to Use Zim](#how-to-use-zim)
- [Programmatic API](#programmatic-api)
- [Command-Line Interface](#command-line-interface)
- [Graphical Interface](#graphical-interface)
- [Supported Mathematics](#supported-mathematics)
- [JSON API v1](#json-api-v1)
- [Expression Syntax](#expression-syntax)
- [Error Handling](#error-handling)
- [Architecture](#architecture)
- [Parser and AST](#parser-and-ast)
- [Exact Arithmetic](#exact-arithmetic)
- [Simplification Engine](#simplification-engine)
- [Solver Architecture](#solver-architecture)
- [Testing and Regression Datasets](#testing-and-regression-datasets)
- [Development](#development)
- [Current Limitations](#current-limitations)
- [Legacy Implementation](#legacy-implementation)

---

# Overview

Zim is structured as a reusable symbolic-math backend rather than as a single calculator application.

A mathematical expression such as:

```text
x^2 + 2*x + 1 = 0
```

moves through a pipeline similar to:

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
Typed AST
    │
    ├──► Simplifier
    ├──► Equation Solver
    ├──► Evaluator
    ├──► Formatter
    ├──► LaTeX Renderer
    └──► Serializer
```

The same core package is used by the API, CLI, and GUI. This means a developer can choose the interface that best matches their application without changing the underlying symbolic engine.

Typical uses include:

- adding symbolic equation solving to another Node.js application,
- building a math editor or calculator UI,
- generating normalized or simplified forms of user-entered expressions,
- validating and parsing mathematical input,
- producing ASTs for downstream analysis,
- generating LaTeX or readable text,
- solving exact linear systems,
- scripting symbolic operations in CI, shell scripts, or development tools,
- building a browser frontend against the versioned Zim protocol.

---

# How to Use Zim

Zim currently provides three primary integration paths.

## 1. Programmatic API

Use `@zim/core` directly when Zim is part of another TypeScript or Node.js application.

Best for:

- backend services,
- math-enabled developer tools,
- educational applications,
- custom GUIs,
- static analysis,
- equation-processing pipelines,
- application-specific mathematical workflows.

Example:

```js
const {
  parse,
  simplify,
  solve,
  format
} = require("@zim/core");

const ast = parse("x^2 - 5*x + 6 = 0");

const result = solve(ast, {
  variable: "x"
});

console.log(format(result.values[0]));
```

---

## 2. Command-Line Interface

Use the CLI when symbolic operations need to be performed from a terminal, script, development tool, or automated pipeline.

Best for:

- manual testing,
- shell scripts,
- debugging expressions,
- CI verification,
- quick experimentation,
- inspecting serialized ASTs.

Example:

```sh
node packages/cli/dist/cli.js solve --variable x "x^2 - 5*x + 6 = 0"
```

---

## 3. Graphical Interface

Use the local GUI when a developer or tester wants an interactive frontend for Zim.

Best for:

- visual testing,
- solver demonstrations,
- debugging parse trees,
- inspecting rewrite steps,
- testing real and complex domains,
- reviewing text, LaTeX, JSON, and MathML output.

Start it with:

```sh
npm run start:gui
```

Then open:

```text
http://127.0.0.1:3210
```

---

# Programmatic API

The recommended integration point for application developers is:

```text
@zim/core
```

The core package exposes symbolic parsing, simplification, solving, formatting, LaTeX generation, system solving, serialization, and the versioned API executor.

## Basic import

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

---

## Parsing expressions

Use `parse()` to convert a source string into Zim's typed AST.

```js
const ast = parse("x^2 + 2*x + 1");
```

The result is a structured syntax tree rather than a string.

Conceptually:

```text
BinaryExpression(+)
├── BinaryExpression(+)
│   ├── BinaryExpression(^)
│   │   ├── Variable(x)
│   │   └── Constant(2)
│   └── BinaryExpression(*)
│       ├── Constant(2)
│       └── Variable(x)
└── Constant(1)
```

This is useful if your application needs to inspect mathematical structure before simplifying or solving.

---

## Parsing equations

```js
const equation = parse("x^2 = 4");
```

Equations are represented using a dedicated equation node with:

```text
left
right
```

expressions.

---

## Simplifying expressions

```js
const result = simplify(
  parse("1/3 + 1/6 + x * 0")
);

console.log(format(result.expression));
```

Output:

```text
1/2
```

The simplifier returns an object containing the resulting expression and, optionally, transformation steps.

---

## Requesting simplification steps

```js
const result = simplify(
  parse("1 * (2 + 3)"),
  {
    debug: true
  }
);

for (const step of result.steps) {
  console.log(step.rule);
  console.log(format(step.before));
  console.log(format(step.after));
}
```

This is useful for:

- educational applications,
- debugging,
- explaining transformations,
- exposing simplification traces to a UI.

---

## Domain-aware simplification

Zim avoids unsafe simplifications unless the caller provides the required assumptions.

For example:

```text
x / x
```

is not automatically reduced to:

```text
1
```

because `x = 0` would make the original expression undefined.

If your application already knows that `x != 0`, pass:

```js
const result = simplify(
  parse("x/x + x^0"),
  {
    nonZeroVariables: ["x"]
  }
);
```

This allows Zim to apply transformations that depend on those assumptions.

---

## Solving equations

Use `solve()` with a parsed equation and target variable.

```js
const result = solve(
  parse("x^2 = 4"),
  {
    variable: "x"
  }
);
```

Possible result kinds include:

```text
solution
multiple-solutions
identity
no-solution
unsupported
```

Example handling:

```js
switch (result.kind) {
  case "solution":
    console.log(format(result.value));
    break;

  case "multiple-solutions":
    console.log(result.values.map(format));
    break;

  case "identity":
    console.log("All valid values satisfy the equation.");
    break;

  case "no-solution":
    console.log("No solution.");
    break;

  case "unsupported":
    console.log(result.reason);
    break;
}
```

This explicit result model is important for software integrations because `unsupported` is not treated as equivalent to `no-solution`.

---

## Solving in the complex domain

The default domain is real.

To allow supported complex solutions:

```js
const result = solve(
  parse("x^2 + 1 = 0"),
  {
    variable: "x",
    domain: "complex"
  }
);
```

Example result:

```text
x = -i, i
```

---

## Solving linear systems

Use `solveSystem()` for simultaneous linear equations.

```js
const equations = [
  parse("x + y = 5"),
  parse("x - y = 1")
];

const result = solveSystem(
  equations,
  ["x", "y"]
);
```

Possible result kinds:

```text
unique
infinite
no-solution
unsupported
```

For a unique solution:

```js
if (result.kind === "unique") {
  for (const [name, value] of Object.entries(result.solution)) {
    console.log(`${name} = ${format(value)}`);
  }
}
```

Zim performs exact Gaussian elimination, so rational values remain exact.

---

## Formatting expressions

Use:

```js
format(ast);
```

to convert an AST back into readable text.

Example:

```js
const ast = parse("x^2 + 1/2");

console.log(format(ast));
```

---

## Generating LaTeX

Use:

```js
toLatex(ast);
```

Example:

```js
const ast = parse("x^2 = 1/4");

console.log(toLatex(ast));
```

This is useful when integrating Zim with:

- MathJax,
- KaTeX,
- documentation systems,
- PDF generation,
- math-enabled editors.

---

## Using the versioned API executor

Applications that want a serialization-safe contract can use:

```js
execute()
```

instead of calling internal functions directly.

Example:

```js
const response = execute({
  version: "1.0",
  operation: "solve",
  expression: "x^2 = 2",
  variable: "x"
});
```

The response contains only JSON-compatible data.

This is the recommended path when:

- building a service boundary,
- passing Zim results between processes,
- exposing Zim over HTTP,
- writing clients in other languages.

---

# Command-Line Interface

The CLI provides direct access to Zim from the terminal.

Build first:

```sh
npm run build
```

The executable entry point is:

```text
packages/cli/dist/cli.js
```

---

## General syntax

```text
zim parse <expression>

zim simplify [--trace] <expression>

zim solve --variable <name>
          [--domain real|complex]
          <equation>

zim system --variables <name,...>
           <equation; equation; ...>

zim latex <expression-or-equation>

zim repl
```

If running directly from the repository:

```sh
node packages/cli/dist/cli.js ...
```

---

## `parse`

Parses an expression or equation and prints the serialized AST.

```sh
node packages/cli/dist/cli.js parse "x^2 = 4"
```

Useful for:

- parser debugging,
- AST inspection,
- tooling development,
- verifying how expressions are interpreted.

---

## `simplify`

Simplifies an expression.

```sh
node packages/cli/dist/cli.js simplify "1/3 + 1/6"
```

Output:

```text
1/2
```

### Trace mode

Use:

```sh
node packages/cli/dist/cli.js simplify --trace "1 * (2 + 3)"
```

Trace mode prints rewrite steps in the form:

```text
[rule-name] before -> after
```

This is particularly useful when developing new simplification rules.

---

## `solve`

Solves an equation for a named variable.

```sh
node packages/cli/dist/cli.js solve --variable x "2*x + 4 = 10"
```

Example output:

```text
x = 3
```

The variable is required:

```text
--variable x
```

or:

```text
-v x
```

---

## Selecting a solve domain

The CLI supports:

```text
real
complex
```

Example:

```sh
node packages/cli/dist/cli.js solve \
  --variable x \
  --domain complex \
  "x^2 + 1 = 0"
```

---

## `system`

Solves simultaneous linear equations.

```sh
node packages/cli/dist/cli.js system \
  --variables x,y \
  "x + y = 5; x - y = 1"
```

Equations are separated with semicolons.

Variables are supplied as a comma-separated list.

---

## `latex`

Converts an expression or equation into LaTeX.

```sh
node packages/cli/dist/cli.js latex "x^2 = 1/4"
```

Useful for:

- documentation generation,
- quick formatting,
- piping mathematical output into other tools.

---

## REPL

Start the interactive REPL:

```sh
node packages/cli/dist/cli.js repl
```

or run the executable without arguments.

Prompt:

```text
zim>
```

Example session:

```text
zim> solve --variable x x^2=4
x = -2, 2

zim> simplify --trace 1*(2+3)
...

zim> exit
```

The REPL is useful when testing several expressions without restarting the process.

---

## CLI exit codes

| Code | Meaning |
|---:|---|
| `0` | Successful operation |
| `2` | Invalid command, invalid syntax, or invalid input |
| `3` | Expression parsed successfully, but solving that form is unsupported |

This allows the CLI to be safely used from automation scripts.

Example:

```sh
node packages/cli/dist/cli.js solve --variable x "x^2 = 4"

if [ $? -eq 0 ]; then
  echo "Solved successfully"
fi
```

---

# Graphical Interface

Zim includes a local web interface intended for interactive development, visualization, and testing.

Start the GUI:

```sh
npm run start:gui
```

Then open:

```text
http://127.0.0.1:3210
```

The server binds to loopback by default.

---

## Configuring the port

Set:

```text
ZIM_GUI_PORT
```

Example:

```sh
ZIM_GUI_PORT=8080 npm run start:gui
```

---

## GUI capabilities

The current GUI supports:

- parsing expressions,
- simplifying expressions,
- solving equations,
- selecting real or complex domains,
- plain-text output,
- MathML rendering,
- LaTeX output,
- AST inspection,
- transformation-step inspection,
- expression history,
- copy-to-clipboard actions,
- light and dark themes,
- keyboard execution,
- structured error reporting.

---

## Math rendering

The browser renders serialized AST output as native MathML.

Supported visual structures include:

- constants,
- rational numbers,
- variables,
- unary expressions,
- binary expressions,
- fractions,
- powers,
- equations,
- functions,
- square roots.

Because the browser receives structured serialized expressions, the GUI does not need to re-parse the mathematical source itself.

---

## AST inspection

After parsing or solving, the GUI can display the returned AST as an expandable tree.

This is useful when developing:

- new parser behavior,
- simplification rules,
- solver logic,
- serializers,
- external Zim clients.

---

## Transformation steps

When the backend returns simplification or solve steps, the GUI displays them in a dedicated section.

This makes the GUI useful as a development/debugging surface instead of only as a calculator.

---

## Local history

The GUI stores recent expressions using browser local storage when available.

The most recent entries can be selected again without retyping them.

The history is client-side only.

---

## Copying output

The GUI can copy:

- plain-text output,
- LaTeX,
- serialized JSON.

This is useful for debugging integrations or transferring output into another application.

---

## Theme support

The GUI supports light and dark modes.

The selected theme is stored locally when browser storage is available.

---

## Browser request flow

The frontend communicates with:

```text
POST /api/v1
```

Architecture:

```text
Browser UI
    │
    ▼
HTTP POST /api/v1
    │
    ▼
GUI Server
    │
    ▼
execute()
    │
    ▼
@zim/core
```

The GUI therefore exercises the same versioned API that external software can use.

---

## GUI request limits

The server limits request bodies to:

```text
64 KiB
```

The browser also rejects expressions longer than:

```text
4096 characters
```

before sending them.

---

## Security headers

The local server applies headers including:

```text
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: no-referrer
Content-Security-Policy
```

The Content Security Policy restricts page resources to the local application.

---

# Supported Mathematics

Zim currently supports several symbolic equation classes.

## Linear equations

```text
2*x + 4 = 10
```

Result:

```text
x = 3
```

---

## Quadratic equations

```text
x^2 = 4
```

Result:

```text
x = -2, 2
```

Complex-domain roots are supported for selected quadratic cases.

---

## Higher-degree polynomial equations

Supported forms include:

- exact rational roots,
- reducible polynomials,
- binomial equations,
- power-composition forms,
- recursive reduction through synthetic division.

The polynomial solver uses exact arithmetic when searching for rational roots.

---

## Rational equations

Variable denominators are handled by:

1. converting each side into rational-polynomial form,
2. cross multiplying,
3. solving the resulting polynomial,
4. excluding roots that invalidate original denominators.

---

## Transcendental equations

Selected symbolic patterns include:

- exponentials,
- natural logarithms,
- logarithmic combinations,
- square-root equations,
- selected trigonometric identities,
- Lambert W forms.

Transcendental solving is intentionally pattern-based.

---

## Linear systems

Zim solves simultaneous linear equations using exact Gaussian elimination.

Possible outcomes:

```text
unique
infinite
no-solution
unsupported
```

---

# JSON API v1

The stable protocol version is:

```text
1.0
```

Supported operations:

```text
parse
simplify
solve
solve-system
format
latex
```

The machine-readable schema is available at:

[`packages/core/schema/api-v1.schema.json`](https://github.com/hamzavaid/Zim-Computer-Algebraic-System/blob/main/packages/core/schema/api-v1.schema.json)

---

## Parse request

```json
{
  "version": "1.0",
  "operation": "parse",
  "expression": "x^2 + 1"
}
```

A successful response includes:

- serialized AST,
- formatted text,
- LaTeX.

---

## Simplify request

```json
{
  "version": "1.0",
  "operation": "simplify",
  "expression": "1/3 + 1/6",
  "includeSteps": true
}
```

The result may contain:

```text
ast
text
latex
steps
```

---

## Solve request

```json
{
  "version": "1.0",
  "operation": "solve",
  "expression": "x^2 = 4",
  "variable": "x",
  "domain": "real",
  "includeSteps": true
}
```

---

## System request

```json
{
  "version": "1.0",
  "operation": "solve-system",
  "expressions": [
    "x + y = 5",
    "x - y = 1"
  ],
  "variables": [
    "x",
    "y"
  ]
}
```

---

## Error response

```json
{
  "version": "1.0",
  "status": "error",
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message"
  }
}
```

Parser errors may include:

```json
{
  "start": 4,
  "end": 5
}
```

These offsets can be used by an editor or GUI to highlight invalid source text.

---

## JSON-safe exact numbers

Internal exact values may contain JavaScript `bigint` values.

Because native JSON cannot serialize `bigint`, Zim converts these values to decimal strings in API responses.

This preserves exactness while keeping the wire format JSON-compatible.

---

# Expression Syntax

Supported examples:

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

## Operators

Supported binary operators:

```text
+
-
*
/
%
^
```

Supported unary operators:

```text
+
-
```

Power is right-associative.

---

## Functions

Function-call syntax:

```text
name(argument)
```

or:

```text
name(arg1, arg2)
```

Examples:

```text
sqrt(x)
ln(x)
exp(x)
f(x, y)
```

---

## Absolute value

```text
|x|
```

is parsed as an absolute-value function expression.

---

## Equations

Supported equation relation:

```text
=
```

Other relation symbols may be tokenized for diagnostics but are not currently accepted as supported equations.

---

## Implicit multiplication

Implicit multiplication is currently unsupported.

Do not use:

```text
2x
```

Use:

```text
2 * x
```

---

# Error Handling

Zim distinguishes between:

- syntax/input errors,
- unsupported operations,
- mathematically valid no-solution cases,
- identities,
- internal failures.

This distinction is useful for software integrations.

For example:

```text
unsupported
```

means:

> the input is valid, but the current solver does not implement that mathematical form.

It does not mean:

```text
no solution
```

---

## Structured errors

Core API errors use `ZimError`.

The serialized protocol exposes:

```text
code
message
start
end
```

where available.

This makes it possible to build editor-style diagnostics around Zim.

---

# Architecture

Repository layout:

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

---

## `packages/core`

Contains the symbolic engine.

Major areas:

```text
algebra/
api/
ast/
errors/
format/
lexer/
normalize/
parser/
serialization/
simplify/
solve/
visitors/
```

---

## `packages/cli`

Contains:

- argument parsing,
- terminal output,
- REPL support,
- CLI-specific exit behavior.

It consumes `@zim/core` instead of duplicating solver logic.

---

## `packages/gui`

Contains:

- local HTTP server,
- browser application,
- direct/protocol clients,
- static assets,
- GUI tests.

The browser communicates through API v1.

---

# Parser and AST

Zim uses a custom lexer and parser.

Core AST node types include:

```text
Constant
Rational
Variable
UnaryExpression
BinaryExpression
FunctionExpression
Equation
```

Example:

```text
x + 2 = 5
```

becomes conceptually:

```text
Equation
├── BinaryExpression(+)
│   ├── Variable(x)
│   └── Constant(2)
└── Constant(5)
```

This structured representation allows simplification, solving, serialization, formatting, and evaluation to operate without reparsing raw strings.

---

# Exact Arithmetic

Exact numbers are represented with `bigint`.

Examples:

```ts
{
  kind: "constant",
  value: 5n
}
```

and:

```ts
{
  kind: "rational",
  numerator: 1n,
  denominator: 3n
}
```

Finite decimals are converted exactly.

For example:

```text
0.5
```

can become:

```text
1/2
```

rather than an approximate floating-point value.

Exact arithmetic is used in:

- simplification,
- polynomial coefficients,
- rational-root testing,
- linear solving,
- quadratic solving,
- rational equations,
- Gaussian elimination.

---

# Simplification Engine

The simplifier is an ordered rewrite system.

Default rule families currently include:

```text
constant folding
identity rules
sign rules
power rules
safe cancellation
like-term rules
```

The engine:

1. simplifies child expressions,
2. normalizes the result,
3. applies rewrite rules,
4. repeats until no rule changes the expression.

An iteration limit prevents rewrite loops from running indefinitely.

---

# Solver Architecture

Equation solving is dispatched by expression structure.

```text
Equation
   │
   ├── Transcendental structure?
   │       └── Transcendental Solver
   │
   ├── Variable denominator?
   │       └── Rational Equation Solver
   │
   └── Polynomial conversion
           │
           ├── Degree 0-1 → Linear
           ├── Degree 2   → Quadratic
           └── Degree > 2 → Polynomial
```

The solver architecture separates mathematical domains rather than placing every equation into one generic solving function.

---

## Polynomial solving

The polynomial solver can use:

- exact root candidates,
- rational-root testing,
- synthetic division,
- binomial recognition,
- power-composition recognition,
- recursive reduction,
- quadratic fallback.

Unsupported irreducible factors produce an explicit unsupported result.

---

## Rational equations

The rational solver converts supported expressions into:

```text
numerator polynomial
--------------------
denominator polynomial
```

It then cross-multiplies and solves the polynomial equation.

Solutions invalidated by original denominators are removed.

---

## Transcendental solving

The transcendental solver recognizes selected structures such as:

```text
a^f(x) = b
exp(f(x)) = b
ln(f(x)) = b
sqrt(f(x)) = b
x * exp(x) = a
```

and selected trigonometric patterns.

It does not currently implement a fully general symbolic isolation engine.

---

# Testing and Regression Datasets

Zim includes unit tests, regression tests, structural tests, and dataset-driven tests.

Core test areas include:

```text
lexer
parser
normalization
simplification
rewrite rules
polynomials
linear solver
quadratic solver
advanced solvers
rational visitors
public API
legacy parsing
future datasets
```

The CLI and GUI have independent tests.

---

## Regression datasets

[`datasets/regression`](https://github.com/hamzavaid/Zim-Computer-Algebraic-System/tree/main/datasets/regression)

contains cases used to protect existing behavior.

---

## Future capability datasets

[`datasets/future`](https://github.com/hamzavaid/Zim-Computer-Algebraic-System/tree/main/datasets/future)

contains:

- advanced equation families,
- unsupported-boundary cases,
- planned solver coverage,
- complex roots,
- higher-degree equations,
- linear systems,
- rational equations,
- transcendental equations.

---

# Development

## Requirements

```text
Node.js 20+
npm
```

Install dependencies:

```sh
npm install
```

---

## Build

```sh
npm run build
```

Individual packages:

```sh
npm run build:core
npm run build:cli
npm run build:gui
```

---

## Test

```sh
npm test
```

---

## Lint

```sh
npm run lint
```

---

## Formatting check

```sh
npm run format:check
```

---

## Full verification

```sh
npm run check
```

This runs:

```text
build
tests
lint
format check
```

---

## Clean generated output

```sh
npm run clean
```

Removes:

```text
packages/core/dist
packages/cli/dist
packages/gui/dist
```

---

## Continuous Integration

GitHub Actions runs the validation suite on:

```text
Node.js 20
Node.js 22
```

For pushes and pull requests:

```sh
npm ci
npm run check
```

---

# Current Limitations

Current explicit boundaries include:

- general irreducible cubic formulas,
- general irreducible quartic formulas,
- arbitrary numerical root approximation,
- nonlinear systems,
- arbitrary transcendental rearrangement,
- interval-valued solution sets,
- general symbolic inequalities,
- implicit multiplication.

Zim prefers returning:

```text
unsupported
```

instead of silently returning a potentially incorrect result.

---

# Legacy Implementation

The original JavaScript implementation is preserved under:

[`legacy/`](https://github.com/hamzavaid/Zim-Computer-Algebraic-System/tree/main/legacy)

It is retained for:

- historical comparison,
- regression testing,
- architecture comparison,
- preserving the project's development history.

Production Zim 2 code does not import the legacy implementation.

---

# Repository

https://github.com/hamzavaid/Zim-Computer-Algebraic-System
