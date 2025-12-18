# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is **Hindsight**, a programming language specification written as a book. There is no implementation code—this is purely documentation defining a fictional language designed with 50 years of hindsight on language design mistakes.

**Key principle:** The book comes before the language. Implementation matches book, or implementation is wrong.

**Target domain:** Enterprise web development (not systems programming, games, or scientific computing).

## No Build System

This is a documentation-only repository. There are no build commands, tests, or code to compile.

## Document Structure

- **00-preface.md** - Project philosophy and how to read the book
- **01-02** - Philosophy and principles (Zen, design philosophy)
- **03-08** - Language fundamentals (variables, types, operators, control flow, functions, pattern matching)
- **09-14** - System design (errors, boundaries, async, configuration, debt, optimization)
- **15-16** - Toolchain and ecosystem
- **appendix-a through e** - Grammar reference, decision log, historical context, FAQ, language comparisons
- **obsolete/** - Superseded spec documents (do not edit)

Some chapters have `-revised` variants (e.g., `05-operators-revised.md`, `07-functions-revised.md`) which are the current versions.

## Language Design Decisions

When editing specification content, maintain consistency with these decided principles:

**Core language characteristics:**
- Immutable by default (`let x = 5;` immutable, `let mut x = 5;` mutable)
- No null—use `T | None` or `T?` sugar with exhaustive matching
- No exceptions—errors are values in union return types; panics are unrecoverable faults
- No if/else—use `match`, `when`, or ternary expressions
- No inheritance—use composition via types
- Pipe operator `|>` for function composition instead of UFCS/extension methods
- Safe arithmetic by default (`a + b` returns `T | OverflowError`)

**Reserved keywords (17):** let, mut, fn, match, for, in, return, break, continue, give, when, where, named, type, as, true, false, None

**Intentionally NOT keywords:** if, else, while, try, catch, throw, null, alias

## Editing Guidelines

- Record significant design decisions in `appendix-b-decisions.md` with date and rationale
- Maintain assertive tone in chapters (say "Hindsight does X" not "might do X")
- When adding examples, ensure they follow established syntax conventions
- Cross-reference related chapters where concepts overlap
