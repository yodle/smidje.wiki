### Fact and =>
Fact is how smidje represents tests and the arrow expression(=>) represents an assertion. Lets look at a basic example:

    (fact "My First Test"
      1 => 1)

This expression creates a test called "My First Test" which contains a single assertion which expects 1 = 1. The left hand side of the arrow is the test expression while the right hand side is the expected result. 

    (fact "Test Expression"
      (+ 1 1) => 2)

In this example instead of a constant we use an expression on the left hand side. Fact's support an arbitrary number of assertions, for example:

    (fact "Multiple Assertions"
      true => true
      (- 2 1) => 1
      (nil? nil) => true)

This fact will register as one test with three assertions. 

### The =not=> Arrow
In addition to the standard equality arrow, smidje also implements the =not=> arrow which checks for inequality.

    (fact "Not arrow"
      true =not=> false
      (+ 1 1) =not=> 3) 

Although structurally identical to the regular arrow, the =not=> arrow expects the right hand side to not be equal to the left.

### Expected Exceptions
Sometimes we expect that an assertion will throw an exception, in this case we can use throws:

    (fact "Expected Exception"
      (throw (js/Error "Error")) => (throws js/Error))

throws is a special keyword that the fact macro understands and does not need to be imported.

### Checker Functions
sometimes a simple equality check is insufficient for what we are trying to test and we would like to perform more complex validation. If you pass a function as the right hand argument to an arrow Smidje will assume that you are specifying a checker function. A checker function takes the result of evaluating the left side of an arrow expression and returns either true or false.

    (defn checker [result]
      (contains? result :expected))

    (fact "Checker Function"
      (assoc {:extra "key"} :expected "expected") => checker) 

In this example the map created by assoc will be passed as an argument to checker which will return true making the assertion succeed.       