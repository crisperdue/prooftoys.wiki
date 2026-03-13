# Questions and answers about logic and Prooftoys in particular

## How could I prove `∀ {a. R a => add2 (a + 1) = a + 3}`, given that `add2 = {a. a + 2}`?

**A:** Great question.  Answer in two parts:

1. It is usually easier to prove a "forall" formula by proving it first without the quantifier, then wrapping it in the quantifier.  The wrapping is known as "universal generalization".  (Sorry about the jargon.)

    In the proof builder, select the whole step, then in the "Basic" menu ask for

    ```[A] to [∀{v. A}]```

2. Proving `R a => add (a + 1) = a + 3 given that `add2 = {a. a + 2}`

    The first two steps don't transform anything, so don't select anything!

    In the "More" menu choose "define a name".

    In the text box enter: `add2 = {a. a + 2}`.  Or equally well you could enter `add2 a = a + 2`.

    In the Basic menu choose "consider (A = A)".

    In the text box enter `add2 (a + 1)`.

    Now select (the right-hand) `add2 (a + 1)` in the last step,
    then:

    In the Basic menu choose to use "definition of add2".  This will yield `a + 1 + 2`, and the proof builder will automatically simplify to `a + 3`.

    The assumption `R a` gets added any time the reasoning relies on some property of real numbers.  It comes for free, and you don't have a choice.  The resulting proof looks like this:

<img width="332" height="300" alt="Screenshot 2026-02-22 at 16 53 07" src="https://github.com/user-attachments/assets/cdda5496-de64-4446-a9bc-8a507751ffee" />

## How can I structure a mathematical proof by cases in Prooftoys?

*Context:* For instance, it is true that `R x & R y & (x = 0 | y = 0) => x * y = 0`. How do we prove some conclusion `C` for both cases and merge them back to conclude the proof?

**A:** The core idea is to use the propositional fact that `(A => C) & (B => C) => A | B => C`.

The standard approach is to prove `A => C` and prove `B => C`, then use the "and" rule,
which takes both of these proved statements as inputs and yields `(A => C) & (B => C)`.
We then apply _modus ponens_ (or something like it) to this to get `A | B => C`.
Very commonly we know that `A | B` is true, so we can rewrite `A | B => C` to
`T => C`, which simplifies to just `C`.

You can see here that `A` and `B` look more like `R x & R y & ... A` and
`R x & R y & ... B`.  Prooftoys offers a procedure that splits out assumptions
like `R x` and `R y` from other assumptions so you don't have to deal with
all of the details.

## How about the full zero-product property, that  `R x & R y => (x * y = 0 == (x = 0 | y = 0))`?

This one builds on the previous example.

It can be neatly attacked by proving that `R x & R y & x != 0 & y != 0 => x * y != 0`,
converting that to the equivalent `R x & R y => (x != 0 & y != 0 => x * y != 0)`,
rearranging this with some famous propositional facts (contraposition and de Morgan's laws),
and finally combining it with the result that proves the conditional in the other direction.

Indeed Prooftoys has a proof of this fact internally, and you can access it through
the "fact lookup" menu item.  (You can skip entering the `R x` and `R y` and just type `x * y = 0 == (x = 0 | y = 0)`.)
Unfortunately, the current internal proof is not so well organized.

## How do I formally prove that two functions (or sets) are strictly equal (Function Extensionality)?

*Context:* Suppose I define two functions: `double = {x. x + x}` and `timesTwo = {x. 2 * x}`. Since I can easily prove `x + x = 2 * x` algebraically, how do I "lift" that proof to conclude the absolute equality of the functions themselves: `double = timesTwo`?

**A:** I'm so glad you asked. 😉

In Prooftoys the key to this is the fact that:

```f = g == ∀{x. f x = g x}```

It is one of the 5 axioms of Peter Andrews' system Q0, on which Prooftoys is based.
This is the Q0 Axiom of Extensionality.

## How do I rewrite or substitute an expression that is "trapped" inside a bound variable (like an `exists` or `forall`)?

**A:** You can't substitute for `x` if `x` is the bound variable, but in many cases `x` can be in the result
of the substitution.  Many quantifier laws look like ` ... ∀{x. p x} ... `, and it is fine to substitute for `p`.
You can substitute something like `{x. ... }` for `p` and apply the function to `x`, giving a result with `x`
in it.

## How to reason under existential quantifiers?

Suppose I have a working assumption like `exists {k. NN k & n = 2 * k + 1}`. I also independently proved the algebraic fact that `R k => 2 * k + 1 = (k + 1)^2 - k^2`. What is the most elegant "Prooftoys way" to substitute that algebraic identity inside the existential quantifier to get `exists {k. NN k & n = (k + 1)^2 - k^2}`?

**A:** It looks like the logic supports this well, but the current user interface is useless to anyone but myself.
To Be Determined.

## Can I embed Latex in this wiki page?

**A:** Yes, e.g.

> $a^2 + b^2 = c^2$
