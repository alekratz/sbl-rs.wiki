Builtin functions are generally used for providing basic functionality 
to the builtin [[value types|Value-types]]. Builtin functions span three
categories: [reporters](#reporters), [operators](#operators) and
[functions](#functions), which are specified below.

# Reporters
TODO

# Logic and arithmetic operators

All operators are binary, for now.  They pop both operands and push the result.  It's an error if the values aren't of the same type.  The topmost value is the right hand side and the value under it is the left hand side.  For example, the result of `6 3 /` is 2, and `100 5000 <` checks if 100 is less than 5000.

* `+` (addition)
* `-` (subtraction)
* `*` (multiplication)
* `/` (division)
* `==` (equals)
* `!=` (not-equals)
* `<` (less than)
* `>` (greater than)
* `<=` (less than or equal to)
* `>=` (greater than or equal to)

# Functions
TODO
