Functional programming is a programming paradigm — a style of building the structure and elements of computer programs — that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data.

Pure functions have 2 properties. It returns the same result if given the same arguments (it is also referred as deterministic). It does not cause any observable side effects.

Functions are not a pure function if:
* If our function reads external files, the file’s contents can change.
* Any function that relies on a random number generator cannot be pure.
* It does not cause any observable side effects.

Benefits of pure functions include:
* The code’s definitely easier to test. We don’t need to mock anything. So we can unit test pure functions with different contexts.
* Immutability, unchanging over time or unable to be changed.
* Referential transparency: pure functions + immutable data = referential transparency