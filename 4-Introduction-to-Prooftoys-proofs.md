# About Prooftoys proofs

The logic underlying proofs in Mathtoys and Prooftoys is Professor
Peter B. Andrews' Q<sub>0</sub>.  It has a very small number
of primitive concepts, with one simple rule of inference,
substitution embodied in an axiom schema, and three more
axioms.  This is a very simple system, but the fundamental deductive steps
are small, so almost any proof needs many of these small steps.

Proofs that you will actually work with in Mathtoys also use a small number
of different concepts and operations, but usually you will work
with operations that are at a higher level.  The higher-level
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

## Inference by "replacement"

Mathtoys uses two forms of replacement: the primitive replacement rule
of Q<sub>0</sub> (Rule R), and replacement under assumption(s), a derived rule
of inference also described in the exposition of the Q<sub>0</sub> logic
in Professor Andrews' text (Rule R').

Rule R allows an arbitrary term appearing anywhere in a proof step to
be replaced by another term proven to be always equal to it.  Equality
applies to individuals, functions, predicates, et cetera, and also to
boolean values.  So logical equivalence is a form of equality.

Schematically, we can write the equality needed for use of Rule R as

> A = B   (or A ≡ B)

An occurrence of A in a proof step can be replaced by B anywhere.

With Rule R', the equality applies under assumptions, and the needed
fact or proof step has the schematic form:

> A ⇒ (B = C) (or as before, A ⇒ (B ≡ C)

Application of Rule R' to a sentence S results in a sentence of the form:

> A ⇒ S'

where S' is like S, but with an occurrence of A replaced by B.  (Use of
Rule R' is also restricted to ensure that occurrences of the same variable
in the input equation continue to refer to the same variable in the result.)

## Sample proofs

In this section are demonstrations of reasoning in the traditional form of
Modus Ponens, and Modus Ponens under assumptions.  This should help you see
how inference by replacement enables other traditional rules of inference

Here we use some of the logical notation of Mathtoys.  If the notation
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

**Substitution for free variable(s)**
> _From:_ any proof step with one or more free variables\
> _To:_ a similar proof step with arbitrary terms substituted for
>    each variable. 

**Universal instantiation**
> _From:_ forall {x. \<body>}
> _To:_ \<body> with a term of your choice substituted for `x`.

**Beta reduction (substitution into a function body)**
> _From:_ {x. \<body>} \<term>\
> _To:_ the body, with \<term> substituted for `x` throughout

This can be done anywhere in any formula.

**Note on substitution in Prooftoys.** 

**Universal quantifier elimination**
> _From:_ forall {x. A}<br>
> _To:_ A

**Binding an equation**
> _From:_ X = Y<br>
> _To:_ {x. X} = {x. Y}

**Unbinding an equation**
> _From:_ P = {x. A}<br>
> _To:_ P x = A

This is useful for converting a definition from the basic
form to the usual form seen in first-order logics.

**Universal quantifier introduction**
> _From:_ A\
> _To:_ forall {x. A}

For these and more examples "live", see
<http://prooftoys.org/introduction.html>.

For a list of many logic theorems currently available
in Prooftoys see the 
[list of logical axioms and theorems](Logical-axioms-and-theorems).
