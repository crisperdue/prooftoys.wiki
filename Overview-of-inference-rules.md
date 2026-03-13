# Overview of Prooftoys inference

- Rewriting
  - Combines substitution and replacement
  - Enables any fact or proof step to work like an inference rule

- Tautologies and tautology instances

- Substitution and renaming
  - User-specified substitution
  - Function application by substitution
  - Quantifier instantiation
  - Bound variable renaming

- Arranging and moving terms
  - Move left, right, leftmost, rightmost
  - Split conjunction

- Combining steps
  - "And" introduction and friends (replaceT, replaceT0)

- Forward reasoning
  - Modus ponens and friends

- Simplification
  - Automatically applies certain rewrite rules

- Quantifier management
  - Introduce and eliminate quantifiers
  - Shrink quantifier scope
  - Transform quantifiers via higher-order rewriting

- Assumption management
  - Organizing, e.g. adding, grouping, dropping when irrelevant
  - Tactical, e.g. prep for forward reasoning
  - Also automatic in the background

- Equation management
  - Apply equality laws
  - bindEqn
  - applyBoth, applyToBoth

- Functions / lambda / `{x. ... }`
  - Apply a function to argument(s), or
  - Convert a term to function call form (`{x. ... } <term>`)

- Algebra-specific reasoning
  - Convert to standard forms
  - Group and ungroup terms
  - Replace variables in simultaneous equations

- Utilities
  - Look up a fact
  - Define a name
  - Assert without proof

- Convenient combinations
  - Cases
  - Biconditionals, etc.

- Special situations
  - Enter a proof goal statement (empty proof only)
  - State an algebra problem

