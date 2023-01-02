Thunder is a new programming language modeled after Dartmouth BASIC but with structure programming instead of line numbers and GOTO statements.  This page contains the Thunder specification currently implemented.

## Statements

#### PRINT

Statement used for outputting to the console.  The PRINT statement allows the output the result of numerical (floating point) expressions

```basic
print [expression]
```

## Expressions

Expressions are used to calculate the results of numerical expressions.  Expressions currently consist of one or more unary expressions separated by binary operators:

```basic
unary-expresion [binary-operator unary-expression ...]
```

### Unary Expressions

A unary expression consist of zero or more unary operators followed by an operand or an expression surrounded by parentheses:

```basic
[unary-operators](operand)
```

### Operands

An operand consists of a numerical floating point constant, a sub-expression surrounded by parentheses or a function call:

```basic
constant|(sub-expression)|function-call
```

### Constants

Numerical constants have the follow general format:

```basic
[-][digit...][decimal-point[digit...]][E|e[+|-]digit...]
```

A numerical constant starts with an option minus sign (a plus sign is not allow).  One of more digits need to be present followed by an optional decimal point (a period) followed by zero or more digits.  This mantissa part can be followed by an exponent (a power of 10) consisting of an 'E' (either case) followed by an optional plus or minus sign followed by one or more digits.  Internally, numbers are represented by a 64-bit IEEE floating point value, which can contain around 16 or 17 significant digits and the exponent ranges from around -308 to 308.  Note that constants are output in a consistent format from the internal binary representation and may not match the number that was entered.

### Sub-Expressions

A sub-expression is surrounded by an open and closing parentheses, which used to alter the normal precedence of operators.  For this expression:

```basic
1.23 + 2.34 * 3.45
```

The multiplication will be performed before the addition because the multiply operator has higher precedence than the add operator. To perform the addition first, that part of the expression is surrounded by parentheses:

```basic
(1.23 + 2.34) * 3.45
```

Note that parentheses entered that are not needed will be removed from the expression, for example:

```basic
(1.23 * 2.34) + 3.45
```

Because multiplication is higher precedence than addition, the parentheses are not needed, therefore this expression will become:

```basic
1.23 * 2.34 + 3.45
```

Operations at the same precedence are performed from left to right. Parentheses are needed to alter this order, for example:

```basic
1.23 + (2.34 - 3.45)
```

### Function Calls

Thunder has several built-in functions.  A function call has the format:

```basic
name(argument)
```

Note that entering the parenthesis around the argument is unnecessary if the argument consists of a single operand:

```basic
sqr 25
```

However, when listed the parentheses will be included:

```basic
sqr(25)
```

#### Math Functions

The following math functions are supported:

`abs` absolute value of argument (positive value of argument)

`int` largest whole integer in argument

`rnd` random number scaled by argument (0 for last random number)

`sgn`  signum of argument (1 for positive, 0 for zero, and -1 for negative)

`sqr` square root of argument

`log` natural (base e) logarithm of argument

`exp` exponential (base e) of argument (inverse of `log`)

`cos` cosine of radians argument

`sin` sine of radians argument

`tan` tangent of radians argument

`atn` arc-tangent of argument (result in radians, inverse of `tan`)

##### Random Numbers

The `rnd` function is different from the other math functions in that the argument is optional.  Without an argument, `rnd` returns a value from 0 (inclusive) to 1 (exclusive).  As a convenience, since a random value is usually scaled (multiplied by a value), the `rnd` function will scale the random value by its argument.  However, an argument of zero will return the last random value generated.  Each time the program is run, Thunder will generate the same sequence of random numbers.

### Operators

#### Unary Operators

Unary operators operate a single operand and precede that operand.  The following unary operators are supported:

`-` negate operator

#### Binary Operators

Binary operators operate two operands on either side of the operator.  The following binary operators are supported

`^` exponentiation operator

`*` multiply operator

`/` divide operator

`%` modulo operator (remainder of division of the two operands)

`\` integer divide operator (result is truncated to an integer)

`+` add operator

`-` subtract operator

#### Operator Precedence

Operators have the following precedences, in order from highest to lowest:

`^` exponentiation

`-` negate

`*` multiply   `/` divide   `%` modulo   `\` integer divide

`+` add   `-` subtract

## Variables

*Not yet implemented*

## Arrays

*Not yet implemented*

---

# Console

The Thunder programming language is interacted with a console similar to the early BASICs.  The Thunder console supports simply one-letter commands.  The following commands are currently implements:

`i[line-number]` Insert lines into the program, if no line number if specified, insert starts at the last line inserted, or at the end of the program (before the `end` statement) if the first command.  Entering a blank line exists the insert command.

`line-number[i]` Start inserting lines at line number, the `i` command is optional.

`line-number statement` Inserts statement at line number and enters insert mode after this line (a space is not required after the line number.

`l` Lists the program.

`r` Runs the program.

`q` Quits the Thunder console.

------

[Home](../wiki)
