This page lists the tools needed to build on Windows and how to install them.  The following details were run on Windows 10, but probably is much the same on Windows 11.

The following tools are needed:

- Git (64-bit version)
- CMake
- MinGW-W64

One library is needed:

- Catch2 version 3

#### Compiler Suite via MinGW

1. The MinGW-W64 installer can be downloaded [here](https://github.com/niXman/mingw-builds-binaries).  Download [MinGW-W64 online installer](https://github.com/Vuniverse0/mingwInstaller/releases/download/1.1.2/mingwInstaller.exe).  Once downloaded, run mingwInstaller.exe.  Windows will pop up a "Windows protected your PC" warning.  Click <u>More info</u> and then <u>Run anyway</u>.

2. One the first dialog of the MinGW-W64 Installer, click <u>Next</u>.

3. On the _Select a version_ dialog, the **12.2.0** default can be selected (or the current most recent version).  Click <u>Next</u>.

4. On the _Select an architecture_ dialog, make sure **64 bit** is selected.  Click <u>Next</u>.

5. On the _Select a thread model_ dialog, select **win32**.  Click <u>Next</u>.

6. On the _Select an exceptions_ dialog, select **sjij**.  Click <u>Next</u>.

7. On the _Select a build revision_ dialog, leave the most recent selected (**rev0** at the time of this writing).  Click <u>Next</u>.

8. On the _Select directory for installation_ dialog, leave the default, which is in the current user directory.  Select <u>Create short on Desktop</u> if desired, but it's not necessary and is not selected by default.  Click <u>Process</u>, and MinGW will be installed.

#### CMake

1. The CMake installer can be downloaded [here](https://cmake.org/download/).  Download the Latest Release (not a release candidate) Windows x64 Installer, which was **cmake-3.24.2-windows-x86_64.msi** at the time of this writing.  Run the installer.  Windows will 

2. On the first dialog of the CMake Setup, after it is finished computing space requirements, click <u>Next</u>.

3. On the _End User License Agreement_ dialog, read the agreement and click <u>I agree...</u> checkbox, and click <u>Next</u>.

4. On the _Install Options_ dialog, select <u>Add CMake to the system PATH for the current user</u>.  Select <u>Create CMake Desktop Icon</u> if desired, but it's not necessary and it is not selected by default.

5. On the _Destination Folder_ dialog, leave the default directory and click <u>Next</u>.

6. On the _Ready to Install CMake_ dialog, click <u>Install</u>.  Windows will pop up a permissions dialog, click <u>Yes</u>.

#### Git

1. The Git installer can be downloaded [here](https://git-scm.com/downloads).  Select <u>Windows</u>.  On the Download for Windows page, click the <u>Click here to download</u> link to download the latest 64-bit version for Windows.  Run the downloaded installer (Git-2.38.1-64-bit.exe at the time of this writing).  Windows will pop up a permissions dialog, click <u>Yes</u>.

2. On the _Information_ dialog, read the license agreement and click <u>Next</u>.  There are quite few following dialogs, but generally the default options can be selected (though step 6 a non-default selected may be desired).

3. On the _Select Destination Location_ dialog, leave the default directory and click <u>Next</u>.

4. On the _Select Component_ dialog, leave the defaults and click <u>Next</u>.

5. On the _Select Start Menu Folder_ dialog, leave the default and click <u>Next</u>.

6. On the _Select the default editor used by Git_ dialog, if not a Vim user, be sure to select the desired editor (select Notepad is not sure).

7. On the _Adjusting the name of the initial branch in new repositories_ dialog, leave the default and click <u>Next</u>.

8. On the _Adjusting your PATH environment_ dialog, leave the recommended default and click <u>Next</u>.

9. On the _Choosing the SSH executable_ dialog, leave the default and click <u>Next</u>.

10. On the _Choosing HTTPS transport backend_ dialog, leave the default and click <u>Next</u>.

11. On the _Choosing to line ending conversions_ dialog, leave the default and click <u>Next</u>.

12. On the _Configuring the terminal emulator to use with Git Bash_ dialog, read the options and select the desired option, and if not sure, leave the default and click <u>Next</u>.

13. On the _Choose the default behavior of 'git pull'_ dialog, leave the default and click <u>Next</u>.

14. On the _Choose a credential helper_ dialog, leave the default and click <u>Next</u>.

15. On the _Configuring extra options_ dialog, leave the default and click <u>Next</u>.

16. On the _Configuring experimental options_ dialog, leave options unchecked and click <u>Install</u>.

17. On the _Completing the Git Setup Wizard_ dialog, uncheck View Release Notes and click <u>Finish</u>.

#### Catch2 3 Installation

Note the following steps require the **MinGW-W64**, **CMake** and **Git** be installed (see above).  Start the MinGW-W64-64bit command window (Start menu under MinGW-W64, tap the Windows meta key and start typing "mingw" and it should be presented).

```batch
cd \users\%USERNAME%\Documents
git clone https://github.com/catchorg/Catch2.git
cd Catch2
md build
git checkout v3.1.1
cd build
cmake -G "MinGW Makefiles" -DCMAKE_INSTALL_PREFIX=C:\Users\%USERNAME%\Documents\Catch2 ..
cmake --build . --config Release --target install
```

#### Coverage

Coverage testing on Windows is currently not supported, but may be in the future.

---

[Home](../wiki)
