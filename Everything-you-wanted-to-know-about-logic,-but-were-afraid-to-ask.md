# Questions and answers about logic and Prooftoys in particular

**Q:** How could I prove `∀ {a. R a => add2 (a + 1) = a + 3}`, given that `add2 = {a. a + 2}`?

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

**Q:** Can I embed Latex in this wiki page?

**A:** Yes, e.g.

> $a^2 + b^2 = c^2$
