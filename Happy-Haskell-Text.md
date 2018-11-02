### Text
http://learnyouahaskell.com/chapters

### let vs where
https://wiki.haskell.org/Declaration_vs._expression_style#Expression_style

let expression is an expression style
> In the expression style you compose big expressions from small expressions.

where clause is a declaration style.
> In the declaration style you formulate an algorithm in terms of several equations that shall be satisfied.

### Tail recursion in Haskell?
https://wiki.haskell.org/Tail_recursion

> Since in a tail call, the containing function is about to return, 
> its environment can actually be discarded and the recursive call can be entered 
> without creating a new stack frame.
> This trick is called tail call elimination or tail call optimisation 
> and allows tail-recursive functions to recur indefinitely.

> In Haskell, the function call model is a little different, 
> function calls might not use a new stack frame, 
> so making a function tail-recursive typically isn't as big a deal

https://ja.wikipedia.org/wiki/%E6%9C%AB%E5%B0%BE%E5%86%8D%E5%B8%B0#%E6%9C%AB%E5%B0%BE%E5%91%BC%E5%87%BA%E3%81%97%E6%9C%80%E9%81%A9%E5%8C%96
