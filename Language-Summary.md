
# The Prooftoys Language

The language is a computer-oriented notation for mathematical formulas. It allows variables for functions and predicates as well as individual values, so it is "higher-order". And it has notation for anonymous functions, see below.

Except when using notation for hypotheses, the language is entirely based on expressions.  The parser and printer both support infix notation and precedence.  Internally though all functions take exactly one argument, so in an expression such as "{{{x = y}}}", the "{{{x =}}}" part represents a function that returns T exactly when given an argument that is equal to x.  In other words, functions are
"[http://en.wikipedia.org/wiki/Currying curried]".

## Special characters

The characters ", ', (, ), [, ], {, }, \, #, backquote (`), colon (:), and dot (.) are special 
and never part of any variable, constant, or operator name.

## Variables and constants

A single lower-case letter optionally followed by any number of underscores or digits is a variable. Alternatively any identifier beginning with an underscore ("{{{_}}}") is also a variable. Only variables can be names of formal parameters of functions.  This includes the ability to be quantified as with 
"forall" (∀) or "exists" (∃).

An underscore or letter optionally followed by any number of letters, digits, and underscores
is a regular name.

For example {{{"a", "b", "x", "P", "PI", "y0",  "sin", "_sin, and "_log10"}}} are names.

Sequences of characters that are not whitespace, not the quote character ("), and not letters,
digits, or underscores, are operator names.

Only regular names can appear bound (by a quantifier or as the bound variable in a functional
expression.

Any identifier that is not a variable name is a symbolic constant. Also, any sequence of graphic characters other than alphabetics, numerics, underscores, dollar signs, parentheses, braces, brackets,
single- and double-quotation marks, backquotes, colons, semicolons, commas and dots is a constant name.

For example, {{{"R",  "pi", "sin", "log10", ">=", and "-->", and "X"}}} are constant names.

Only named constants can have definitions.

*Numeric literals.* Prooftoys treats the usual numeric literals as representing real numbers.  Currently
only integer literals are supported.  An expression such as `-2` is always an integer literal, so when subtracting be sure to leave a space between the `-` and a following literal number.

*Other literals.* The language has string literals beginning and ending with the quote character
("). Within a string literal, occurrences of backslash (\) followed by any other character are part
of the string literal.  So `"\""` is a string literal.

Literals of course have predefined values and cannot be defined by users.

## Operators

Names of the boolean operators favor programming language practice over mathematical logic, with &and | for _and_ and _or_.  The infix operators in order of increasing precedence are:

|| *Symbol* || *Display* || *Typical usage* ||
|| `==` || ⇔ || Logical equivalence.  Note: currently same as = but lower precedence ||
|| `==>` || ⇒ || implication ||
|| `=, !=` || =, ≠ || equality and its negation ||
|| `|` || `|` || or ||
|| `&` || & || and ||
|| `<, <=, >, >=` || <, ≤, >, ≥ || inequality operators ||
|| `+, -` || +, - || add and subtract ||
|| `*, /` || ⋅, / || multiply and divide ||

Negation and reciprocal are represented by `neg` and `recip`. The predicate `R` is true
for just the real numbers.

Named functions (beginning with a letter or underscore) have higher predence than any of these, so for example
{{{
f x * g x
}}}
is the same as 
{{{
(f x) * (g x)
}}}

Additional predefined names are:

{{{
forall (universal quantifier, displayed as ∀)
exists (existential quantifier, displayed as ∃)
not (boolean negation)
}}}

So we can write {{{(forall {x. x = x})}}} (displayed as 
<font face="STIXGeneral,Times">∀{_x_. _x_ = _x_}</font>) meaning that all things are equal to themselves.

Like most other higher-order logics, our system is built on lambda calculus, in other words anonymous functions with named variables.
These are enclosed in braces a bit as in 
[http://en.wikipedia.org/wiki/Ruby_(programming_language)#Blocks_and_iterators Ruby], or even Smalltalk function blocks,
like this: *`{x. x}`* for an identity function, with a dot (".") following the name of the one formal parameter.

## Notation for hypotheses

In our system, a line with hypotheses have the same meaning as a line without hypotheses.  The numbers to the left of the turnstile symbol (⊦) indicate the line number where a subexpression was introduced using the _assume_ pseudo-inference rule.  The referenced expressions are effectively joined with `&`, so in a proof fragment like this:

{{{
1. 1 ⊦ p T
2. 2 ⊦ p F
3. 1, 2 ⊦ ∀{x. p x}
}}}

line 3 has the same meaning as

{{{
p T & p F ⇒ ∀{x. p x}
}}}

The notation used (with hypotheses or without them) does affect the operation of some rules of inference such as _modus ponens_.  In general the rules of inference do not modify the hypotheses, but only carry them down from one step to the next, while transforming the main part of the proof line.