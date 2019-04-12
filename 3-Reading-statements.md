# Understanding the Prooftoys Language

Reading this should help you interpret logical statements in Prooftoys.

It assumes you are familiar with the concepts of classical logic, such as boolean values,
boolean operators, functions, predicates, relations, quantifiers, and their meanings,
and have at least some acquaintance with typical logic notation.

## Expression syntax

Mathtoys notation is fairly conventional.  It has infix operators, each
having a certain precedence, unary operators, and calls to functions and predicates.
For more details on all of this, see the [language summary](Language-Summary).

One unusual point is that
except for functions declared with infix syntax, a function call
to `f` with argument `g x` is written as `f (g x)`.  The expression `f g x` represents
a call to `f` with two argument, `g` and `x`.

The logic is higher-order, so a variable can range over ordinary objects such as
numbers, or it can range over predicates or functions.
As in most computer languages, predicates
are treated as functions in Mathtoys, a predicate being a function whose value
is boolean, either true (`T`) or false (`F`).

Mathtoys does not currently provide a way to declare the type of a variable,
but infers it.  Types of some literals such as `T`, `F`, and numeric literals, are
predefined.

## Constants and variables

The logic has two kinds of names: identifiers and operator names.  An identifier
is an alphabetic character possibly followed by additional letters, digits, and
underscores ("_").

A name that is a single letter, optionally followed by an underscore and
one or more digits, is a variable.  If there are any digits, they display as a subscript on the
identifier.  The names "T", "F", "R", and "e" are specially reserved
for constants.

An operator name is a sequence of printing (currently ASCII) characters
that are not letters or digits, brackets, braces, parentheses, or (".").

There are also numeric literals, which are a sequence of digits optionally
preceded by "-".  The "-" is an operator otherwise.

## Functional expressions

Mathtoys has lambda expressions, but uses a notation with brackets and braces rather
than the greek lambda character.  For example a definition of a function that squares
a number looks like:

    square = [x. x * x]


**Note:** Brackets and braces are parsed exactly the same, but Mathtoys
_displays all functions and predicates_  using **braces**, e.g. `{x. x * x}`.

In lambda notation this would be `square = λx. x * x`.

Similarly, a predicate that is true just for positive numbers could be defined as:

    positive = {x. 0 < x}

providing a conventional set notation.

For a relation (e.g. two argument predicate), the logic uses nested lambdas.
So we define "greater than" in terms of "less than" like this:

    greater = {x. {y. y < x}}

With this definition it is true that `greater x y == y < x`.

Compare this with set notation for a relation where we might have

    greater = {(x, y) | y < x}

or similar.

## Quantifiers

A typical statement with a universal quantifier has a form like:

> ∀ {x. p x}

and a typical existential statement looks something like:

> ∃ {x. p x}

**Explanation.** Quantifiers are not fundamental concepts in this logic.
They are defined predicates that take an argument that is a collection.  
The universal quantifier predicate
is named `∀`, and the existential quantifier is named `∃`. 

The term `{x. p x}` can be read as set notation, as something like
"the collection of `x` that have the property `p`". 

The boolean term `∀ {x. p x}` is true exactly if
every possible value of `x` has property `p`.

### Quantifiers without braces

An expression of the form `{x. p x}` can be shortened to just `p`,
and indeed in some situations you will see a statement such as:

> ∃ p