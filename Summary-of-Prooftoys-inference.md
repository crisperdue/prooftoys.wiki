# Prooftoys inferences

- Rewriting

  With facts and steps

- Tautologies and tautology instances
- Substitution and renaming
  - Explicit substitution
  - Function application
  - Quantifier instantiation
- Algebra-specific reasoning
  - Operating on both sides of equations
  - Cancellation
  - Simultaneous equation solving
  - Basic algebra manipulations (normal forms, factors, denominators, ... )
- Joining steps
- Forward reasoning
- Arranging and moving terms
- Simplification
- Quantifier management
  - Introduction and elimination
  - Transformation by higher-order rewriting
- Assumption management
  - Background, e.g. closure properties
  - Organizing, e.g. adding, grouping, dropping when irrelevant
  - Tactical, e.g. prep for forward reasoning
- Equation management
  - Rewriting with equality laws
  - Introducing and removing `T`
  - bindEqn
  - applyBoth, applyToBoth
- Functions / lambda / `{x. ... }`
  - Apply a function to argument(s), or
  - Convert a term to a function call (`{x. ... } <term>`)
- Specials
  - Look up fact
  - Define a name
  - Assert without proof
- Convenient combinations
  - Cases
  - Biconditionals
