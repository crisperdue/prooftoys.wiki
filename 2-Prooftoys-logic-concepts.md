# Prooftoys logic concepts

## Values and types

The fundamental types of things the logic works with are boolean values
(true and false written as `T` and `F`), and individuals,
which are everything else that is not a collection or function of some kind.
At this time the individuals you will usually see in Prooftoys are numbers.

All values in the logic are boolean values, individuals, or functions
of some kind.  The boolean operator "not", for example, is a function that maps from
a boolean value to a boolean value.  The boolean operator "and" maps
from a pair of boolean values to a boolean value.  The function that
maps a number x to `x * x` maps from individuals (specifically numbers) to
individuals.

In the Prooftoys logic
collections are functions whose values are boolean. There are functions
such as addition and multiplication whose inputs are individuals and whose
outputs are individuals. There can also be functions that have functions
as inputs and even functions or collections as outputs.

A collection of numbers is a function from individuals to booleans.  A
sequence of numbers is a function from numbers to integers
(individuals to individuals), and so on.

## Constants and variables

Variable names are a letter, optionally followed by an underscore and
one or more digits.  Any digits display as a subscript on the
identifier.  The names "T", "F", "R", and "e" are reserved
for constants.

Aside from the reserved special names, a constant is named by an
identifier, or by a sequence of printing (currently ASCII) characters
not including any alphanumerics, brackets, braces, parentheses, or
"-".  Identifiers begin with an alphabetic character which must be
followed by at least one alphanumeric.

## Expressions (terms)

Everything in Mathtoys is an individual, such as a number or a truth value,
or it is a function.  Functions with boolean values are usually known as
predicates and relations.

Mathtoys has variables of all types, including functions and
relations.  You do not write down the types, but Mathtoys assigns
types when it parses and analyzes expressions.

<div style="display: none>
## Reasoning

Substitution

Replacement

Reduction (advanced)

### Getting started with Prooftoys

#### Assuming a statement

#### Considering a term

#### Tautologies

### Rewriting

#### Rewriting using an equation

#### Rewriting without an equation

### Working with assumptions

### Higher-order matching

### Special cases

R5239 and R5239a

</div>