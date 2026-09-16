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