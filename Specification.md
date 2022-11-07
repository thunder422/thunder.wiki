Thunder is a new programming language modeled after Dartmouth BASIC but with structure programming instead of line numbers and GOTO statements.  This page contains the Thunder specification currently implemented.

## Statements

#### PRINT

Statement used for outputting to the console.  The PRINT statement allows the output the result of numerical (floating point) expressions

```basic
print [expression]
```

## Expressions

Expressions are used to calculate the results of numerical expressions.  Currently expressions only consist of a single unary expression.

##### Unary Expressions

A unary expression consist of zero or more unary operators followed by a numerical floating point constant:

```basic
[unary-operators]constant
```

##### Constants

Numerical constants have the follow general format:

```basic
[-][digit...][decimal-point[digit...]][E|e[+|-]digit...]
```

A numerical constant starts with an option minus sign (a plus sign is not allow).  One of more digits need to be present followed by an optional decimal point (a period) followed by zero or more digits.  This mantissa part can be followed by an exponent (a power of 10) consisting of an 'E' (either case) followed by an optional plus or minus sign followed by one or more digits.  Internally, numbers are represented by a 64-bit IEEE floating point value, which can contain around 16 or 17 significant digits and the exponent ranges from around -308 to 308.  Note that constants are output in a consistent format from the internal binary representation and may not match the number that was entered.

## Operators

#### Unary Operators

Unary operators operate a single operand and precede that operand.  The following unary operators are supported:

`-` negate operator

### Binary Operators

Binary operators operate two operands on either side of the operator.  The following binary operators are supported

`^` exponentiation operator

`*` multiply operator

`/` divide operator

`+` add operator

`-` subtract operator

### Operator Precedence

Operators have the following precedences, in order from highest to lowest:

`^` exponentiation

`-` negate

`*` multiply   `/` divide

`+` add   `-` subtract

## Variables

*Not yet implemented*

## Functions

*Not yet implemented*

## Arrays

*Not yet implemented*

---

## Console

The Thunder programmer language is interacted with a console similar to the early BASICs.  The Thunder console supports simply one-letter commands.  The following commands are currently implements:

`i[line-number]` Insert lines into the program, if no line number if specified, insert starts at the last line inserted, or at the end of the program (before the `end` statement) if the first command.  Entering a blank line exists the insert command.

`l` Lists the program.

`r` Runs the program.

`q` Quits the Thunder console.

------

[Home](../wiki)
