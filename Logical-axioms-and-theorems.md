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

