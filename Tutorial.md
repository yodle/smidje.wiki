# Testing with facts

### Assertions

    (fact "this is true"
      (+ 0 1) => 1)

    (fact "this is also true"
      (+ 0 0) =not=> 1)

### Provided

Allows defining functional mocks, with validation that the function was called at least once.

    (defn bar [] 3)
    (defn foo [] (bar))
    
    (fact "redefine bar"
      (foo) => 2
      (provided (bar) => 2))

Note: `:times` is not yet supported.

### Tabular

The tabular syntax is also supported.

    (tabular "some table checks"
      (fact "with simple substitutions"
        (+ ?a ?b) => ?c)
      ?a ?b ?c
      1  2  3
      2  4  6
      3  4  7)