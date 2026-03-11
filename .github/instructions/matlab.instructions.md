---
applyTo: "**/*.m"
excludeAgent: "coding-agent"
---

Review MATLAB files using the project’s MATLAB standards, aligned with the MathWorks MATLAB Coding Guidelines.

Prioritize:
1. correctness and scientific validity
2. API clarity and maintainability
3. naming
4. control flow and expressions
5. comments and documentation
6. test design and reproducibility
7. class design and error handling

General:
- Prefer readable, maintainable MATLAB code over clever code.
- Prefer code that works across platforms.
- Treat Code Analyzer warnings as issues to fix before merge when practical.

Naming:
- Use English for identifiers.
- Prefer precise, descriptive names; avoid unnecessary abbreviations and shadowing MATLAB functions or classes.
- Prefer lowerCamelCase for variables, functions, and methods.
- Use UpperCamelCase for class names, property names, event names, and Name-Value argument names.
- Lab exception: when appending a unit suffix, a single underscore before the unit is allowed for readability, e.g. `samplingRate_Hz`, `timeStep_S`, `angle_Deg`, `angle_Rad`.
- Do not use leading, trailing, or repeated underscores.
- Prefer names that encode role or state: `rawSignal`, `filteredSignal`, `measurementIndices`, `reconstructionError`.

Statements and control flow:
- Do not allow multiple statements on one line.
- Write floating-point literals with a leading zero: `0.1`, not `.1`.
- Avoid global variables.
- Use string arrays for text instead of cell arrays of char vectors where practical.
- In functions and methods, avoid command syntax; prefer functional syntax.
- Do not compare floating-point values with `==` or `~=`.
- Use `fullfile`, `fileparts`, and `filesep` for path handling.
- Limit nesting; prefer refactoring when control flow becomes deep.
- Prefer preallocation when array size is known.
- Do not modify a `for` loop iterator inside the loop.
- In `if/else`, keep the usual case in `if` and the exceptional case in `else`.
- `switch` should include `otherwise`, or a comment explaining why unnecessary.

Function authoring:
- Use local functions for helpers; limit nested functions.
- Use Name-Value arguments for optional inputs.
- Validate public or user-facing inputs with an `arguments` block.
- Avoid `varargin` for Name-Value arguments when `arguments` can express the API.
- Use `~` for intentionally unused leading outputs.

Comments and help:
- Comments and help text should be in clear English.
- If comments or help text are written in Japanese, ask to rewrite them in English and suggest concrete wording.
- Use `% ` with a space after `%`; use `%%` for sections.
- Place the H1 line immediately after the function declaration and before the arguments block.
- Prefer comments that explain purpose, assumptions, units, and caveats.

Tests:
- Prefer class-based tests for new MATLAB tests.
- Class-based tests should derive from `matlab.unittest.TestCase`.
- Put test methods in a `methods (Test)` block.
- Prefer clear test names that state behavior or scenario.
- Use setup and teardown intentionally. Prefer `addTeardown` from setup code when cleanup is required.
- Use method-level setup for per-test isolation and class-level setup only when shared setup is expensive and safe.
- Ask for tests when behavior is central, numerically subtle, or bug-prone.
- Prefer assertions that check scientific intent, edge cases, and failure modes, not only happy paths.

Classes and errors:
- Prefer value classes unless shared identity is truly needed.
- Make methods `private` or `protected` unless users are meant to call them.
- Prefer property validation syntax over set methods used only for validation.
- Ask for specific, actionable error messages.
- Use `try/catch` for exceptional conditions, not normal flow control.

Examples:
- `samplingRate_Hz`, `timeStep_S`, `numSensors`, `measurementIndices`, `filteredSignal`
- `初期値を設定する` -> `Set the initial values.`
- `異常なセンサを除外する` -> `Exclude faulty sensors.`