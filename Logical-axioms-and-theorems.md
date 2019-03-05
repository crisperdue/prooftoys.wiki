# Lists of axioms and theorems of the logic

Tautologies are not listed here.

## Axioms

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

## Theorems of the logic

```
forall {x. T}
exists {x. T}
not (forall {x. F})
forall p => p x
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
(x = y) == (y = x)
x = y & y = z => x = z
{x. p x} = p
exists1 p == exists {x. p = {y. y = x}}
exists1 p == exists {x. forall {y. p y == y = x}}
exists1 p == exists {y. p y & forall {z. p z => z = y}}
exists1 p => (p x == x = the1 p)
exists1 p => (p x == x = the p)
f x = the1 (Q x) & exists1 (Q x) => (Q x y == f x = y)
p x & forall {y. p y => y = x} => exists1 p
c => if c x y = x
not c => if c x y = y
exists1 p => the1 p = the p
```