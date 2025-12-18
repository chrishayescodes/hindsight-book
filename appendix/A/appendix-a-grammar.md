# Appendix A: Grammar Reference

> *"A language that doesn't affect the way you think about programming is not worth knowing."*
> — Alan J. Perlis

---

## A.1 Reserved Keywords (17 total)

```
let    mut    fn     match  for    in     return break
continue give  when   where  named  type   as     true
false  None
```

### Intentionally NOT Keywords

These are rejected by the parser with helpful messages:

| Keyword | Message |
|---------|---------|
| `if` | Use `match` for branching, `when` for side effects, or `? :` for ternary |
| `else` | Not needed without `if` |
| `while` | Use `for` with ranges or iterators |
| `try` | No exceptions; use union types |
| `catch` | No exceptions; use `match` |
| `throw` | No exceptions; return error variant |
| `null` | Use `None` |
| `alias` | Use `named` for distinct types |

---

## A.2 Special Tokens

```
_      // Discard pattern
..     // Rest pattern / spread / exclusive range
..=    // Inclusive range
?.     // Safe access
??     // Nullish coalescing
|>     // Pipe operator
#      // Date/time literal prefix
```

---

## A.3 EBNF Grammar

### Declarations

```ebnf
program         = declaration*
declaration     = let_decl | fn_decl | type_decl

let_decl        = "let" ["mut"] pattern [":" type] "=" expression ";"
fn_decl         = "fn" ["(" receiver ")"] IDENTIFIER "(" params? ")" "->" type block
```

### Types

```ebnf
type            = IDENTIFIER ["<" type_list ">"] ["?"]
                | "(" type_list ")"
                | type "|" type
type_list       = type ("," type)*

type_decl       = "type" IDENTIFIER ["<" type_params ">"] "=" type_body [where_block]
                | "named" IDENTIFIER "=" type [where_clause]

type_body       = "{" field_list "}"
                | variant ("|" variant)*

where_clause    = "where" expression
where_block     = "where" ["(" params ")"] "{" expressions "}"
```

### Expressions

```ebnf
expression      = assignment
assignment      = pipe (("=" | "+=" | "-=") assignment)?
pipe            = null_coalesce ("|>" null_coalesce)*
null_coalesce   = logical_or ("??" null_coalesce)?
logical_or      = logical_and ("||" logical_and)*
logical_and     = comparison ("&&" comparison)*
comparison      = range (comp_op range)*
range           = additive ((".." | "..=") additive)?
additive        = multiplicative (("+"|"-"|"+!"|"-!") multiplicative)*
multiplicative  = unary (("*"|"/"|"%"|"*!"|"/!") unary)*
unary           = ("!" | "-") unary | postfix
postfix         = primary (("." | "?.") IDENTIFIER | "(" args ")" | "[" expression "]")*
primary         = literal | IDENTIFIER | "(" expression ")" | block
                | match_expr | ternary | spread_record
```

### Control Flow

```ebnf
match_expr      = "match" expression "{" match_arm* "}"
match_arm       = pattern ["where" expression] "=>" (expression | block) ","?
ternary         = expression "?" expression ":" expression
when_stmt       = "when" expression "{" when_arm* "}"
for_stmt        = "for" pattern "in" expression block
```

### Patterns

```ebnf
pattern         = "_"
                | IDENTIFIER [":" type]
                | literal
                | "(" pattern_list ")"
                | "{" field_patterns "}"
                | IDENTIFIER "{" field_patterns "}"

pattern_list    = pattern ("," pattern)* [".." | ("," "..")]
field_patterns  = field_pattern ("," field_pattern)* ["," ".."]
field_pattern   = IDENTIFIER [":" pattern]
```

### Literals

```ebnf
literal         = INTEGER | FLOAT | STRING 
                | "true" | "false" | "None"
                | DATE_LITERAL | TIME_LITERAL | DATETIME_LITERAL
                | REGEX_LITERAL

DATE_LITERAL    = "#" YEAR "-" MONTH "-" DAY
TIME_LITERAL    = "#" HOUR ":" MINUTE ":" SECOND ["." FRACTION]
DATETIME_LITERAL = "#" DATE "T" TIME [TIMEZONE]
TIMEZONE        = "Z" | ("+" | "-") HOUR ":" MINUTE

REGEX_LITERAL   = "/" REGEX_BODY "/" [REGEX_FLAGS]
```

### Spread

```ebnf
spread_record   = "{" ".." expression ("," field_init)* "}"
spread_list     = "[" (spread_elem | expression) ("," ...)* "]"
spread_elem     = ".." expression
```

---

## A.4 Operator Precedence

From highest to lowest:

| Precedence | Operators | Associativity |
|------------|-----------|---------------|
| 1 | `.` `?.` `()` `[]` | Left |
| 2 | `!` `-` (unary) | Right |
| 3 | `*` `/` `%` | Left |
| 4 | `+` `-` | Left |
| 5 | `..` `..=` | Left |
| 6 | `<` `>` `<=` `>=` | Left |
| 7 | `==` `!=` | Left |
| 8 | `&&` | Left |
| 9 | `\|\|` | Left |
| 10 | `??` | Right |
| 11 | `\|>` | Left |
| 12 | `=` `+=` etc. | Right |

---

## A.5 String Interpolation

```hindsight
let name = "Alice";
let greeting = "Hello, {name}!";  // "Hello, Alice!"

let x = 5;
let msg = "Value: {x * 2}";       // "Value: 10"
```

Expressions inside `{}` are evaluated and converted to strings.

---

## A.6 Comments

```hindsight
// Single line comment

/* 
   Multi-line
   comment
*/

/// Documentation comment (attaches to next item)
fn documented() -> () { }
```

---

[← Chapter 16: Packages](16-packages.md) | [Appendix B: Design Decisions →](appendix-b-decisions.md)
