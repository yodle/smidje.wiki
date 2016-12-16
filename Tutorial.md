# Testing with facts

### Assertions

    (fact "this is true"
        (+ 0 1) => 1)

    (fact "this is also true"
        (+ 0 0) =not=> 1)

