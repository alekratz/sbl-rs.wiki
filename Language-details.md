This page details the entirety of the language and its syntax.

# Programs
Programs are lists of function definitions, and file imports.

## Function definitions
Functions are the topmost level structure in SBL programs. Functions contain
lines of executable code, which are read from top-to-bottom. Ordering of
functions is agnostic; any function may be called from any other function. 

A function definition takes the form:

```
foo {
    # ... code goes here
}
```

If a function has already been defined, it is a compile-time error.

### Entry point
The function entry point, like most programming languages, is the `main`
function.

TODO : argc/argv when they get added

## File imports
File imports are useful methods of creating libraries and organizing code.
Files are parsed upon import, and are merged at the AST level. Duplicate
functions from one file to another are *not* allowed.

An import takes the form:

`import "file.sbl";`

This will search for any file named `file.sbl` in the
[[include path|Include-path]]. If a file is not found, a compile-time error is
raised.

## Statements
"Statements" are the term used for any sort of code that may be executed.
Statements include:

* Pushing to and popping from the stack
* Function calls
* Branching based on the top value of the stack
* Looping based on the top value of the stack

### Pushing and popping
Statements that push and pop are composed of many pushing and popping actions.
A push action is simply an identifier or literal. A pop action begins with a
dot, and accepts an either identifier to pop the value into, or the or `nil`
value (`@`) to discard the popped value.

For example:

```
main {
    1 2 3;  # pushes 1, 2, and 3 to the stack, sequentially
    .a .b .c; # pops 1, 2, and 3 into a, b, and c, respectively
}
```

Pushes and pops can be mixed and matched in the same statement, as well.
```
main {
    1 .foo 2 .bar 3 .baz; # assigns 1, 2, and 3 to foo, bar, and baz

}
```

Note that, if a local variable doesn't exist before popping in to it, it will
be created.

Loading/pushing a variable onto the stack will copy that value onto the stack.
If you try to load a variable before it has been assigned (i.e. had a value
popped in to it), a runtime VM error is raised.

For more information on the types of values you may interact with, visit the
[[value types|Value-types]] page.

### Calling functions
Functions are called in the same way that items are pushed onto the stack, and
may even be mixed with stack pushes. Simple arithmetic operations, such as plus
and minus, are implemented in the built-in functions (`+` and `-` respectively,
for the example).

For example, printing the sum of two numbers:

```
print_sum {
    .a .b;        # pop the top two arguments to values 'a' and 'b'
    a b + print;  # push them to the stack, add them, and print the result

    # Study question: any interaction with variables is redundant in this example - can you tell why?
}
```

Notice that function definitions have no parameters, and function calls take no
explicit arguments. This is because SBL is stack-based, so programs pass and
receive arguments by themselves.

Since function calls may be intermingled with stack pushes and pops, it is very
important to make note of the function names you wish to call before naming
variables. **Function names will shadow local variables in the event of an
ambiguity**. (TODO : fix this and do the opposite)

### Branching
Branches exist as blocks that do not require semicolons. A branch is started
with the `br` keyword, followed by a block of executable code, and optionally
the `el` keyword and more executable code.

Branches will *peek* at the top value of the stack; if the top value is **not**
0, then the `br` block is taken. Otherwise, the `el` block is taken (if it is
specified). If there is no top value on the stack by the time the `br` block is
reached, a VM runtime error is raised.

A branch takes the following form:

```
# prints the truth value of a boolean, without popping it off the stack
print_bool {
    br {
        "true" println;
    }
    el {
        "false" println;
    }
}
```

### Loops
Loops are very similar to branches both structurally and syntactically. Similar
to branches, loops will peek at the top value of the stack, and execute while
the top value is **not** 0. These are functionally equivalent to C's (and
Java's and C#'s and Python's and ...) `while` loops.

A loop takes the following form:

```
# prints the numbers 1 thru 5
print_one_thru_five {
    @ 5 4 3 2 1;
    loop {
        println;
    }
    .@; # pop the last zero off the stack; it was only used as a sentinel for the loop
}
```
