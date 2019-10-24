All About Cache Invalidation:

- Functional programming is a programming paradigm — a style of building the structure and elements of computer programs — that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data ~ Wikipedia
- A pure function returns the same result if given the same arguments (it is also referred as deterministic).
- A pure function does not cause any observable side effects.
- A pure function does not use global objects
- It does not read external files
- It does not rely on a random number generator
- Pure functions are stable, consistent, and predictable
- When data is immutable, its state cannot change after it’s created
- With recursion, we keep our variables immutable
- If a function consistently yields the same result for the same input, it is referentially transparent
- Pure functions + immutable data = referential transparency
- The idea of functions as first-class entities is that functions are also treated as values and used as data
- A high order function takes one or more functions as arguments, or returns a function as its result
