The core fact for doing existential generalization is

    p x => exists p

Any boolean term can serve as the `p x` part.  In fact by choosing
different terms for the `x` we can deduce different existential statements.
And if the same subterm appears multiple times in the `p x` term,
we can deduce different existential statements by replacing different
sets of occurrences of the chosen terms in the `p x` part.

The `witnessExists` rule is convenient for many situations, but
here is a convenient way to build existential statements where the
quantified variable appears in multiple places.

First, add an assumption to your step, of the form `<var> = <term>`,
where the `<var>` will become the bound variable of the new quantifier.
Choose a name that does not appear anywhere in your step.
Then in the `p x` term replace some number of occurrences of `<term>`
with `<var>` using the replacement rule.

Finally add the existential quantifier.  After this, the `<var>` will
not appear free outside your new assumption and you can remove
the assumption. or hopefully Prooftoys will remove it for you.
