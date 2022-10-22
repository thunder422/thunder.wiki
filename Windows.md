Note the following steps require the **MinGW-W64**, **CMake** and **Git** be installed (see the [Windows Tools](Windows-Tools) page). Start the MinGW-W64-64bit command window (Start menu under MinGW-W64, tap the Windows meta key and start typing "mingw" and it should be presented).

#### Building

The first time, clone the repository and create the build directory:

```batch
cd \users\%USERNAME%\Documents
git clone https://github.com/thunder422/thunder.git
cd thunder
md build
```

Afterward, update to the latest source code:

```batch
cd \users\%USERNAME%\Documents\thunder
git pull origin master
```

To build the project:

```batch
cd \users\%USERNAME%\Documents\thunder
cmake -G "MinGW Makefiles" -DCMAKE_PREFIX_PATH=C:\users%USERNAME%\Documents\Catch2 ..
cmake --build . --config Release -- -j
```

To run test tests (note that the coverage tests are not enabled):

```batch
ctest
```

To run the thunder console:

```batch
thunder
```

---

[Home](../wiki)
