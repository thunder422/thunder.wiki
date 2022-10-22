Running the Catch unit tests is built into CMake and they can be by the CTEST program to run the tests after building the project in the build directory (see the [building](Building) page):

```bash
ctest
```

Using CTest gives the ability for additional options.  Normally tests can be run multi-threaded using the ```-j``` option, however, due to coverage testing, see [below](Testing#Coverage), the tests are configured to run sequentially.

A subset of the tests can be run by using the ```-R``` option with a regular expression (quotes are necessary so that the shell does not try to do expansion of the expression):

```bash
ctest -R "Compiler*"
```

This command will only run the tests that start with ```Compiler```.  CTest has many more options (see ```ctest --help```).

#### Catch

If CTest reports a failing test, the output of the Catch unit test program can be found in the build directory in the ```Testing/Temporary/LastTest.log``` file can be used to identify the failing test(s).  The Catch unit test program can also be run directly, which color codes the output.  The Catch unit test program also has several options.  Use the ```-l``` option to see the list of tests:

```bash
unittestprogram -l
```

Using the ```-t``` option will give an abbreviated list of just the test tag names.  A specific test can by tag name by specifying the tag name on the command line:

```bash
unittestprogram "[tagname]"
```

Note that the this may work without the quotes, it may not as bash may interpret the brackets as a wildcard substitution and quotes prevent this.  Use the ```-s``` option to output all of the tests (assertions) performed including the passing and failing tests (useful for seeing that all of the tests are running):

```bash
unittestprogram -s
```

There are more options, use the ```-h``` option for a complete list of these options.

#### Coverage

Coverage testing is only enabled if the lcov and genhtml programs are found.  Coverage testing involves three steps:

1. Zero the executed lines counters

2. Run the program(s) - each line executed is increments its line counter

3. Collect coverage data and produce HTML

This project creates two tests for coverage testing:

- ZeroCoverageData - This test zeros the coverage data (step 1).  Using the CMake test fixtures feature, this test runs before all other tests as a Setup test.

- CoverageTest - This test collects the coverage data, produces HTML output of the coverage results, and checks if 100% of the source lines have been executes, otherwise, this test fails.  Using the CMake text fixtures feature, this test runs after the other tests as a Cleanup test.

Using the CMake text fixtures, all of the unit tests configured in the Coverage test fixture with the above tests and configured to run sequentially.  This is required so that only one unit test can modify the coverage data files (otherwise these files could be corrupted).

***

[Home](../wiki)
