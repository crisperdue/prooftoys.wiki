# Lists of axioms and theorems of the logic

Tautologies are not listed here.

## Axioms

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


```
(x = y) == (y = x)
x = y & y = z => x = z
{x. p x} = p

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

exists1 p == exists {x. p = {y. y = x}}
exists1 p == exists {x. forall {y. p y == y = x}}
exists1 p == exists {y. p y & forall {z. p z => z = y}}
exists1 p => (p x == x = the1 p)
p x & forall {y. p y => y = x} => exists1 p
f x = the1 (Q x) & exists1 (Q x) => (Q x y == f x = y)
```