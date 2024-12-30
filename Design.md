# Design
## `__getitem__` & `__setitem__`

I used to think term like `ls[1:3]` (a.k.a. `__getitem__(slice|tuple[slice, ...])`) cannot be implemented,

as `:` is not a operator that user can customly defines.


However, once I found `ls[1:3]` is not a invalid AST, I realized it could be done via `rewrite`.

That's, to rewrite AST `BracketExpr(ls, ExprColonExpr(a, b))` as `BracketExpr(ls, Call(slice, a, b))`.

That's what'll be done within `def macro`, on each expression.


