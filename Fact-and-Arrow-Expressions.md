### Fact and =>
Fact is how smidje represents tests and the arrow expression(=>) represents an assertion. Lets look at a basic example:

    (fact "My First Test"
      1 => 1)

This expression creates a test called "My First Test" which contains a single assertion which expects 1 = 1. The left hand side of the arrow is the test expression while the right hand side is the expected result. 

    (fact "Test Expression"
      (+ 1 1) => 2)