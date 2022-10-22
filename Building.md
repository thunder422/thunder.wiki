It is recommended that building be done in a separate build directory.  In-source directory builds are permitted with CMake but are dangerous because it clutters up the source directories with generated build output files that may accidentally be committed to the repository.  Therefore the CMakeLists.txt file for this repository prevents this with a check.  However, it is permitted to build into a sub-directory in the source directory customarily with a name starting with ```build```.  Linux (bash) instructions are below (see the [Windows](../Windows) page for Windows specific build instructions):

Clone the thunder repository and create a build directory:

```bash
git clone https://github.com/thunder422/thunder.git
cd thunder
mkdir build
```

Update the thunder repository to the latest source code:

```bash
cd thunder
git pull origin master
```

Generate the make files with CMake:

```bash
cd thunder
cd build
cmake ..
```

Build the project:

```bash
make
```

Use the `-j` option with the number of threads for faster building.

Run the thunder console:

```bash
./thunder
```

See [Testing](Testing) for details on running the tests.

***

[Home](../wiki)
