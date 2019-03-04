# Additional rules of inference

Here are some derived rules of inference that have been found to be useful.
They are all implemented through multiple applications of Rule R and/or
Rule R'.  Capital letters A, B, and C are schemas to be substituted syntactically
with wffs.

**Universal quantifier elimination**
> _From:_ forall {x. A}<br>
> _To:_ A

**Binding an equation**
> _From:_ X = Y<br>
> _To:_ {x. X} = {x. Y}

**Unbinding an equation**
> _From:_ P = {x. A}<br>
> _To:_ P x = A



