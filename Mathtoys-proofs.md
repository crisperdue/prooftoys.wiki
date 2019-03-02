# About Mathtoys proofs

The logic underlying proofs in Mathtoys has a very small number
of primitive concepts, with one simple rule of inference,
substitution embodied in an axiom schema, and three more
axioms.

Proofs that you will work with in Mathtoys also use a small number
of different concepts and operations, but usually you will work
with operations that are at a somewhat higher level.  The higher-level
deduction steps you use in a proof actually do their work using
the low-level primitives, so the correctness of proofs in Mathtoys
only relies on the implementation of the base-level primitives.

Most proof steps are of one of the following kinds, or combinations
of a handful of these.  They are: proving a tautology; substitution;
and rewriting (which is pattern matching followed by substitution).

This uses some of the logical notation of Mathtoys.  If the notation
is unclear, consider reading some of the documentation on the
logical language.

Proof steps also often use the fact (a tautology) that any statement `A` in the logic
is equivalent to <code>A ≡ T</code>.  So if a proved statement `A` occurs within
another proved statement, the occurrence can be replaced with T.  

So if we have both:

> (1) A<br>
> (2) A ⇒ B

We can replace the `A` in (2) with T, giving:

> ⊢ T ⇒ B

equivalent to just:

> ⊢ B

Or if

> A ⇒ B<br>
> B ⇒ C

we can proceed as follows:

| Step | Explanation
| --- | ---
| A ⇒ (B ≡ T) | _tautology_
| A ⇒ (T ⇒ C) | _replace B with T assuming A_
| A ⇒ C       | _simplify using tautology_

