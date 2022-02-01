[Article](https://thevaluable.dev/abstraction-type-software-example/)

### What are defining characteristics of an abstraction?

* The concept of _hiding, or removing_
* The concept of _generalization_
* The concept of _idea versus reality_

### Washing Machine Example

* “Starting the washing machine” is just an **idea**. The reality is what happens inside the washing machine itself.
* It’s **simpler** to push a button than to set up manually when the valves should open, close, what should do the drums, and so on.
* Even if some washing machines work a bit differently (to save power for example), you’ll always have the famous “start” button. It’s a **generalization** across the different type and brand of washing machines.

### Control Abstraction

1. The name of a function simplify and _hide_ its internal mechanism. After all, when you call a function, **you don’t really care about its implementation**. Its name, its inputs and outputs (the function signature) should give you the details you need to use it when necessary.
2. A function _generalize_ a behavior: it can be reused anywhere, hopefully in a small defined scope.
3. You need to be aware that the name of a _function does not match exactly the reality_. It can describe what’s inside, but it can be sometimes ambiguous, difficult to understand, or simply wrong.


