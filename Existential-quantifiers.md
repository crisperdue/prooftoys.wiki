# Existential generalization

The core fact for doing existential generalization is

    p x => exists p

Any boolean term can serve as the `p x` part.  In fact by choosing
different terms for the `x` we can deduce different existential statements.
And if the same subterm appears multiple times in the `p x` term,
we can deduce different existential statements by replacing different
sets of occurrences of the chosen terms in the `p x` part.

To do this, select the term you would like to use as a witness for
an existence statement.  It should be in the conclusion/main part of the step).
In the menu choose the item for "existence by witness".
This tactic chooses one way to use your term as a witness.

Sometimes there can be numerous ways to use a term as a witness.  Consider for
example the fact that `1 * 1 = 1`.  Here, `1` can witness five different
existential statements:

```
exists {x. x * x = x}
exists {x. 1 * x = x}
exists {x. 1 * 1 = x}
exists {x. x * 1 = x}
exists {x. x * 1 = 1}
```

If this tactic does not do what you need, you can
look in the "Other" menu for "extract lambda function", which lets you control
the details.

# Reasoning under existential quantifiers



