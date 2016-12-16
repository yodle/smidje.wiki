# Testing with facts

### Assertions

    (fact "this is true"
      (+ 0 1) => 1)

    (fact "this is also true"
      (+ 0 0) =not=> 1)

### Provided

    (defn bar [] 3)
    (defn foo [] (bar))
    
    (fact "redefine bar"
      (foo) => 2
      (provided (bar) => 2))