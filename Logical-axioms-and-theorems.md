# Lists of axioms and theorems of the logic

Tautologies are not listed here.

## Axioms

In statements of theorems, we conventionally use letters f, g, and h
to represent functions that return values that are not boolean.
Letters p and q are used for predicates, in other words functions
with boolean values.

Axiom 2 and axiom 3 are also shown in forms typically written when
their functional parameters (f, g, h) are predicates, in other words
they have boolean values.

```
1) p T & p F == forall {a. p a}
2) x = y => h x = h y
2) x = y => (p x == p y)
3) (f = g) == forall {x. f x = g x}
3) (p = q) == forall {x. p x == q x}
5) the1 {x. x = y} = y
```

Axiom 4 says that if R and S are terms, `{x. R} S` is equal to
the result of properly substituting `S` for `x` in `R`.  Proper substitution
only replaces occurrences of `x` that are free in `R` (though of course
not free in `{x. R}`).  Furthermore, if R binds `x`, proper substitution
renames the occurrences of `x` bound in `R` as needed to keep distinct
variables distinct.

This process of converting `{x. R} S` to an equivalent term via proper
substitution is known as "beta conversion".

Also expect an axiom of infinity, such as one that states that the collection
of all individuals can be placed in 1 to 1 correspondence with a subset
of itself.

## Definitions

Definitions including all of those used in the theorems list below.
Some additional definitions are used internally or in theorems
about real numbers.

All of these definitions have the form `<name> = <expression>` and meet the
additional requirements for being safe definitions that cannot introduce
contradictions into the logic.

Definitions of the form `<name> = {x. <etc>}` or `<name> = {x. {y. <etc>}}`
immediately imply statements of the form `<name> x = <etc>` or 
`<name> x y = <etc>`.  For example we can immediately deduce from the
definition of `!=` that `x != y == not (x = y)`, as the definition would
be in first-order logic.

```
forall = {p. p = {x. T}}
(!=) = {x. {y. not (x = y)}}
exists = {p. p != {x. F}}
exists1 = {p. exists {x. p = {y. y = x}}}
if = {p. {x. {y. the1 {z. p & z = x | not p & z = y}}}}
empty = {x. F}
none = the1 empty
ident = {x. x}
multi = {p. exists {x. exists {y. p x & p y & x != y}}}
```

## Theorems of the logic

For a "live" display of all of these theorems, see
<http://prooftoys.org/logic-facts.html>.  It shows each theorem rendered
by the system, and gives access to their proofs.

### Equality
```
(x = y) == (y = x)
x = y & y = z => x = z
{x. p x} = p
```
When the last of this group is used to rewrite a term, it is
often referred to as "eta conversion".

### Quantifier laws

The equivalences in this list can serve to simplify expressions with
quantifiers or to move quantifiers in or out.

In first-order logic forms such as `forall p` do not occur.  Where they
exist in the list below, you can read them as for example
`forall {x. p x}` using eta conversion.

In a form such as `forall {x. p x}`, `p x` can be replaced by any boolean
term using substitution for p, where p has the syntactic form
`{z. <etc>}`.  Beta conversion (see above) replaces (substitutes) the
name `x` for `z` throughout the body of the term used for `p`.

This is necessary because, given a form such as `forall {x. p}`, it is not possible to substitute
for `p` in a way that has the variable `x` in the result.  The reason is
that proper substitution automatically renames the `x` in `forall {x. p}`
to something else if `x` is free in the term that replaces `p`.  This
expresses the same idea as "not free" restrictions on certain terms with
quantifiers in first-order logics.

```
forall {x. T}
exists {x. T}
not (forall {x. F})
forall p => p x
p x => exists p
forall {x. p x => q x} => (forall p => forall q)
forall {x. p x => q x} => (exists p => exists q)
forall {x. forall {y. p x y}} == forall {y. forall {x. p x y}}
exists {x. exists {y. p x y}} == exists {y. exists {x. p x y}}
forall {x. p | q x} == (p | forall q)
exists {x. p & q x} == p & exists q
forall {x. p => q x} == (p => forall q)
forall {x. p} == p
exists {x. p} == p
forall {x. p x & q x} == forall p & forall q
exists {x. p x | q x} == exists p | exists q
forall p | forall q => forall {x. p x | q x}
exists {x. p x & q x} => exists p & exists q
forall {x. p x => q} == (exists p => q)
exists p == not (forall {x. not (p x)})
not (exists p) == forall {x. not (p x)}
exists {x. not (p x)} == not (forall p)
```

### Unique existence
```
exists1 p == exists {x. p = {y. y = x}}
exists1 p == exists {x. forall {y. p y == y = x}}
exists1 p == exists {y. p y & forall {z. p z => z = y}}
exists1 p => (p x == x = the1 p)
p x & forall {y. p y => y = x} => exists1 p
f x = the1 (Q x) & exists1 (Q x) => (Q x y == f x = y)
```