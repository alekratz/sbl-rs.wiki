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

By convention, functions that consume elements begin with `!` and functions that don't begin with `^`.

## `^`
Peeks the topmost element and duplicates it.

## `$`
Pushes the size of the stack (the number of elements that it contains).

## `!print`, `^print`, `!println`, `^println`
Prints the topmost element to stdout.

## `^push`
Moves the topmost element to the top of the local stack below it.

## `^pop`
The opposite of `^push`.  Moves the topmost element out of a local stack so it becomes the top of the main stack.

## `!len` / `^len`
Pushes the size of a local stack.