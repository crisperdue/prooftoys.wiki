# Prooftoys inferences

- Rewriting

  - Characteristic operation combining substitution and replacement
  - Enables any fact or proof step to work like an inference rule

- Tautologies and tautology instances

- Substitution and renaming
  - Explicit substitution
  - Function application
  - Quantifier instantiation

- Arranging and moving terms

- Combining steps

- Forward reasoning
  - Modus ponens and friends

- Simplification
  - Automatically applies selected rewrite rules

- Quantifier management
  - Introduction and elimination
  - Transformation by higher-order rewriting

- Assumption management
  - Organizing, e.g. adding, grouping, dropping when irrelevant
  - Tactical, e.g. prep for forward reasoning
  - Also automatic in the background

- Equation management
  - Rewriting with equality laws
  - Introducing and removing `T`
  - bindEqn
  - applyBoth, applyToBoth

- Functions / lambda / `{x. ... }`
  - Apply a function to argument(s), or
  - Convert a term to a function call (`{x. ... } <term>`)

- Algebra-specific reasoning
  - Isolating a variable
  - Grouping terms
  - Cancellation
  - Solving simultaneous equations
  - Converting to standard forms

- Specials
  - Look up fact
  - Define a name
  - Assert without proof

- Convenient combinations
  - Cases
  - Biconditionals, etc.
