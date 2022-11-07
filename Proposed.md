# Proposed Thunder Programming Language

This page surveys the original [Dartmouth BASIC](https://www.dartmouth.edu/basicfifty/commands.html) to show the differences with the proposed specification for Thunder subject to change as the language is implemented. Text in *italics* indicates parts of the proposed specification that are ideas. Dartmouth BASIC consisted of around fifteen statement types, five arithmetic operations, ten arithmetic functions, variables and arrays. Thunder will be a BASIC-like language, but will not be considered a BASIC variation. This will allow improvements over BASIC when appropriate. As the Thunder language is implemented, the [Specification](Specification) page will be updated.

The big difference between Dartmouth BASIC and Thunder will be that with Dartmouth BASIC, each statement was numbered, which supported the GOTO, IF-THEN and GOSUB statements. While GOTO is not necessarily bad, it is easily and usually abused, resulting is so called spaghetti code.

Thunder will not have a GOTO statement will instead be a structured programming language, meaning it will consist of programming blocks. Thunder will only use line numbers for the purpose of referencing lines during entry and editing, which will be assigned sequentially and will not be part of a Thunder program.

The Thunder programming language is meant to be easy to parse, incrementally compiled (each line), and recreated (uncompiled). Unlike other languages, a core philosophy of Thunder is that there will be one way to do something. Providing multiple ways to accomplish a task can be confusing to new users - which way should be used? Which way is recommended?

## Statements

Differences in Thunder will be highlighted. In the absence of differences, Thunder mostly will be like BASIC but more modernized. The original BASIC was not case sensitive, and was generally upper-case mostly due to computers, more specifically Teletypes, of the time only supporting upper-case. Thunder will use lower-case like modern languages, though will allow keywords to be entered as upper-case to ease converting BASIC programs.

### LET

Statement for assigning values to variables. Assignment statements in Thunder will forgo the 'LET' keyword, for example:

```basic
A = 5
```

The LET can be entered, but Thunder will ignore it.

### PRINT

Statement for performing output. The Thunder PRINT statement will be very similar to BASIC. It will support a semicolon separator (outputs a single space between expressions), a comma separator (advances to the next 15-character zone), and a space separator (no separation between expressions). The special print functions TAB and SPC will be supported.

### INPUT

Statement for asking input from the user. Thunder will support optional prompt string. To differentiate between a string input variable and a prompt string expression consisting of single string variable, the prompt string will be separated from the input variables with a semicolon. The comma separators between input variables are optional and will be added it not present. Same for the semicolon after the prompt string, though if the first variable after the INPUT keyword in a string variable and there is no separator, it will be assumed to be a string input variable and not a prompt string.

### GOTO

Thunder will not have a GOTO statement. Instead structured control blocks will be used including IF ... END IF, FOR ... NEXT, WHILE ... END WHILE, DO ... UNTIL and SUB ... END SUB.

### IF ... THEN

The IF ... THEN statement is used to control the flow of the program and had the basic form:

```basic
IF A > 10 THEN 100
```

Which is essentially a conditioned GOTO statement. With no GOTO statements, Thunder will have a conditioned block, for example:

```basic
IF A <= 10 THEN
  ...statements...
END IF
```

The THEN keyword is optional and it not present, it will be added automatically. When an IF-THEN statement is entered, an associated END IF will be also be added automatically. This keeps the program in a run-able state. Similarly, the IF-THEN and END IF statements will be removed together if deleted.

Thunder will also support ELSE and ELSE IF within the IF ... END IF block.

### FOR ... NEXT

Statement for indexed iteration (looping). Like with the automatic END IF statement, the NEXT statement also will be inserted automatically when a FOR statement is entered.

```basic
FOR ..variable.. = ..expression.. TO ..expression [STEP ..expression..]
  ...statements...
NEXT
```

The separators in the FOR statement (the '=', 'TO' and optional 'STEP') do not need to be entered, and will automatically be added it not present.

*It hasn't been determined yet if Thunder will automatically add the iteration variable to the NEXT statement, which may be helpful to identify which FOR statement it belongs to.*

### GOSUB, RETURN

Subroutines in Dartmouth BASIC are identified by line numbers. Care must be taken not to let execution proceed into the lines of a subroutine (in other words, reaching a RETURN statement without a corresponding GOSBUB will produce a run-time error). Renumbering lines in a program can also be problematic in that if the beginning of the subroutine is changed, each GOSUB call to that subroutine must also be changed.

In Thunder, subroutines will be handled by a control block:

```basic
GOSUB name
...
SUB name
  ...statements...
END SUB
```

Subroutines will be called with a GOSUB statement. All SUB statements will appear after the automatic END, so a SUB statement won't be reached during normal execution. A called subroutine will return upon reaching the END SUB (no RETURN statement needed). To permit early exit from a subroutine, the RETURN statement will be supported.

Names of subroutines can consist of any length string of letters, digits and the underscore character, and may begin with a letter or digit. Names can also start with and contain all digits possibly allowing easier translation of BASIC programs. Names starting with underscores are reserved for future use.

## ON ... GOTO

Later BASICs supported the ON ... GOTO statement. Thunder will not have GOTO statements so will not have a ON ... GOTO similar statement either, however, this can be handled by an IF ... ELSE IF chain block.

Later BASICs supported SELECT CASE or similar statement (like the C++ switch statement), but this can also be handled with an IF .. ELSE IF chain block. (Python does not have an equivalent statement relying on the IF ... ELSE IF chain statement.)

## ON ... GOSUB

Later BASICs supported an ON ... GOSUB statement. This is not really a GOTO statement, and something similar could be supported, but it can also be handled with an IF ... ELSE IF chain block.

### DIM

Statement for setting the size of an array, which by default are dimensioned for 10 (single dimension) or 10x10 (double dimension) in the absence of a DIM statement.

Thunder will allow multiple DIM statements on the same array, where a second one will operate like a REDIM that some BASIC implementations support. If an array is used before a DIM is executed, the array will be a default size.

*It is yet to be determined how a re-dimensioned array will occur if the number of dimensions of the array is changed, and whether this will be permitted.*

### REM

Statement for a remark or comment. Thunder will allow use a single character to initiate a comment line (*not yet defined, but most likely a single quote or possible single back-quote character*).

### DEF

Statement for defining a single line use function:

```basic
DEF FNP(X) = X^3 + 5 * X^2 - 2 * X + 3

PRINT FNP(3)
```

Function names consisted of a single letter thus allowing 26 user defined functions.

Thunder will allow any size function name, and therefore any number of functions can be defined. *The syntax may also be changed and the `FN` may not be used:*

```basic
DEF polynomial(X) = X^3 + 5 * X^2 - 2 * X + 3

PRINT polynomial(3)
```

### STOP

Statement for stopping program execution. Execution will be permitted to continue to the statement after STOP, in other words, STOP can be used as a debug break point.

### END

Statement for the end of the program. Required in Dartmouth BASIC. Later BASICs simply ended execution upon reaching the end of the program. Thunder will have multiple uses for an END statement including END IF, END WHILE and END SUB. There will be an automatic plain END statement at the end of the program that cannot be deleted.

### READ, DATA and RESTORE

Statements for providing initialization data and reading them into variables. The RESTORE statement came later and allowed resetting the internal pointer used to read the data back to the first data statement.

#### WHILE

Dartmouth BASIC did not have a WHILE statement. An equivalent could be constructed using IF-THEN and GOTO statements.

```basic
WHILE ..expression..
  ...statements...
END WHILE
```

Like with the END IF, when a WHILE statement is entered, its associated END WHILE statement will be automatically inserted to keep the program in a run-able state.

#### DO ... UNTIL

Dartmouth BASIC did not have a UNTIL statement. An equivalent could be constructed using IF-THEN and GOTO statements. The difference is with UNTIL, the check is done at the end of the loop (the contents of the loop will be executed at least once).

```basic
DO
  ...statements...
UNTIL ..expression..
```

Like with the END IF and WHILE, when a DO statement is entered, its associated UNTIL statement will be automatically inserted to keep the program in a run-able state. In this case, the automatic statement will be `UNTIL 1` until the UNTIL statement is entered.

# Variables

Dartmouth BASIC variables hold floating point values and the names consisted of a single letter with an optional digit (allowing for 286 unique variables). Variable names were not case sensitive. Later BASICs allowed longer names. Thunder will initially only support floating point variables. Thunder will permit any length variable names starting with a letter followed by letters, digits and underscore characters. While variable names will still be case sensitive, the cases of the variable will be remembered how it was first seen.

# Arithmetic Operations

Dartmouth BASIC supported the add, subtract, multiple, divide, and exponentiation. Though not indicated it also appears to support negation (unary minus). It also support six relational operations, but it appears these were only in IF statements.

Thunder will initially support the five arithmetic operations along with negation and modulo, the six relational operations, along with the the logical operations not, and and or. Thunder will also allow the relational operations to be used in any expression and return 1.0 when true and 0.0 when false. The and and or logical operations will act as short circuit when the result of the final operation is determined (like the C++ equivalent operators).  Unlike many BASICs, all Thunder operators will be symbols and not characters (e.g. MOD, AND, OR, NOT, etc.)

# Arithmetic Functions

Dartmouth BASIC defined ten arithmetic functions including SIN, COS, TAN, ATN, EXP, LOG, SQR, ABS, RND and INT. The SGN function was added later. Thunder will support this, but unlike RND that took an argument that was ignored, Thunder will use that argument to generate random number within a range.

---

# Console

The Thunder programmer language will be interacted through a console similar to the early BASICs.  Implementing a console is much easier than a graphical user interface (GUI).  The early BASICs supported a number of commands for editing a problem including LIST, NEW, RUN, EDIT, etc.  To simplify the implementation, the Thunder console will support simply one-letter commands like the *Bug ROMs of early micro-computers (predating personal computers).  

---

[Home](../wiki)