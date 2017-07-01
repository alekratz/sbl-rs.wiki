# Value types
In SBL, there are a handful of primitive data types available for use. These
are:

* [Integers](#Integers)
* [Booleans](#Booleans)
* [Characters](#Characters)
* [Strings](#Strings)
* [Nil](#Nil)
* [Stacks](#Stacks)

# Integers
Integers are whole numbers, both negative and positive. Since SBL is written in
Python and uses Python's integers, which have no size limit and are only
limited by RAM.

Integers are like integers in any other language; simply strings of numbers.
Hexadecimal and binary numbers are also supported.

Here are some examples of integers:

```
0
1
512
15
438181385918063289170921751279805838035704556084246128345086646145681056

0xDEADBEEF
0xF00
0x0
0xFFFFFFFFFFFF
0b0
0b1
0b1001011100101
0b11111111111111111111111111111111
```

## Gotchas
Please note that while integer values may be negative, literals **may not** be
preceded by a negative sign to make it negative. E.g.,

`-1  # INVALID`

This something that is planned to be fixed in the future. A workaround is to
subtract the top of the stack from zero; e.g.

`.x 0 x -;`

Obviously not very efficient, but it will work until it's fixed.

# Booleans
Booleans are true or false values. They are represented by using the `T` and
`F` keyword. They are their own type, and aren't treated as integers.

## Gotchas
`F` and `nil` are the only values that register as "false" for decision-making
constructs (e.g. loops, branches). This means that `0`, empty strings, the null
character `'\0`, and empty stacks all register as having a `T` value. This may
seem unintuitive at first, but it is necessary for consistent execution of
programs. See [issue #1](https://github.com/alekratz/sbl/issues/1) for more
details.

# Characters
Characters are single character values. These use the single-single-quote
syntax; i.e.

`'a 'b 'c 'd 'e`

## Escapes
Characters may also be escape values. Here are the available escapes:

| Character | Value             |
| --------- | ----------------- |
| `'\n`     | newline           |
| `'\r`     | carriage return   |
| `'\t`     | tab               |
| `'\0`     | null character    |
| `'\s`     | space             |
| `'\'`     | single quote      |
| `'\"`     | double quote      |
| `'\\`     | backslash         |

## Gotchas
Characters use a single quote followed by the desired character. Since there is
no 'close' character, representing spaces is somewhat difficult in order to
remain whitespace-agnostic. Thus, the `\s` escape was chosen to represent a
space.

Currently there is no escape code for writing characters of arbitrary hex values
(e.g. `\x0a`). This is a planned feature and will be implemented in the future.

# Strings
Strings are groups of characters between double quotes. Strings may span
multiple lines. Currently, there is no support for string interpolation; this
is a planned feature.

Escape characters specified in the table above are available for strings.
Although strings recognize spaces as one would expect, the `\s` is also allowed.

# Nil
TODO

# Stacks
TODO
