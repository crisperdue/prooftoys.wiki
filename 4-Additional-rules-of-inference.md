# Additional rules of inference

Here are some derived rules of inference that have been found to be useful.
They are all implemented through multiple applications of Rule R and/or
Rule R'.  Capital letters A, B, and C are schemas to be substituted syntactically
with wffs.

> forall {x. A}
> A

> X = Y
> {x. X} = {x. Y}

> P = {x. A}
> P x = A


