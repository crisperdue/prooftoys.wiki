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
is equivalent to <code>A &equiv; T</code>.  So if a proved statement `A` occurs within
another proved statement, the occurrence can be replaced with T.  

So if we have both:

> (1) &#x22a2; A<br>
> (2) &#x22a2; A ⇒ B

We can replace the `A` in (2) with T, giving:

> ⊢ T ⇒ B

equivalent to just:

> ⊢ B

Or if

> ⊢ A ⇒ B<br>
> ⊢ B ⇒ C


we can use the fact that 
is proved and `B` occurs within another statement, then `B` can be replaced
with `T`, adding `A` to the assumptions of the target statement.

Going the other way, tautologies involving `T`, such as `A ≡ A ∧ T`,
and `(T => A) == A`, can enable us to introduce
occurrences of `T`, and those can be replaced with a proved statement
or the conclusion part of a proved statement.

