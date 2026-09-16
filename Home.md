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