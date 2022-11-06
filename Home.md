Welcome to the Thunder wiki!

## Purpose

To create a simple programming environment for learning programming. This was the intention of the Interactive BASIC Compiler Project [IBCP](../../ibcp), but that project became complicated trying to implement the GUI using the Qt framework. The Incremental BASIC Compiler Experiment [IBCX](../../ibcx) was intended another time to just implement a library with all of the interactive compiler code that could be used to implement some type of user interface using it.

This project goes in a different direction and instead of implementing yet another variation of BASIC, a brand new language will be created named Thunder, which will start with taking ideas from the original BASIC, Dartmouth BASIC specified [here](https://www.dartmouth.edu/basicfifty/commands.html), but with one very important difference - there will be no line numbers or GOTO statements in the Thunder programming language.

The initial Thunder programming environment will be a simple terminal application just like the original BASICs with no graphical user interface (GUIs are complicated to implement as seen with the IBCP). This project utilizes C++17 and the C++ Standard Library (STL).

## Testing

The [Catch2](https://github.com/catchorg/Catch2) unit test platform is being used for developing tests. Catch is easy to use. The programs are created under CMake and run with CTest. Coverage tools are being utilized to insure that 100% of the code is being tested. The unit tests will also serve as documentation on user of the code.

## Status

A very rudimentary programming environment has been created with a bare minimum programming language.  This includes the ability to enter, list and run program statements.  Implemented statements include a simple `print` statement supporting a single expression and an `end` statement.  Expressions are currently being implemented.

## More Information

- [Proposed Specification](Proposed) - Thunder language proposal
- [Specification](Specification) - currently implemented Thunder language proposal
- [Tools](Tools) - list of tools being used with installation instructions
- [Building](Building) - details on building
- [Testing](Testing) - details on testing
- [Windows](Windows) - details for development on Windows
