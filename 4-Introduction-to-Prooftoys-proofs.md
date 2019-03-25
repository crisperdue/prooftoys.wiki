# Introducing Prooftoys proofs

The logic underlying proofs in Mathtoys and Prooftoys has a very small number
of primitive concepts, with one simple rule of inference
and a bare handful of
axioms.  This is a very simple system, but the fundamental deductive steps
are small, so almost any proof needs many of these small steps.

Proofs that you will actually work with in Mathtoys also use a small number
of different concepts and operations, but they are at a higher level
so you can reason in bigger but still understandable steps.  The higher-level
deduction steps you use in a proof actually do their work using
the low-level primitives, so the correctness of proofs in Mathtoys
only depends on correct use of the basic primitives.

Most proof steps are of one of the following kinds, or combinations
of a handful of these.  They are: _proving a tautology_; _substitution_;
and _rewriting_ (which combines finding a substitution and then replacing
part of a statement with something equal to it).

When you understand how Mathtoys uses pattern matching to find and
apply substitutions, and follows them with replacement using equations,
you will understand perhaps 80% of Mathtoys inference steps.

## Inference by replacement and rewriting

Inference by replacement allows an arbitrary term appearing anywhere in a proof step to
be replaced by another term known to be equal to it.  Equality
applies to individuals, functions, predicates, et cetera, and also to
boolean values.  Logical equivalence ("≡") is equality of truth values.

In the simplest case, we have an equation that is known to be true that looks like

> A = B   (or A ≡ B)

An occurrence of A in any proof step can be replaced by B anywhere it occurs.

Alternatively we may have an equality that applies under assumptions, that
looks something like:

> A ⇒ (B = C) (or as before, A ⇒ (B ≡ C)

Using an equation like this on a sentence S results in a sentence of the form:

> A ⇒ S'

where S' is like S, but with an occurrence of A replaced by B.  (_In more
advanced cases where S contains "binders", there are some restrictions on
the use of replacement._)

### Rewriting

"Rewriting" is just a technical name for the kind of reasoning taught in
every high school algebra textbook.  Writing the commutative law of multiplication
as an equation `x * y = y * x`, and applying it to the term `x * 3` in
an equation such as `5 * x = 2 * x + x * 3`, a textbook gets `5 * x = 2 * x + 3 * x`.
This is exactly what rewriting does in Prooftoys.

The first part of the rewriting here is to make `x * y` in the statement
of the commutative law match the term `x * 3` in the example equation.
The `y` can match with `3`, so we _substitute_ `3` for `y` in
the commutative law, deducing that `x * 3 = 3 * x`.  Then we replace `x * 3`
in the example equation with `3 * x`, giving the textbook result.

In the actual Prooftoys system, axioms such as commutativity are expressed
as conditionals, e.g. `R x => x * y = y * x`, so the rewriting is conditional,
but the effect is essentially the same.

## Sample proofs

In this section are demonstrations of using the Prooftoys logic to accomplish
the same reasoning done by the traditional inference rules of Modus Ponens,
and Modus Ponens under assumptions, as you might see in a
textbook on logic.

Here we use some of the logical notation of Prooftoys.  If the notation
is unclear, consider reading some of the documentation on the
logical language.

Proof steps also often use the fact (a tautology) that any statement `A` in the logic
is equivalent to <code>A ≡ T</code>.  So if a proved statement `A` occurs within
another proved statement, the occurrence can be replaced with T.

### Modus Ponens

So if we have both:

> (1) A<br>
> (2) A ⇒ B

We can replace the `A` in (2) with T, giving:

> ⊢ T ⇒ B

equivalent to just:

> ⊢ B

### Modus Ponens under assumptions

Here we are given:

> (1) A ⇒ B<br>
> (2) B ⇒ C

and will prove that

> A ⇒ C

We can proceed as follows:

| Step | Replace | Using
| ---- | ------- | -----
| (3) A ⇒ (B ≡ T) | _all of step 1_ | (A ⇒ B) ≡ (A ⇒ (B ≡ T)) (_tautology_)
| (4) A ⇒ (T ⇒ C) | _B in step 2_ | _step 3_
| (5) A ⇒ C | T ⇒ C in step 4 | (T ⇒ C) ≡ C (_tautology_)

In step 3, `B` is equivalent to `T` conditionally ("_if A_"), so step 4 is
conditional on `A`.

## About the notation

Before learning about more handy rules of inference, let's clarify
a bit the notation being used here.

Capital letters A, B, and C here are schemas to be replaced
with terms with true/false values ("boolean" terms).  Letters
f, g, and h are for functions.  Letters p and q are for predicates,
which in the logic of Mathtoys / Prooftoys are simply functions
that return true/false values.  The letters x, y, and z are for terms that
represent simple values such as numbers that are not functions or predicates.

Predicates can be viewed as collections of values, and
our notation with braces ("`{x. \<whatever>}`") takes advantage of this.

This logic also supports concepts such as collections of functions,
functions that have functions as arguments and/or return values, and so on,
but that is a more advanced topic.

## More rules of inference

Here are some useful derived rules of inference.  They are all implemented
by repeated use of the fundamental rules of inference.

### Rules that do substitution

#### Substitution for free variable(s)
> _From:_ any proof step with one or more free variables\
> _To:_ a similar proof step with arbitrary terms substituted for
>    each variable. 

#### Universal instantiation
> _From:_ forall {x. \<body>}
> _To:_ \<body> with a term of your choice substituted for `x`.

#### Beta reduction (substitution into a function body)
> _From:_ {x. \<body>} \<term>\
> _To:_ the body, with \<term> substituted for `x` throughout

This can be done anywhere in any formula.

#### Note on substitution

In the simple cases, all forms of substitution above work in the
way you might expect from examples in any high school math
textbook.  There is a bit more to be said in cases where the
\<body> or other term undergoing substitution contains "bound" variables
of its own.

For details on this see [link TBD](http://prooftoys.org/TBD).

### Other rules

In these rules `B` is not a variable of the logic.  It is a pattern that matches any boolean term.
If it appears with a bound variable, e.g. `{x. B}`, the term can contain `x`.

#### Universal quantifier elimination
> _From:_ forall {x. B}<br>
> _To:_ B

(This results from recognizing that `B` inside a binder is the
same as `{x. B} x`, and applying modus ponens followed by a beta
reduction.)

#### Binding an equation
> _From:_ X = Y<br>
> _To:_ {x. X} = {x. Y}

(Consequence of `{x. X} = {x. X}`, then replacing the second `X` with
`Y`.)

#### Unbinding an equation
> _From:_ g = {x. G}<br>
> _To:_ g x = G

This is useful for converting a definition from the basic
form to the usual form seen in first-order logics.

#### Universal quantifier introduction
> _From:_ B\
> _To:_ forall {x. B}

(This is a one-step consequence of `forall {x. T}`.)

For these and more examples "live", see
<http://prooftoys.org/introduction.html>.

For a list of many logic theorems currently available
in Prooftoys see the 
[list of logical axioms and theorems](Logical-axioms-and-theorems).
