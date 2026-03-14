# Overview of Prooftoys inference rules

## Rewriting

Works on terms

- Combines substitution and replacement
- Enables any fact or proof step to work like an inference rule

## Tautologies and tautology instances

- Enter the desired result

## Substitution and renaming

- User-specified substitution (step)
- Function application by substitution (call to lambda)
- Quantifier instantiation (step or term with quantifier)
- Bound variable renaming (select the variable)

## Arranging and moving terms

- Move left, right, leftmost, rightmost (term)
- Split conjunction (select the first N conjuncts)

## Combining steps

- "And" introduction and friends (replaceT, replaceT0) (step)
- "Merging" steps

## Forward reasoning

- Modus ponens, "chaining" and friends (step or term to replace)

## Simplification

- Automatically applies certain rewrite rules (select term as a zone to work in)

## Quantifier management

Mostly these operate on a selected term.

- Introduce and eliminate quantifiers (step or term)
- Shrink quantifier scope
- Transform quantifiers via higher-order rewriting
- Extract a lambda function
- Derive existence from a witness

For intro and elim, select a step. For others select a term to transform.

## Assumption management

- Organizing, e.g. adding, grouping, dropping when irrelevant (term or terms)
- Copy into the conclusion (term or terms)
- Apply an assumption (to a "zone")
- Also automatic in the background

## Equation management

- Apply equality laws (to a term)
- bindEqn (step)
- applyBoth, applyToBoth (step)

## Functions / lambda / `{x. ... }`

- Apply a function to argument(s) (term)
- Convert a term to function call form (`{x. ... } <term>`)

## Algebra-specific reasoning

- Convert to standard forms (term)
- Group and ungroup terms (term)
- Replace variables in simultaneous equations (select the variable)

## Utilities

- Look up a fact
- Define a name
- Assert without proof

## Convenient combinations

- Cases
- Biconditionals, etc.

## Special situations

- Enter a proof goal statement (empty proof only)
- State an algebra problem

