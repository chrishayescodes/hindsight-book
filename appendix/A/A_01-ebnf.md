# Appendix A: Grammar Reference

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

[← Introduction](A_00-intro.md) | [Next: Precedence & Misc →](A_02-precedence-misc.md)
